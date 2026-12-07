# ACPI Camera Discovery: Setup and Implementation

Updated: 2026-12-04. Branch: `sensor-auto-discover`, including working-tree changes.
Baseline: local `main`, not a freshly fetched upstream revision.

This replaces the original pre-hardware bring-up note. The separate
[older design explainer](MIXED_AR0234_ISX031_CHANGES_EXPLAINED.md) still describes
an intermediate implementation: its `autoDiscoverAcpiTopology` flag and
common-config per-slot `acpiName` entries no longer apply.

## 1. Validation Status

- The user reports successful streaming with this implementation.
- On 2026-12-04, the installed IPU75XA common config and HAL plugin matched the
  source configuration and built plugin byte-for-byte.
- Independent `gst-inspect-1.0 icamerasrc` enumeration found six discovered YUV
  cameras, two dynamically bound RAW cameras and two retained static RAW aliases.
- The paths below were checked against the live `media-ctl -p` output.
- No fresh streaming test was performed during this documentation update.
- D457 multi-output auto-discovery is not implemented/validated by this work.

## 2. Why Both Configuration Lists Exist

The essential configuration is:

```json
{
  "Common": {
    "platform": "IPU7",
    "availableSensors": ["acpi", "ar0234"],
    "autoDiscoverSensors": [
      "acpi",
      { "name": "ar0234", "profile": "ar0234" }
    ],
    "videoStreamNum": 2
  }
}
```

This is a minimal explanatory example. The actual
[IPU75XA config](config/linux/ipu75xa/libcamhal_configs.json) retains other
sensor candidates, including the static `ar0234-a-0` and `ar0234-b-2` entries.

### Why `acpi` Is in `availableSensors`

`CameraParserInvoker::parseSensors()` first obtains candidates from
`getAvailableSensors(availableSensors)` and iterates only those results.
An entry solely in `autoDiscoverSensors` is therefore never processed.

Here `acpi` is a dispatcher token, not a sensor model. The existing availability
code admits this token even when no media entity is literally named `acpi`.

| In `availableSensors` | In `autoDiscoverSensors` | Behavior |
|---|---|---|
| No | Yes | Not processed |
| Yes | No | Legacy loader opens `sensors/acpi.json` |
| Yes | Yes, plain `"acpi"` | Enumerate live ACPI sensor slots; do not load `sensors/acpi.json` |

The first list selects candidates; the second selects discovery instead of
static profile loading. This reuses the earlier discovery branch's mechanism.

### Why `acpi` Has No Profile

For supported passthrough formats, the kernel supplies the live sensor entity,
active routes, bus format, sizes and frame intervals. The HAL constructs runtime
camera/mode metadata from those queries and disables PSYS processing for that
camera. There is no need to read per-camera static node/mode tables.

RAW Bayer processing cannot derive calibration, 3A tuning, ISP graph selection
or intended ISP outputs from media topology. The optional `profile` selects
[sensors/ar0234.json](config/linux/ipu75xa/sensors/ar0234.json), which supplies
these settings together with the AIQB and ISP graph. Other RAW models can use
the same profile-loading mechanism, subject to the restrictions below.

## 3. What Is Discovered

| Property | Generic ACPI passthrough | RAW profile discovery |
|---|---|---|
| Physical sensor | Live entity and firmware slot | Profile ACPI sensor identity matched to live model |
| Public device name | Generated `acpi-N` | Kept from profile, e.g. `ar0234_acpi-1` |
| CSI receiver/capture | Active media graph | Active media graph |
| VC count/ID | Receiver routes | Discovered values replace parsed count/ID |
| Modes/formats | Driver enumeration for active bus code | Retained from tuning profile |
| FPS | Driver query when available | Retained profile metadata |
| ISP/AIQB | Not needed for supported passthrough | Sensor-specific assets required |
| Initial routing | Must already exist | Must already exist |

This is startup discovery, not hotplug monitoring. Restart the camera application
after graph/hardware changes. Discovery does not invent kernel support or ISP tuning.

## 4. Startup Flow, A to Z

1. Firmware/SSDT describes the devices. The kernel probes sensors, serializers,
   deserializers and receivers and exposes media entities and device nodes.
