# Mixed AR0234 (RAW) + ISX031 (YUV) Auto-Discovery — What Changed and Why

> This is the design/code explainer for the `sensor-auto-discover` changes. For the
> day-of bring-up checklist see [MIXED_AR0234_ISX031_SETUP.md](MIXED_AR0234_ISX031_SETUP.md).
> Everything below is quoted from the real files in this tree, not paraphrased pseudo-code.

## 1. The problem

A normal ipu7-camera-hal sensor profile is **static**: every entry under a profile's
`"MediaCtlConfig" → "videonode"` hardcodes the exact v4l2 entity names the sensor is wired
through. For example, profile `ar0234_acpi-1` in
[`config/linux/ipu75xa/sensors/ar0234.json`](config/linux/ipu75xa/sensors/ar0234.json):

```json
{ "name": "ar0234_acpi-1", "...": "..." }
"videonode": [
  { "name": "Intel IPU7 ISYS Capture 0", "videoNodeType": "VIDEO_GENERIC" },
  { "name": "Intel IPU7 CSI2 0",         "videoNodeType": "VIDEO_ISYS_RECEIVER" },
  { "acpiName": "\\_SB_.PC00.DES0.CH00.SER0.CAM0", "videoNodeType": "VIDEO_PIXEL_ARRAY" }
]
```

That's fine *as long as the board is wired exactly as assumed* when the JSON was written.
Our target board breaks that assumption two ways:

- **Two sensor kinds can occupy the same 8 ACPI slots.** `DES0.CH00` might carry an AR0234
  (RAW) *or* an ISX031 (YUV) depending on which deserializer got which wiring harness. We
  want **one JSON file** that works either way, instead of maintaining two near-duplicate
  board configs.
- **`"Intel IPU7 CSI2 0"` is a guess, not a fact.** Which physical CSI2 receiver and which
  ISYS capture device number a given ACPI position actually lands on depends on the live
  2+2T CSI split and routing table — something only the kernel's media graph knows at
  boot, not something that can be safely hardcoded once for every possible topology.

The goal: keep the existing hand-authored RAW profile (tuning, ISP settings, metadata,
resolutions...) **exactly as-is**, but resolve the *plumbing* (which CSI2 port, which
capture device) at runtime from what's actually live — the same trick YUV self-discovery
already does for ISX031 — **without changing behavior for any board that doesn't opt in.**

## 2. The core idea, in one picture

```mermaid
flowchart TD
    A["ACPI path from firmware<br/>e.g. DES0.CH00.SER0.CAM0"] --> B["MediaControl::acpiName2EntityName()<br/>(existing helper, reused)"]
    B --> C{"Live entity found<br/>at boot?"}
    C -- "no: nothing plugged in" --> D["Profile skipped<br/>(fail closed, no crash)"]
    C -- "yes" --> E{"Entity name prefix<br/>matches this profile's<br/>sensor model?"}
    E -- "no: wrong sensor kind<br/>at this position" --> D
    E -- "yes" --> F["bindActiveTopology():<br/>rebuild 3 video node names from<br/>the live hop chain"]
    F --> G["Camera registered with real<br/>CSI2 port + capture device;<br/>tuning/ISP data untouched"]
```

The one fact that never changes, no matter how the board is wired, is the **ACPI path**
baked into firmware. Everything else (which CSI2 port, which capture node) is *derived*
from that at startup instead of hardcoded.

## 3. The new JSON keys

| Key | Where | Meaning |
|---|---|---|
| `"autoDiscoverAcpiTopology"` | `Common` | Master opt-in switch. `false`/absent = zero behavior change (this is the default). `true` = RAW profiles named `<model>_acpi-N` get their video nodes rebound to the live topology. |
| `"acpiName"` | `Common → autoDiscoverSensors[]` entry | For YUV self-discovered sensors: the ACPI path identifying which physical slot a logical sensor name (`isx031-1`, `isx031-2`, ...) actually sits in. |
| `"<model>_acpi-N"` naming | `sensors/<model>.json → CameraSettings.Sensor[].name` | Tags a hand-authored RAW profile as "ACPI-bindable". Both the model filter and `bindActiveTopology()` key off this suffix. |

## 4. What changed, file by file

### [`CameraTypes.h`](src/platformdata/CameraTypes.h) — two new fields, both off by default

```cpp
std::map<std::string, std::string> autoDiscoverSensorAcpiNames;
bool autoDiscoverAcpiTopology;
...
autoDiscoverAcpiTopology = false;   // constructor default
```

Nothing reads these unless the JSON explicitly sets them, so any board that never
mentions them gets exactly the old behavior.

### [`JsonCommonParser.cpp`](src/platformdata/JsonCommonParser.cpp) — parse the two new keys

