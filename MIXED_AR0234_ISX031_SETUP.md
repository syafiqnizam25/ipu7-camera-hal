# Mixed AR0234 (RAW) + ISX031 (YUV) Setup

Prepared ahead of hardware arrival. **No AR0234/ISX031 camera was physically
attached while preparing this**, so nothing below has been verified against the
actual mixed board yet -- only against code review, ASL cross-reference, and the
previously-connected 8x ISX031-only rig. Everything is ready to plug in and test.

## Target combination

| Deserializer | Links 0-1 | Links 2-3 |
|---|---|---|
| DES0 | AR0234 RAW | ISX031 YUV |
| DES1 | ISX031 YUV | AR0234 RAW |

This matches
`drivers.camera.scaling.sensor/acpi/ipu7/max96724_mixed_d3_ar0234_isx031.asl`
exactly (verified by reading its DESCH_CAM/CH00-CH03 blocks for both DES0 and DES1).

## What changed in ipu7-camera-hal (branch `sensor-auto-discover`)

- `src/platformdata/CameraTypes.h`, `JsonCommonParser.cpp`: new optional
  `autoDiscoverSensors[].acpiName` field and `autoDiscoverAcpiTopology` common-config
  flag. Both default to off/empty, so existing configs are unaffected.
- `src/platformdata/CameraParserInvoker.cpp`: when an `autoDiscoverSensors` entry
  has `acpiName`, the sensor's live subdev entity is resolved by ACPI path instead
  of a fixed name/I2C bus, and is skipped (not an error) if nothing matching is at
  that path. The CSI-port suffix in `availableSensors` is unused in this case.
- `src/platformdata/CameraSensorsParser.cpp`: sensor JSON entries named
  `<model>_acpi-N` (e.g. `ar0234_acpi-1`) are matched against the live ACPI path in
  their `VIDEO_PIXEL_ARRAY` node; a mismatch (wrong sensor model actually present)
  skips that entry instead of loading the wrong profile. When
  `autoDiscoverAcpiTopology` is set, a matched entry's sensor/CSI-receiver/capture
  video nodes are replaced with the live graph via the new
  `SensorNodeDiscovery::bindActiveTopology()`; its RAW formats, ISP graph, tuning,
  and all other settings are untouched. Discovered `vcCount`/`vcId`/`vcGroupId`
  only fill in when the JSON left them at defaults, same precedence as the
  existing YUV self-discovery path.
- `src/platformdata/SensorNodeDiscovery.{h,cpp}`: `bindActiveTopology()` requires
  an already-active chain (sensor -> ... -> capture node) and refuses to touch a
  profile that has its own `link`/`route`/`formats` entries or unexpected video
  node types -- it only ever replaces plain sensor/CSI-receiver/capture node
  identities, nothing that could reprogram shared hardware.
- `config/linux/ipu75xa/libcamhal_configs-acpi-mixed-d3-ar0234-isx031.json.example`
  (renamed from the earlier generic `-mixed.json.example`): lists all 8 DES
  positions for both ISX031 (`autoDiscoverSensors` + `acpiName`) and AR0234 (loaded
  via the existing `sensors/ar0234.json`, filtered by ACPI model match). Whichever
  4 positions are actually ISX031 vs AR0234 get kept automatically; the other 4
  candidate entries are silently skipped. This is why the same file works
  regardless of which DES ends up with which link assignment.
- `sensors/ar0234.json` is **unchanged** -- its 8 `ar0234_acpi-N` entries already
  cover every DES0/DES1 position; the new ACPI filtering decides at runtime which
  4 are real.

Nothing here changes behavior unless `autoDiscoverAcpiTopology` is explicitly set
in the active `libcamhal_configs.json` -- the existing 8x-ISX031 POR and any
plain `ar0234.json`-only deployment keep working exactly as before.

## Steps for tomorrow

1. Flash/load `max96724_mixed_d3_ar0234_isx031.asl`, reboot.
2. `cd drivers.camera.scaling.sensor/script/acpi && ./mc-setup.sh` (no args --
   programs every discovered DES/link regardless of model).
3. Confirm the graph: `media-ctl -d /dev/media0 -p` should show 4 `isx031 *` and
   4 `ar0234 *` entities, each with an enabled link reaching an `Intel IPU7 CSI2 N`
   / `ISYS Capture` pair.
4. Build/install as usual:
   ```sh
   cd ipu7-camera-hal/build
   cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr \
     -DCMAKE_INSTALL_LIBDIR=lib -DBUILD_CAMHAL_ADAPTOR=ON -DBUILD_CAMHAL_PLUGIN=ON \
     -DIPU_VERSIONS="ipu7x;ipu75xa;ipu8" -DUSE_STATIC_GRAPH=ON \
     -DUSE_STATIC_GRAPH_AUTOGEN=ON -DDYNAMIC_PAC_BUFFERS=10 ..
   make && sudo make install
   ```
5. Use the mixed example as the active config:
   ```sh
   sudo cp /etc/camera/ipu75xa/libcamhal_configs-acpi-mixed-d3-ar0234-isx031.json.example \
           /etc/camera/ipu75xa/libcamhal_configs.json
   ```
   (back up the existing `libcamhal_configs.json` first if you need to roll back).
6. `gst-inspect-1.0 icamerasrc` and check `device-name` lists 4 `isx031-N` and 4
   `ar0234_acpi-N` entries, each `(self discovered)` / bound to a live entity in the
   log (`CameraSensorsParser: run: bound 'ar0234_acpi-N' to active topology from
   '...'`).
7. Stream each camera individually first (`device-name=isx031-3`, then
   `device-name=ar0234_acpi-1`, etc.), then all 8 concurrently, and confirm each
   shows a distinct, correct image.

## Known limitation carried over from earlier sessions

`MediaControl::discoverActiveChain()` still requires exactly one matching active
route per hop; a graph with more than one plausible path from a given sink pad/
stream combination is rejected rather than guessed. If `mc-setup.sh` leaves any
link ambiguous, discovery for that camera will fail loudly (logged) rather than
silently pick the wrong one.

## Not verified yet (needs the physical mixed board)

- AR0234 RAW capture, ISP/3A, and tuning through the dynamically-bound topology.
- Simultaneous RAW + YUV streaming across both DES.
- Actual DES0/DES1 link-to-sensor wiring matching the ASL's assumed layout.