2. `mc-setup.sh` programs sensor formats, SerDes routes, CSI routes and capture
   formats. HAL discovery does not replace this initial graph setup.
3. HAL media enumeration records entity names, device nodes, pads and links.
   `populateEntityNamesFromSysfs()` reads firmware paths through
   `/sys/dev/char/<major>:<minor>/device/firmware_node/path`.
4. `parseCommon()` opens `libcamhal_configs.json`. Lookup checks the current
   directory first, then the config directory. `CAMERA_CFG_PATH` overrides the
   compiled directory; give it a trailing `/`.
5. `JsonCommonParser` parses the candidate list and discovery maps. Plain
   `"acpi"` becomes an entry with an empty entity string; RAW `profile` values
   are stored separately alongside the same discovery entries.
6. `getAvailableSensors()` admits `acpi` and checks configured models such as
   `ar0234`. Explicit entity entries remain supported and bypass fixed logical
   name/CSI-suffix availability checks.
7. For the generic `acpi` entry, `getAcpiSensorEntities()` enumerates sensor-type
   media entities with firmware paths, regardless of their ISX031-style names
   or Linux I2C bus numbers.
8. The slot matcher accepts firmware suffixes `DESd.CHc.SERs.CAMn`, including
   `CH00` form. It calculates `N = DES_index * 4 + channel_index + 1`.
   A map sorts candidates by slot. Multiple entities at one slot are rejected
   as ambiguous. Models configured with RAW profiles are excluded from this scan.
9. `runAutoDiscovery("acpi-N", liveEntity)` constructs a new camera record.
   `SensorNodeDiscovery::discover()` walks the already-active chain.
10. `MediaControl::discoverActiveChain()` starts at sensor stream 0 and follows
    enabled output links. On each intermediate subdevice, it matches the incoming
    sink pad/stream against an active route, updates the stream ID and follows
    that route's source pad. Ambiguous routes/links are rejected.
11. `probeActiveTopology()` reads active pad formats and the terminal capture
    format. `discover()` maps a supported receiver bus code to a pixel format,
    enumerates sensor sizes for that code and queries FPS/receiver VC information.
    If size enumeration yields no modes, it uses the active size.
12. `buildMediaCtlConf()` constructs runtime nodes, links and source-pad format
    records for each size. Mode setup can later apply these generated records;
    the discovery queries themselves do not establish initial hardware routing.
13. Generated stream metadata and names are published to `icamerasrc`, where
    applications select `device-name=acpi-N`.
14. Separately, the RAW `profile` entry loads its JSON. For each profile camera,
    the parser resolves the `VIDEO_PIXEL_ARRAY` ACPI path and checks the live
    entity's model prefix. Wrong-model/missing slots are skipped.
15. `bindActiveTopology()` walks the RAW chain and replaces the parsed runtime
    video-node list with discovered capture, receiver and sensor names. It keeps
    RAW tuning/mode data. The parser replaces RAW VC count/ID; an explicit
    profile group ID is retained, otherwise a discovered fallback is used.
16. The retained RAW name, e.g. `ar0234_acpi-1`, is registered. Its sensor supplies
    Bayer input, and PSYS/ISP produces requested NV12 output.

## 5. All Eight Camera Paths

Snapshot: 2026-12-04. Bus/subdevice numbers are observations, not hardcoded
discovery settings. All ACPI suffixes below have prefix `\_SB_.PC00.`.

| Device name | ACPI suffix | Live sensor entity | Sensor device | Serializer entity |
|---|---|---|---|---|
| `ar0234_acpi-1` | `DES0.CH00.SER0.CAM0` | `ar0234 12-0010` | `/dev/v4l-subdev19` | `max96717 3-0040` |
| `acpi-2` | `DES0.CH01.SER1.CAM1` | `isx031 15-001a` | `/dev/v4l-subdev14` | `max96717 5-0040` |
| `acpi-3` | `DES0.CH02.SER2.CAM2` | `isx031 17-001a` | `/dev/v4l-subdev16` | `max96717 7-0040` |
| `acpi-4` | `DES0.CH03.SER3.CAM3` | `isx031 19-001a` | `/dev/v4l-subdev18` | `max96717 9-0040` |
| `acpi-5` | `DES1.CH00.SER0.CAM0` | `isx031 14-001a` | `/dev/v4l-subdev13` | `max96717 4-0040` |
| `acpi-6` | `DES1.CH01.SER1.CAM1` | `isx031 16-001a` | `/dev/v4l-subdev15` | `max96717 6-0040` |
| `acpi-7` | `DES1.CH02.SER2.CAM2` | `isx031 18-001a` | `/dev/v4l-subdev17` | `max96717 8-0040` |
| `ar0234_acpi-8` | `DES1.CH03.SER3.CAM3` | `ar0234 20-0010` | `/dev/v4l-subdev20` | `max96717 10-0040` |

