# Eight ISX031 Auto-Discovery Test

## Test Context

- Date: 2026-11-30
- Platform: Intel Panther Lake, IPU75XA, media device `/dev/media0`.
- Cameras: eight ISX031 YUV cameras behind two MAX96724 deserializers.
- HAL branch: `autodiscoversensor-rebased`, commit `098e1a3`, with additional uncommitted auto-discovery fixes and board-specific configuration installed at test time.
- Topology: DES0 links 0 and 1 use CSI2 0; DES0 links 2 and 3 use CSI2 1; DES1 uses CSI2 2. This is consistent with the 2+2T split topology; the active overlay was not independently verified in this record.
- The HAL reads the configured media graph; run `mc-setup.sh` before starting the HAL unless the graph has already been configured by another service or by the kernel.
- I2C bus numbers, entity names, device nodes, and configuration may change after a reboot or hardware change. The installed auto-discovery configuration still contains fixed entity names and CSI-port entries; check them against the live graph.

## Media Setup

Run from the driver repository:

```bash
cd ~/syafiq/ipu_userspace/drivers.camera.scaling.sensor/script/acpi
./mc-setup.sh
```

The recorded output was:

```text
WARN: cannot parse camera index from '\_SB_.LNK0'; expected a CAMn device; skipping
WARN: cannot parse camera index from '\_SB_.LNK1'; expected a CAMn device; skipping
WARN: cannot parse camera index from '\_SB_.LNK2'; expected a CAMn device; skipping
Discovered topology:
  DES0  \_SB_.PC00.DES0                    max96724 1-0027 -> Intel IPU7 CSI2 0 (capture base /dev/video0)
    SER0  \_SB_.PC00.DES0.CH00.SER0          max96717 5-0040
    CAM0  \_SB_.PC00.DES0.CH00.SER0.CAM0     isx031 13-001a  (model=isx031, hid=INTC113C)
          output pad 6 -> Intel IPU7 CSI2 0 (capture base /dev/video0)
    SER1  \_SB_.PC00.DES0.CH01.SER1          max96717 6-0040
    CAM1  \_SB_.PC00.DES0.CH01.SER1.CAM1     isx031 14-001a  (model=isx031, hid=INTC113C)
          output pad 6 -> Intel IPU7 CSI2 0 (capture base /dev/video0)
    SER2  \_SB_.PC00.DES0.CH02.SER2          max96717 7-0040
    CAM2  \_SB_.PC00.DES0.CH02.SER2.CAM2     isx031 15-001a  (model=isx031, hid=INTC113C)
          output pad 7 -> Intel IPU7 CSI2 1 (capture base /dev/video8)
    SER3  \_SB_.PC00.DES0.CH03.SER3          max96717 8-0040
    CAM3  \_SB_.PC00.DES0.CH03.SER3.CAM3     isx031 16-001a  (model=isx031, hid=INTC113C)
          output pad 7 -> Intel IPU7 CSI2 1 (capture base /dev/video8)
  DES1  \_SB_.PC00.DES1                    max96724 2-0027 -> Intel IPU7 CSI2 2 (capture base /dev/video16)
    SER0  \_SB_.PC00.DES1.CH00.SER0          max96717 9-0040
    CAM0  \_SB_.PC00.DES1.CH00.SER0.CAM0     isx031 17-001a  (model=isx031, hid=INTC113C)
          output pad 4 -> Intel IPU7 CSI2 2 (capture base /dev/video16)
    SER1  \_SB_.PC00.DES1.CH01.SER1          max96717 10-0040
    CAM1  \_SB_.PC00.DES1.CH01.SER1.CAM1     isx031 18-001a  (model=isx031, hid=INTC113C)
          output pad 4 -> Intel IPU7 CSI2 2 (capture base /dev/video16)
    SER2  \_SB_.PC00.DES1.CH02.SER2          max96717 11-0040
    CAM2  \_SB_.PC00.DES1.CH02.SER2.CAM2     isx031 19-001a  (model=isx031, hid=INTC113C)
          output pad 4 -> Intel IPU7 CSI2 2 (capture base /dev/video16)
    SER3  \_SB_.PC00.DES1.CH03.SER3          max96717 12-0040
    CAM3  \_SB_.PC00.DES1.CH03.SER3.CAM3     isx031 20-001a  (model=isx031, hid=INTC113C)
          output pad 4 -> Intel IPU7 CSI2 2 (capture base /dev/video16)

Configuration summary:
  DES0 LINK0     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video0
  DES0 LINK1     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video1
  DES0 LINK2     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video10
  DES0 LINK3     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video11
  DES1 LINK0     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video16
  DES1 LINK1     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video17
  DES1 LINK2     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video18
  DES1 LINK3     Sensor model    isx031
                 Stream          [single] 1920x1536  UYVY8_1X16    30.000 FPS -->  /dev/video19
```

