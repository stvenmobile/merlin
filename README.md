# Merlin

Merlin is an indoor robot built to carry things around the house, such as a laundry hamper, cat litter or a case of soft drinks. It has two main goals:

- **Carry a payload of up to 25 lb (11 kg)**
- **Navigate on its own using an RPLidar**

> **Status: early build.** The chassis and drivetrain are assembled. Power, fusing and motor control come next. There is no software in this repo yet, and Merlin has not been tested with a load.

## Layout

Merlin is built in three levels, so the lidar can see out below the load:

```
  +--------------------------+
  |      carrier bucket      |   Top: payload
  +--------------------------+
     |      [ lidar ]     |      Middle: open on all sides
  +--------------------------+
  |  Jetson, motor control,  |   Base: electronics,
  |  battery, motors         |   battery and drive
  +--------------------------+
     (O)                (o)
    drive               omni
```

## Hardware

| Part | Choice |
|---|---|
| Main computer | NVIDIA Jetson Orin Nano |
| Low-level controller | ESP32-S3 (N16R8), connected to the Jetson by USB |
| Motor drivers | 2 × Cytron MD10C |
| Motors | 2 × Modern Robotics 12 V DC motors with encoders |
| Gearboxes | goBILDA 53:1 spur gearboxes |
| Wheels | 2 powered wheels in front, 2 unpowered omni wheels at the rear |
| Navigation sensor | RPLidar |
| Battery | 3S LiPo, 11.1 V, 5200 mAh |

### Dimensions

| | mm | inches (approx.) |
|---|---|---|
| Electronics bay | 230 × 230 | 9 × 9 |
| Outer chassis, not including wheels | 304 × 380 | 12 × 15 |
| Axle spacing, front to rear | 190 | 7.5 |

### Power

- The battery feeds everything through a 15 A main fuse.
- Each motor driver and the 5 V converter has its own fuse.
- The Jetson has a separate fuse and power switch, so it can stay on while the motors are off.
- A planned emergency stop button will cut power to the motors.

## Roadmap

- [x] Assemble the chassis and drivetrain
- [ ] Wire the power system and fuses
- [ ] Install and bench-test the motor drivers
- [ ] Read the wheel encoders and add speed control
- [ ] Add the emergency stop
- [ ] Mount the lidar level and carrier bucket
- [ ] Map the house and navigate autonomously
- [ ] Test with increasing loads, up to 25 lb

## Still to decide

- Close-range sensors for obstacles the lidar can't see, above or below its scan height
- Carrier bucket size and mounting
- Wheels with better grip for heavier loads

## Credits

The chassis began as a build of the DB1 robot from DroneBot Workshop's [Build a REAL Robot](https://dronebotworkshop.com/build-a-real-robot/) series, and has since been modified.

## License

See [LICENSE](LICENSE).