In the next table `pad/stream` denotes a media pad and local stream ID.
Each sensor outputs pad0/stream0 into its serializer sink0/stream0; all eight
serializer routes are `0/0 -> 1/0`.

| Device | DES route | CSI receiver | CSI route | Capture entity / device | VC ID/count |
|---|---|---|---|---|---|
| `ar0234_acpi-1` | DES0 `0/0 -> 6/0` | CSI2 0 | `0/0 -> 1/0` | ISYS Capture 0 / `/dev/video0` | 0/2 |
| `acpi-2` | DES0 `1/0 -> 6/1` | CSI2 0 | `0/1 -> 2/0` | ISYS Capture 1 / `/dev/video1` | 1/2 |
| `acpi-3` | DES0 `2/0 -> 7/0` | CSI2 1 | `0/0 -> 3/0` | ISYS Capture 10 / `/dev/video10` | 0/2 |
| `acpi-4` | DES0 `3/0 -> 7/1` | CSI2 1 | `0/1 -> 4/0` | ISYS Capture 11 / `/dev/video11` | 1/2 |
| `acpi-5` | DES1 `0/0 -> 4/0` | CSI2 2 | `0/0 -> 1/0` | ISYS Capture 16 / `/dev/video16` | 0/4 |
| `acpi-6` | DES1 `1/0 -> 4/1` | CSI2 2 | `0/1 -> 2/0` | ISYS Capture 17 / `/dev/video17` | 1/4 |
| `acpi-7` | DES1 `2/0 -> 4/2` | CSI2 2 | `0/2 -> 3/0` | ISYS Capture 18 / `/dev/video18` | 2/4 |
| `ar0234_acpi-8` | DES1 `3/0 -> 4/3` | CSI2 2 | `0/3 -> 4/0` | ISYS Capture 19 / `/dev/video19` | 3/4 |

DES0 is `max96724 1-0027` at `/dev/v4l-subdev5`; DES1 is `max96724 2-0027`
at `/dev/v4l-subdev3`. Full CSI entity names start with `Intel IPU7`; receiver
devices are `/dev/v4l-subdev0`, `/dev/v4l-subdev1` and `/dev/v4l-subdev2`.
DES0's two-trio outputs serve CSI2 0 and 1; DES1's two-trio output serves CSI2 2.
Camera-side MIPI lanes and DES output C-PHY trios are different connections.

### Example A: `acpi-3`, Split-Output YUV

1. Firmware suffix is `DES0.CH02.SER2.CAM2`; `0 * 4 + 2 + 1 = 3` gives `acpi-3`.
2. Start at `isx031 17-001a` pad0/stream0, then `max96717 7-0040` sink0/stream0.
3. Serializer source1/stream0 enters DES0 sink2/stream0.
4. DES0 routes to source7/stream0, linked to CSI2 1 sink0/stream0.
5. CSI2 1 routes to source3/stream0, linked to capture 10 (`/dev/video10`).
6. The HAL reads UYVY 1920x1536 and enumerates driver sizes/FPS, then builds
   runtime mode records and publishes `acpi-3`.
7. No `sensors/acpi.json` or `sensors/isx031-3.json` is loaded for this camera.
   `acpi-3.1` is unnecessary: the receiver is discovered, not encoded in the name.

For `acpi-4`, the same process follows DES0 sink3 -> source7/stream1 -> CSI2 1
sink0/stream1 -> source4/stream0 -> capture 11. Notice that stream IDs can change
at each hop; a stream number is not a capture number or a physical link number.