```cpp
if (node.isMember("autoDiscoverAcpiTopology")) {
    mStaticCfg->mCommonConfig.autoDiscoverAcpiTopology =
        node["autoDiscoverAcpiTopology"].asBool();
}
...
if (ele[i].isMember("acpiName")) {
    mStaticCfg->mCommonConfig.autoDiscoverSensorAcpiNames[name] =
        ele[i]["acpiName"].asString();
}
```

### [`CameraParserInvoker.cpp`](src/platformdata/CameraParserInvoker.cpp) — resolve ACPI name to a live entity, early

In `getAvailableSensors()`, an `autoDiscoverSensors` entry with an `acpiName` is resolved
to a live entity and checked **before** it's allowed to count as "available":

```cpp
const std::string entity = mMediaCtl ? mMediaCtl->acpiName2EntityName(acpiIt->second)
                                     : std::string();
const std::string prefix = sensorOutName.substr(0, sensorOutName.find_first_of('-')) + " ";
if (entity.compare(0, prefix.size(), prefix) == 0) {
    SensorInfo sensorInfo = {entity, true};
    availableSensors.push_back({sensorOutName, sensorInfo});
} else {
    LOGI("%s: skipping '%s': no matching sensor at '%s'", __func__,
         sensorOutName.c_str(), acpiIt->second.c_str());
}
```

`parseSensors()` does the same resolve, to tell `runAutoDiscovery()` exactly which entity
to start walking from instead of deriving it from the I2C bus.

### [`CameraSensorsParser.cpp`](src/platformdata/CameraSensorsParser.cpp) — the RAW-profile side (new in this feature)

Inside `run()`, before accepting a `_acpi-N` profile, it checks whether a matching sensor
is **really** present at that profile's own ACPI path:

```cpp
if (mStaticCfg->mCommonConfig.autoDiscoverAcpiTopology &&
    acpiSuffix != std::string::npos && mMediaCtl) {
    // ...resolve this profile's own VIDEO_PIXEL_ARRAY acpiName to a live entity,
    // compare its prefix ("ar0234 " / "isx031 ") against this profile's own model...
    if (!matchesSensor) {
        LOGI("%s: skipping '%s': no matching sensor at its ACPI path", __func__,
             name.c_str());
        continue;   // profile silently skipped, nothing registered for this slot
    }
}
```

This is the piece that lets **one `ar0234.json` with 8 profiles** work on a board where
only some of those 8 ACPI slots actually carry an AR0234 — each profile checks for itself.

If the profile *does* match a live sensor, its video nodes get rebound, with hand-authored
`vcCount`/`vcId`/`vcGroupId` always taking precedence over discovery:

```cpp
SensorNodeDiscovery discovery(mMediaCtl);
SensorNodeDiscovery::DiscoveredVcInfo vcInfo;
if (!mMediaCtl || !discovery.bindActiveTopology(
        matchedEntity, &mCurCam->mMediaCtlConfs, &vcInfo)) {
    LOGE("%s: failed to discover active topology for '%s'", __func__, name.c_str());
    delete mCurCam;
    mCurCam = nullptr;
    continue;   // fail closed: never register a half-built camera
}
if ((vcInfo.count != 0) && (mCurCam->mVCCount == 0)) {
    mCurCam->mVCCount = vcInfo.count;
    mCurCam->mVCId = vcInfo.id;
    if (mCurCam->mVCGroupId < 0) {
        mCurCam->mVCGroupId = vcInfo.groupId;
    }
}
```

### [`SensorNodeDiscovery.h`](src/platformdata/SensorNodeDiscovery.h) / [`.cpp`](src/platformdata/SensorNodeDiscovery.cpp) — the new `bindActiveTopology()`

This is the only genuinely new discovery routine added for RAW, and it deliberately does
**less** than the existing YUV `discover()`: it never invents new modes/formats, it only
replaces 3 video node *names* in an otherwise-complete, hand-authored profile.

Guard clauses — refuse to touch anything that isn't a "bare" ACPI profile:

```cpp
for (const auto& conf : *confs) {
    if (!conf.links.empty() || !conf.routings.empty() || !conf.formats.empty()) {
        LOGE("%s: profile contains topology programming for '%s'", __func__,
             sensorEntityName.c_str());
        return false;
    }
    for (const auto& node : conf.videoNodes) {
        if (node.videoNodeType != VIDEO_GENERIC && node.videoNodeType != VIDEO_ISYS_RECEIVER &&
            node.videoNodeType != VIDEO_PIXEL_ARRAY) {
            LOGE("%s: unsupported profile node for '%s'", __func__, sensorEntityName.c_str());
            return false;
        }
    }
}
```

Rebuild — exactly 3 nodes, names taken from the live, already-active hop chain:

