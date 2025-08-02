# MAVLink Position Estimation Library

A platform-agnostic C++ library for sending position estimates and global origin data to autopilots via MAVLink protocol.

## Features

- Send vision-based position estimates (`VISION_POSITION_ESTIMATE`)
- Set GPS global origin (`SET_GPS_GLOBAL_ORIGIN`) 
- Send heartbeat messages
- Process received MAVLink messages (heartbeat handling)
- Configurable system and component IDs
- Abstract serial communication interface for platform independence

## Dependencies

- **MAVLink C Library v2**: https://github.com/mavlink/c_library_v2 (specifically the `common` folder)
- Platform-specific communication implementation (Arduino UART example provided)

## Architecture

The library uses an interface-based design:

- `ISerialComm`: Abstract interface for serial communication
- `LocalPositionSensor`: Main class for MAVLink position messaging
- `UartComm`: Example Arduino UART implementation

## Usage

```cpp
#include "local_position_sensor.hpp"
#include "uart_comm.hpp"

// Create UART communication instance
UartComm uart_comm(Serial);

// Create position sensor (system_id=2, component_id=MAV_COMP_ID_VISUAL_INERTIAL_ODOMETRY)
LocalPositionSensor sensor(uart_comm);

// Send position estimate
sensor.send_vision_position_estimate(1.0f, 2.0f, -0.5f, 0.0f, 0.0f, 1.57f);

// Set global origin
sensor.send_set_gps_global_origin(47.641468, -122.140165, 56.0f, 1);

// Send heartbeat
sensor.send_heartbeat();
```

## Files

- `local_position_sensor.hpp/cpp` - Main position sensor class
- `serial_comm_interface.hpp` - Abstract communication interface  
- `uart_comm.hpp/cpp` - Example Arduino UART implementation