### Example B: `ar0234_acpi-1`, RAW

1. The RAW profile's CAM0 ACPI identity resolves to `ar0234 12-0010`, so the
   model check accepts it. The generic scan excludes this configured RAW model.
2. Its chain reaches DES0 source6/stream0, CSI2 0 and capture 0.
3. Binding constructs this runtime node list; the source profile no longer
   specifies fixed CSI or capture names:

```json
[
  { "name": "Intel IPU7 ISYS Capture 0", "videoNodeType": "VIDEO_GENERIC" },
  { "name": "Intel IPU7 CSI2 0", "videoNodeType": "VIDEO_ISYS_RECEIVER" },
  { "name": "ar0234 12-0010", "videoNodeType": "VIDEO_PIXEL_ARRAY" }
]
```

4. Parsed `vcCount: 4` becomes discovered count 2 in memory; VC ID is 0.
5. Sensor input is SGRBG10 1920x1200. Requested NV12 1280x960 is an ISP output,
   not the input mode. Tuning comes from `AR0234_GRBG.IPU75XA.aiqb` and
   `gcss/AR0234.IPU75XA.bin` plus the RAW profile.

For `ar0234_acpi-8`, the sensor identity resolves to `ar0234 20-0010`, its chain
ends at CSI2 2/capture19, and discovered VC ID/count are 3/4. The six other RAW
slot candidates resolve to ISX031 entities and are skipped as wrong-model slots.
There is no passthrough `acpi-1` or `acpi-8` in this combination.

## 6. What Gets Cleared or Overwritten

- Discovery never rewrites installed JSON, AIQB or graph files.
- YUV discovery constructs a new in-memory camera, mode list and stream metadata.
- RAW binding clears each parsed runtime `MediaCtlConf.videoNodes` vector and
  inserts discovered capture/receiver/sensor names. Other profile data is retained.
- RAW VC count/ID are overwritten in memory using receiver routes. An explicit
  profile group ID remains; discovery's group fallback is 0 for multiplexed paths.
- RAW binding rejects parsed links/routes/formats or unsupported video-node types.
  It does not automatically convert every existing static RAW profile.
- It does not delete aliases or unused files. `ar0234-a`/`ar0234-b` are still
  independently loaded by the actual default candidate list. Thus there are ten
  logical entries for eight physical cameras. Do not treat aliases as independent
  hardware or open an alias and discovered profile for the same sensor together.
- Mode setup can apply generated YUV link/format records. Compatible formats on
  shared enabled paths and initial `mc-setup.sh` routing remain prerequisites.

## 7. Changes Compared with Local Main

`main` loads static sensor profiles. Its `acpi` token opens `sensors/acpi.json`,
whose modes and CSI/capture names are hand-authored. This branch adds:

| Files | Change |
|---|---|
| `modules/v4l2/v4l2_device.h`, `v4l2_subdevice.cc` | Subdevice format/routing/mode/frame-interval query helpers |
| `src/v4l2/MediaControl.h/.cpp` | Stream-aware enabled-chain traversal and ACPI sensor enumeration |
| `src/platformdata/SensorNodeDiscovery.h/.cpp` | Active-hop queries, passthrough mode construction, FPS/VC discovery, RAW topology binding |
| `src/platformdata/CameraTypes.h`, `JsonCommonParser.cpp` | Store/parse discovery entries and optional entity/profile values |
| `src/platformdata/CameraParserInvoker.cpp` | Dispatch legacy loading, explicit discovery, generic ACPI enumeration and RAW profiles |
| `src/platformdata/CameraSensorsParser.h/.cpp` | Register discovered cameras and bind RAW profiles; accept correct `vcGroupId` spelling and legacy spelling |
| `src/iutils/Utils.h/.cpp` | Supported passthrough bus-code to capture-format mapping |
| `src/iutils/ModuleTags.h/.cpp`, `src/platformdata/CMakeLists.txt` | Register/build discovery code |
| `config/linux/ipu75xa/libcamhal_configs.json` | Select generic ACPI discovery plus the RAW tuning profile, replacing eight fixed YUV entities |
| `config/linux/ipu75xa/sensors/ar0234.json` | Remove sixteen fixed CSI/capture node entries; keep sensor identities/tuning |
| IPU75XA/IPU8 AR0234 JSON, AIQB and graph assets | Separate `pr-108` tuning/mode updates; IPU8 assets are not needed for this PTL test |
| README, examples and bring-up notes | Documentation/examples rather than discovery logic |