```cpp
for (auto& conf : *confs) {
    conf.videoNodes.clear();
    McVideoNode node;
    node.name = hops.back().node.entityName;          // last hop  = ISYS capture
    node.videoNodeType = VIDEO_GENERIC;
    conf.videoNodes.push_back(node);
    node.name = hops[hops.size() - 2].node.entityName; // 2nd-to-last = CSI2 receiver
    node.videoNodeType = VIDEO_ISYS_RECEIVER;
    conf.videoNodes.push_back(node);
    node.name = hops.front().node.entityName;          // first hop = sensor itself
    node.videoNodeType = VIDEO_PIXEL_ARRAY;
    conf.videoNodes.push_back(node);
}
```

Everything else in the profile — ISP settings, tuning file, metadata, resolutions, gain
tables, any `format`/`link`/`ctl` entries elsewhere in `MediaCtlConfig` — is **left
completely alone**; only these 3 node names are swapped for the live ones.

## 5. Worked example: tracing two real slots

Using the actual shipped config,
[`libcamhal_configs-acpi-mixed-d3-ar0234-isx031.json.example`](config/linux/ipu75xa/libcamhal_configs-acpi-mixed-d3-ar0234-isx031.json.example):

### Slot `DES0.CH00` — an AR0234 is physically there

1. Boot: `availableSensors` includes the generic entry `"ar0234"` → the pre-existing
   liveness check (`checkAvailableSensor`, unmodified) finds *some* ar0234 somewhere on
   the board → [`sensors/ar0234.json`](config/linux/ipu75xa/sensors/ar0234.json) gets opened.
2. Inside it, profile `ar0234_acpi-1` names `acpiName: \_SB_.PC00.DES0.CH00.SER0.CAM0` on
   its `VIDEO_PIXEL_ARRAY` node.
3. `acpiName2EntityName()` resolves that ACPI path to the live kernel entity, e.g.
   `"ar0234 c-0"`.
4. Prefix check: entity starts with `"ar0234 "`, and this profile's own model
   (`ar0234_acpi-1`) expects prefix `"ar0234 "` → **profile accepted**.
5. `bindActiveTopology()` walks the live graph outward from `"ar0234 c-0"` and discovers,
   say, `"Intel IPU7 CSI2 1"` and `"Intel IPU7 ISYS Capture 4"` — **not** the hardcoded
   `"Intel IPU7 CSI2 0"` / `"Intel IPU7 ISYS Capture 0"` written in the JSON — and
   overwrites the 3 node names with those.
6. Camera is registered with the correct real plumbing; every RAW/ISP/tuning field from
   the hand-authored JSON is untouched.

### Slot `DES0.CH00` — but on the *other* wiring order (an ISX031 is there instead)

1. Same profile `ar0234_acpi-1` is tried first (it's just the next entry in the file).
2. `acpiName2EntityName()` resolves `\_SB_.PC00.DES0.CH00.SER0.CAM0` to `"isx031 c-0"`
   this time, because that's what's physically wired there.
3. Prefix check fails (`"isx031 "` ≠ `"ar0234 "`) → **profile silently skipped**, nothing
   registered from it.
4. The matching `isx031-1` entry in `autoDiscoverSensors` (same ACPI path, YUV path
   instead of RAW) is the one that actually claims this slot.

### Slot with nothing physically connected (today's lab state for AR0234 positions)

1. `acpiName2EntityName()` finds no live entity at all and returns an empty string.
2. The prefix check trivially fails against an empty string.
3. Profile skipped, no crash, no placeholder camera registered — this is exactly the
   "no sensor found at this ACPI path" behavior already confirmed expected while no
   AR0234 hardware is attached yet.

## 6. Why existing boards can't be affected

| Guard | Effect |
|---|---|
| `autoDiscoverAcpiTopology` defaults to `false`, and isn't set anywhere in the active `/etc/camera/ipu75xa/libcamhal_configs.json` | None of the code above even runs today on the live system. |
| Model-prefix match before accepting a profile | A profile can never get bound to the wrong sensor kind. |
| `bindActiveTopology()` refuses profiles that already have `links`/`routings`/`formats`, or node types other than generic/receiver/pixel-array | Can't accidentally rewrite a fully custom, already-wired profile — it only applies to the specific "bare ACPI" shape it was designed for. |
| `vcCount`/`vcId`/`vcGroupId` from JSON always wins over discovered values | A board that hand-tuned virtual-channel numbers keeps them exactly as written. |
| A failure anywhere (no entity, discovery failure) skips only that one profile | One missing or miswired sensor can't take down the rest of the camera list. |

## 7. Still unverified (needs the physical AR0234 hardware)

- Actual RAW capture + ISP/3A/tuning correctness through a *discovered* (not hardcoded)
  CSI2/capture pair.
- Simultaneous RAW + YUV streaming across both DES0 and DES1.
- That the real board's DES0/DES1 wiring matches what
  `max96724_mixed_d3_ar0234_isx031.asl` assumes.

See [MIXED_AR0234_ISX031_SETUP.md](MIXED_AR0234_ISX031_SETUP.md) for the step-by-step
bring-up plan once the hardware is attached.