## Eight-Camera GStreamer Test

The following is equivalent to the recorded command, formatted across lines. It requires a working graphical session for `glimagesink`; press Ctrl+C to stop the indefinite streams.

```bash
gst-launch-1.0 \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-1 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-2 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-3 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-4 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-5 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-6 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-7 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false \
  icamerasrc num-buffers=-1 num-vc=8 scene-mode=normal device-name=isx031-8 printfps=true io-mode=dma_mode ! 'video/x-raw(memory:DMABuf),drm-format=UYVY,width=1920,height=1536' ! glimagesink sync=false
```

For a single-camera test, set `num-vc=1` instead of `8`. When testing all eight together, every source uses `num-vc=8`.

### Recorded Log

```text
[11-30 14:02:21.854] CamHAL[INF] CameraParserInvoker: getAvailableSensors, Found IPU: IPU7
[11-30 14:02:21.854] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-1' from entity isx031 13-001a
[11-30 14:02:21.854] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:13-001a <=> CSI Port:0
[11-30 14:02:21.855] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev13
[11-30 14:02:21.855] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 0 of 2 on Intel IPU7 CSI2 0 (group 0)
[11-30 14:02:21.855] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 13-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.855] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-1' auto discovered!
[11-30 14:02:21.855] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-2' from entity isx031 14-001a
[11-30 14:02:21.855] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:13-001a <=> CSI Port:0
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev14
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 1 of 2 on Intel IPU7 CSI2 0 (group 0)
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 14-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.856] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-2' auto discovered!
[11-30 14:02:21.856] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-3' from entity isx031 15-001a
[11-30 14:02:21.856] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:13-001a <=> CSI Port:1
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev15
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 0 of 2 on Intel IPU7 CSI2 1 (group 0)
[11-30 14:02:21.856] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 15-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.856] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-3' auto discovered!
[11-30 14:02:21.856] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-4' from entity isx031 16-001a
[11-30 14:02:21.856] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:13-001a <=> CSI Port:1
[11-30 14:02:21.857] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev16
[11-30 14:02:21.857] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 1 of 2 on Intel IPU7 CSI2 1 (group 0)
[11-30 14:02:21.857] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 16-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.857] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-4' auto discovered!
[11-30 14:02:21.857] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-5' from entity isx031 17-001a
[11-30 14:02:21.857] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:17-001a <=> CSI Port:2
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev17
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 0 of 4 on Intel IPU7 CSI2 2 (group 0)
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 17-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.858] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-5' auto discovered!
[11-30 14:02:21.858] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-6' from entity isx031 18-001a
[11-30 14:02:21.858] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:17-001a <=> CSI Port:2
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev18
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 1 of 4 on Intel IPU7 CSI2 2 (group 0)
[11-30 14:02:21.858] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 18-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.858] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-6' auto discovered!
[11-30 14:02:21.858] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-7' from entity isx031 19-001a
[11-30 14:02:21.858] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:17-001a <=> CSI Port:2
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev19
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 2 of 4 on Intel IPU7 CSI2 2 (group 0)
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 19-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.859] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-7' auto discovered!
[11-30 14:02:21.859] CamHAL[INF] CameraParserInvoker: parseSensors: auto discovering sensor 'isx031-8' from entity isx031 20-001a
[11-30 14:02:21.859] CamHAL[INF] CameraSensorsParser: resolveCsiPortAndI2CBus: I2CBus:17-001a <=> CSI Port:2
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discoverFpsRange: self discovered fps range [30.00, 60.00] on /dev/v4l-subdev20
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discoverVcInfo: self discovered virtual channel 3 of 4 on Intel IPU7 CSI2 2 (group 0)
[11-30 14:02:21.859] CamHAL[INF] SensorNodeDiscovery: discover: self discovered 5 mode(s) for isx031 20-001a (mbus V4L2_MBUS_FMT_UYVY8_1X16 -> V4L2_PIX_FMT_UYVY)
[11-30 14:02:21.859] CamHAL[INF] CameraParserInvoker: parseSensors, 'isx031-8' auto discovered!
Setting pipeline to PAUSED ...
error: XDG_RUNTIME_DIR is invalid or not set in the environment.
[11-30 14:02:22.138] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev20 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.139] CamHAL[INF] CameraHal: already initialized, mInitTimes:2
[11-30 14:02:22.162] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev19 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.163] CamHAL[INF] CameraHal: already initialized, mInitTimes:3
[11-30 14:02:22.185] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev18 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.186] CamHAL[INF] CameraHal: already initialized, mInitTimes:4
[11-30 14:02:22.209] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev17 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.211] CamHAL[INF] CameraHal: already initialized, mInitTimes:5
[11-30 14:02:22.233] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev16 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.234] CamHAL[INF] CameraHal: already initialized, mInitTimes:6
[11-30 14:02:22.255] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev15 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.256] CamHAL[INF] CameraHal: already initialized, mInitTimes:7
[11-30 14:02:22.268] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev14 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
[11-30 14:02:22.269] CamHAL[INF] CameraHal: already initialized, mInitTimes:8
[11-30 14:02:22.280] CamHAL[ERR] V4l2_device_cc: GetControl: Device node /dev/v4l-subdev13 IOCTL VIDIOC_G_EXT_CTRLS error: Invalid argument
Pipeline is live and does not need PREROLL ...
Got context from element 'sink': gst.gl.GLDisplay=context, gst.gl.GLDisplay=(GstGLDisplay)"\(GstGLDisplayX11\)\ gldisplayx11-0";
Pipeline is PREROLLED ...
Setting pipeline to PLAYING ...
New clock: GstSystemClock
Redistribute latency...
Redistribute latency...
Redistribute latency...
Redistribute latency...
Redistribute latency...
Redistribute latency...
Redistribute latency...
Redistribute latency...
fps:30.0985   Camera name: isx031-7 Stream Id: 0
fps:30.8003   Camera name: isx031-3 Stream Id: 0
fps:32.3632   Camera name: isx031-1 Stream Id: 0
fps:30.0031   Camera name: isx031-2 Stream Id: 0
fps:32.1281   Camera name: isx031-8 Stream Id: 0
fps:32.0583   Camera name: isx031-6 Stream Id: 0
fps:30.5347   Camera name: isx031-5 Stream Id: 0
fps:32.0646   Camera name: isx031-4 Stream Id: 0
fps:30.0000   Camera name: isx031-1 Stream Id: 0
fps:30.0154   Camera name: isx031-3 Stream Id: 0
fps:30.0012   Camera name: isx031-7 Stream Id: 0
fps:29.9985   Camera name: isx031-6 Stream Id: 0
fps:29.9999   Camera name: isx031-2 Stream Id: 0
fps:30.0015   Camera name: isx031-8 Stream Id: 0
fps:30.0007   Camera name: isx031-5 Stream Id: 0
fps:30.0025   Camera name: isx031-4 Stream Id: 0
```

## Result and Caveats

- All eight cameras were reported as auto-discovered and each reported approximately 30 FPS in the supplied log. The total run duration and visual correctness of each image were not recorded.
- The `mc-setup.sh` output contained warnings for ACPI paths `LNK0`, `LNK1`, and `LNK2`; it nevertheless listed and configured the eight ISX031 cameras.
- `XDG_RUNTIME_DIR` was reported invalid or unset. The log shows an X11 GL display was acquired and the pipeline reached PLAYING, but display setup should be checked if windows do not appear.
- The HAL reported `VIDIOC_G_EXT_CTRLS` invalid-argument errors on all eight sensor subdevices; streaming continued. The specific unsupported control was not identified in this record.
- The `resolveCsiPortAndI2CBus` messages repeat a bus address for cameras behind the same port. Use the individual `auto discovering ... from entity` and `mc-setup.sh` lines to identify the configured starting entities; do not treat the repeated bus messages as proof of individual sensor identity.
- This test covers the displayed eight-ISX031 split topology only. Mixed RAW/YUV cameras, the non-split ASL, image correctness, and longer-duration stability were not verified here.