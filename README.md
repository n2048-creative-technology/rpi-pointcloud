# rpi-pointcloud

**Placeholder repo — no code committed yet.** Intended purpose (per the
original one-line description): stream and filter a point cloud from an
Intel RealSense D415 depth camera on a Raspberry Pi.

There is currently nothing here to build, flash, or run — just this README.
If this project is still wanted, it needs: a capture script (likely
`pyrealsense2` + `open3d` or `pcl` for filtering), a defined output
format/transport (file, network stream, ROS topic, etc.), and hardware
requirements (which Pi model, RealSense D415 wired how — USB3 is required
for the D415's depth stream bandwidth).

See the related `realsense-d415-hardware` skill/notes on this account for
D415 wiring and power considerations if you pick this back up.
