## Launch Files

#### `hardware.launch`: 
startup all of the ros driver nodes for the hadware (camera, lidar, imu, arduino)

parameters:
- `camera_port` - default is `/dev/video0`
- `lidar_port` - default is `/dev/ttyACM1`
- `arduino_port` - default is `/dev/ttyACM0`

#### `sensors.launch`: 
hardware.launch without arduino node

parameters:
- `camera_port` - default is `/dev/video0`
- `lidar_port` - default is `/dev/ttyACM1`

#### `person_follow.launch`:
Startup `blob_detect` and `detect_person` nodes for following a person.