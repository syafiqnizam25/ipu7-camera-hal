# ipu7-camera-hal

This repository supports MIPI cameras through the IPU7 on Intel Lunar Lake platform.
There are 4 repositories that provide the complete setup:

- https://github.com/intel/ipu7-drivers - kernel drivers for the IPU and sensors
- https://github.com/intel/ipu7-camera-bins - IPU firmware and proprietary image processing libraries
- https://github.com/intel/ipu7-camera-hal - HAL for processing of images in userspace
- https://github.com/intel/icamerasrc/tree/icamerasrc_slim_api (branch:icamerasrc_slim_api) - Gstreamer src plugin

## Content of this repository:
- IPU7 HAL

## Build instructions:
- Dependencies: ipu7-camera-bins
    Please follow https://github.com/intel/ipu7-camera-bins README to install.

- Dependencies: libexpat-dev libjsoncpp-dev automake libtool libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev

- Build and install:
```sh
cd ipu7-camera-hal && mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=/usr \
-DCMAKE_INSTALL_LIBDIR=lib \
-DBUILD_CAMHAL_ADAPTOR=ON \
-DBUILD_CAMHAL_PLUGIN=ON \
-DIPU_VERSIONS="ipu7x;ipu75xa;ipu8" \
-DUSE_STATIC_GRAPH=ON \
-DUSE_STATIC_GRAPH_AUTOGEN=ON \
-DDYNAMIC_PAC_BUFFERS=10 \
..
make && sudo make install
```

## ACPI Mixed-Sensor Discovery

`config/linux/ipu75xa/libcamhal_configs-acpi-mixed-d3-ar0234-isx031.json.example`
is an opt-in example for the DES0/DES1 ACPI camera positions used by the ISX031
and AR0234 mixed setup (matches
`drivers.camera.scaling.sensor/acpi/ipu7/max96724_mixed_d3_ar0234_isx031.asl`).
It does not replace the default configuration automatically. Copy the complete board
configuration to a test directory, use the example as `libcamhal_configs.json` there,
and set `CAMERA_CFG_PATH` to that directory with a trailing `/` when testing. The
current working directory must not contain a different `libcamhal_configs.json`.

Each ISX031 entry supplies `acpiName` instead of a fixed media entity. The HAL
resolves the entity by ACPI path and checks its sensor model before discovering its
active path. For entries with `acpiName`, the CSI suffix in `availableSensors` is
not used to select the receiver. Existing entity-name and string entries keep their
original behavior.

The example enables `autoDiscoverAcpiTopology` for model-specific ACPI profiles.
The AR0234 profile retains its RAW formats, ISP graph, and tuning settings. For each
AR0234 profile entry, the HAL checks the model at its ACPI path and replaces the
sensor, CSI receiver, capture node, and virtual-channel information with the active
graph. Profiles with programmed links, routes, formats, or additional video-node
types are rejected in this mode. This remains an experimental opt-in; it does not
convert RAW sensors to the YUV-only `autoDiscoverSensors` path.

The media graph must already be configured before HAL initialization, for example
by `drivers.camera.scaling.sensor/script/acpi/mc-setup.sh`. This discovery reads
the active graph; it does not set up missing routing. The supplied AR0234 profile
expects its configured RAW mode and matching graph/tuning files. Validate the board's
actual sensor positions, formats, and routes, and test each camera individually and
concurrently before deploying. Mixed AR0234/ISX031 hardware has not yet been verified
with this experimental configuration.