Relative to tested baseline `43fc1cc`, YUV graph discovery already existed. Later
changes add RAW profile binding, generic logical names and firmware-slot scanning.
The intermediate `autoDiscoverAcpiTopology` flag and common per-slot ACPI map
were removed. Top-level installation CMake retains its original mechanism.

## 8. Scope and Remaining Limitations

Generic does not yet mean arbitrary camera topology:

- Naming still assumes `DESd.CHc.SERs.CAMn`, four links per DES, single-digit
  DES/SER/CAM indices and channels 0..3. Direct MIPI paths such as `PC00.CAM0`
  are outside this generic scanner.
- The walk starts at stream 0 and requires an unambiguous active chain.
  D457 depth/RGB/IR/IMU subdevices can occupy the same firmware slot. The scanner
  rejects ambiguity instead of generating `d4xx-N-depth`/`rgb` entries. D457 needs
  additional implementation and hardware tests; user success here covers 2D/RAW.
- Passthrough mappings cover supported UYVY, YUYV, RGB888 and RGB565 codes.
  GREY, depth-specific/FIXED and Bayer are not covered by this same mapper.
- Modes are enumerated only for the active bus code, with bounds of sixteen
  sizes and sixteen frame intervals, not every possible sensor format.
- A 4K camera still needs driver, bus format, downstream graph, IPU and GStreamer
  support. Discovery removes the old static mode table, not hardware limitations.
- Other RAW models need suitable tuning and compatible profiles with sensor ACPI
  anchors and no conflicting graph programming. `availableSensors` alone does
  not convert a static RAW profile into discovery.

## 9. Build, Install and Test

```bash
cd /home/user/syafiq/ipu_userspace/ipu7-camera-hal/build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr \
  -DCMAKE_INSTALL_SYSCONFDIR=/etc -DCMAKE_INSTALL_LIBDIR=lib \
  -DBUILD_CAMHAL_ADAPTOR=ON -DBUILD_CAMHAL_PLUGIN=ON \
  -DIPU_VERSIONS="ipu7x;ipu75xa;ipu8" -DUSE_STATIC_GRAPH=ON \
  -DUSE_STATIC_GRAPH_AUTOGEN=ON -DDYNAMIC_PAC_BUFFERS=10 ..
make && sudo make install
```

The normal install includes the common config, profiles, AIQB and graph files.
No example-copy step or extra CMake switch is needed. Back up local `/etc`
customizations before installing. Unused legacy sensor JSON files may remain
installed; presence does not mean they are loaded.

Prepare the graph, then inspect names from a directory without a shadow config:

```bash
cd /home/user/syafiq/ipu_userspace/drivers.camera.scaling.sensor/script/acpi
./mc-setup.sh
media-ctl -p
gst-inspect-1.0 icamerasrc
```

Test one YUV and one RAW camera, then the complete eight-camera command:

```bash
sudo -E gst-launch-1.0 icamerasrc num-buffers=150 num-vc=1 \
  scene-mode=normal device-name=acpi-3 printfps=true io-mode=dma_mode \
  ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' \
  ! glimagesink sync=false

sudo -E gst-launch-1.0 icamerasrc num-buffers=150 num-vc=1 \
  scene-mode=normal device-name=ar0234_acpi-1 printfps=true io-mode=dma_mode \
  ! 'video/x-raw(memory:DMABuf),drm-format=NV12,width=1280,height=960' \
  ! glimagesink sync=false
```

Use the same user identity for simultaneous HAL processes. This system's PSYS
device and HAL shared-memory permissions previously required root. A root-owned
camera shared-memory segment can block normal-user pipelines before capture;
never remove a segment while a camera process is attached.

Use `acpi-3`/`acpi-4`, not `acpi-3.1`/`acpi-4.1`; RAW names remain
`ar0234_acpi-1`/`ar0234_acpi-8`. The slot name no longer encodes the CSI receiver.