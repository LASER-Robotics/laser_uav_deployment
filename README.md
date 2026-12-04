# LASER UAV Deployment

`laser_uav_deployment` contains the setup scripts, flight-controller firmware and SD-card templates, motor thrust-curve tools, ROS 2 launch files, and example `tmux` sessions used to deploy the LASER UAV System (LUS) on a physical UAV's onboard computer.

## Repository layout

| Path | Contents |
| --- | --- |
| `scripts/computer_setup/` | Onboard Ubuntu setup scripts (hibernation, legacy network names, `systemd-networkd`/netplan, `ROS_DOMAIN_ID`, dual-boot clock). |
| `scripts/pixhawk_setup/` | Generator for PX4 SD-card XRCE-DDS configuration (`generate_sdcard_config.sh`). |
| `scripts/autostart.py` | ROS 2 node that automatically triggers takeoff on PX4 once preflight checks, estimation, arming and Offboard mode are confirmed. |
| `miscellaneous/fcu_configs/` | Prebuilt LUS firmware binaries for PX4 and ArduPilot, plus the PX4 SD-card `etc/` output folder. |
| `miscellaneous/netplan/` | Static Ethernet + Wi-Fi Netplan template (`01-netcfg.yaml`). |
| `miscellaneous/udev_rules/` | USB-to-serial udev rule mapping the flight controller to `/dev/fcu`. |
| `miscellaneous/motor_model/` | Thrust-curve fitting (`thrust_curve.py`), plotting (`model_to_graph.py`) and example measurement files. |
| `config/` | Example sensor configuration (`example_sensor_config.yaml`). |
| `launch/` | ROS 2 launch files for PX4 DDS (`px4.launch.py`), ArduPilot micro-ROS (`ap.launch.py`) and onboard sensors (`sensors.launch.py`). |
| `tmux/` | Ready-to-adapt `tmuxinator` sessions for physical UAV flights (`one_drone_px4/`, `one_drone_ap/`). |

## Prerequisites

Install LUS on the onboard computer first (Ubuntu 22.04 and ROS 2 Humble):

```bash
mkdir -p ~/git
cd ~/git
git clone https://github.com/LASER-Robotics/laser_uav_system.git
cd laser_uav_system
./install.sh
```

When prompted by `./install.sh`:

1. Answer `true` to **"This is a real uav?"**. This exports `REAL_UAV="true"` and installs the `real` Gitman group (including `laser_uav_deployment`, `laser_uav_drivers`, `Micro-XRCE-DDS-Agent`, `micro-ROS-Agent`, `px4_msgs`, and `ardupilot_msgs`).
2. Set `UAV_NAME` (for example, `uav1`) and `UAV_TYPE` (for example, `x500` or `lr7pro`).
3. Install the sensor SDKs needed for your hardware (RealSense, Livox, and/or LX Camera).

Install `tmux` and `tmuxinator` if you plan to use the example flight sessions:

```bash
sudo apt-get install -y tmux tmuxinator
```

Verify that your shell exports the expected environment variables in `~/.bashrc`:

| Variable | Example | Purpose |
| --- | --- | --- |
| `REAL_UAV` | `true` | Selects wall-clock timing (`use_sim_time=false`) and real-hardware API behavior. |
| `UAV_NAME` | `uav1` | ROS namespace and TF prefix for this vehicle. |
| `UAV_TYPE` | `x500` | Default airframe parameter profile (`x500` or `lr7pro`). |
| `ROS_DOMAIN_ID` | `1` | DDS domain ID isolating each physical vehicle on shared networks. |

---

## 1. Onboard computer setup

Run the scripts in `scripts/computer_setup/` **from inside that directory** because `configurate_network.sh` references `../../miscellaneous/netplan/01-netcfg.yaml` via a relative path:

```bash
cd ~/laser_uav_system_ws/src/laser_uav_deployment/scripts/computer_setup
```

### Disable sleep and hibernation

Prevent the onboard computer from suspending while idle or during field operations:

```bash
./disable_hibernation.sh
```

### Use predictable network interface names (`eth0`, `wlan0`)

The supplied Netplan template expects `eth0` and `wlan0`. Update GRUB and reboot to enable legacy interface naming:

```bash
./fix_network_interface_names.sh
sudo reboot
```

### Configure static Ethernet and Wi-Fi with `systemd-networkd`

Disable NetworkManager and apply a static Netplan configuration:

```bash
./disable_network_manager.sh
./configurate_network.sh
```

> **Warning:** `configurate_network.sh` deletes all existing files in `/etc/netplan/` before installing `01-netcfg.yaml` and running `sudo netplan apply`. Run it with local console access or verify your static IP and gateway carefully so you do not lose SSH connectivity.

`configurate_network.sh` prompts interactively for:

- Wi-Fi SSID and password
- Static Wi-Fi IPv4 address (applied with `/24`) and gateway
- Static Ethernet IPv4 address (applied with `/24`)

When using an Ethernet LiDAR such as the **Livox Mid-360**, choose an Ethernet IP in the same subnet as the sensor (for example, host `192.168.1.5` with the LiDAR at `192.168.1.1xx`) and match `host_net_info` and `lidar_configs[].ip` in `livox_ros_driver2/config/MID360_config.json`.

### Match `ROS_DOMAIN_ID` to `UAV_NAME`

`adjust_ros_domain_id.sh` extracts the trailing number from `$UAV_NAME` (for example, `uav9` -> `9`) and replaces an existing `ROS_DOMAIN_ID=...` line in `~/.bashrc`:

```bash
grep -q "ROS_DOMAIN_ID" ~/.bashrc || echo "export ROS_DOMAIN_ID=0" >> ~/.bashrc
./adjust_ros_domain_id.sh
source ~/.bashrc
```

### Fix dual-boot clock offset (optional)

Only needed if the computer dual-boots Windows and Ubuntu:

```bash
./fix_dualboot_time_offset.sh
```

### Configure the `/dev/fcu` udev rule and serial permissions

Both `px4.launch.py` and `ap.launch.py` default to `serial_port:=/dev/fcu`. Connect the USB-to-UART adapter wired to your flight controller and inspect its USB identifiers:

```bash
lsusb
udevadm info -a -n /dev/ttyUSB0 | grep -E 'idVendor|idProduct|ID_USB_INTERFACE_NUM'
```

Edit [miscellaneous/udev_rules/99-usb-serial.rules](miscellaneous/udev_rules/99-usb-serial.rules) to match your adapter's `idVendor`, `idProduct`, optional `ID_USB_INTERFACE_NUM`, and your Linux username (`OWNER`):

```udev
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6011", ENV{ID_USB_INTERFACE_NUM}=="03", SYMLINK+="fcu", OWNER="lus", MODE="0666"
```

Install and reload the rule, and grant serial port access to your user:

```bash
sudo cp ../../miscellaneous/udev_rules/99-usb-serial.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo usermod -aG dialout "$USER"
ls -l /dev/fcu
```

Log out and back in after adding your user to `dialout`. Because `px4.launch.py` launches `sudo MicroXRCEAgent ...`, run `sudo -v` before starting a `tmux` session or configure a targeted `sudoers` rule for `/usr/local/bin/MicroXRCEAgent`.

---

## 2. Flight controller setup

### Flash LUS firmware

Prebuilt firmware binaries are included under [miscellaneous/fcu_configs/firmwares/](miscellaneous/fcu_configs/firmwares/):

| Autopilot | Board | File |
| --- | --- | --- |
| PX4 v1.15 (LUS) | Pixhawk 6C | `miscellaneous/fcu_configs/firmwares/px4_autopilot/px4_1_15_pixhawk6c_lus.px4` |
| PX4 v1.15 (LUS) | MicoAir H743v2 | `miscellaneous/fcu_configs/firmwares/px4_autopilot/px4_1_15_micoair-h743v2_lus.px4` |
| ArduPilot (LUS) | Pixhawk 6C | `miscellaneous/fcu_configs/firmwares/ardupilot/ap_pixhawk6c_lus.apj` |

Flash the appropriate file as a custom firmware image in QGroundControl (PX4 or ArduPilot) or Mission Planner (ArduPilot).

After flashing, complete the standard flight-controller calibration before autonomous testing:

- Select the airframe geometry and verify motor ordering and spin directions (propellers removed).
- Calibrate gyroscope, accelerometer, level horizon, compass, and radio transmitter.
- Map RC switches for arming, a safe manual takeover mode (Stabilized / Position / AltHold), and autonomous control (`Offboard` on PX4 or `GUIDED` on ArduPilot).
- Configure ESC protocol (for PX4 with ESC telemetry, DShot bidirectional is enabled by the SD-card script below), battery voltage/failsafe thresholds, and safety switch behavior.

### PX4: generate SD-card XRCE-DDS configuration

Make sure `UAV_NAME` and `ROS_DOMAIN_ID` are exported in your shell, then run `generate_sdcard_config.sh` **from `scripts/pixhawk_setup/`**:

```bash
cd ~/laser_uav_system_ws/src/laser_uav_deployment/scripts/pixhawk_setup
./generate_sdcard_config.sh
```

This generates two files under `miscellaneous/fcu_configs/sdcard_config/etc/`:

- **`etc/extras.txt`** — starts the XRCE-DDS client over serial at 2,000,000 baud with the vehicle namespace:
  ```text
  uxrce_dds_client start -t serial -d /dev/ttyS3 -b 2000000 -n <UAV_NAME>
  usleep 100000
  ```
- **`etc/config.txt`** — sets the DDS domain/key, serial baud rates, bidirectional DShot, and MAVLink port allocation:
  ```text
  param set UXRCE_DDS_DOM_ID <ROS_DOMAIN_ID>
  param set UXRCE_DDS_KEY 1
  param set SER_TEL1_BAUD 0
  param set SER_TEL2_BAUD 2000000
  param set DSHOT_TEL_CFG 0
  param set DSHOT_BIDIR_EN 1
  param set MAV_0_CONFIG 101
  param set MAV_1_CONFIG 103
  param set MAV_2_CONFIG 0
  ```

Copy the generated `etc/` directory onto the root of the flight controller's microSD card and power-cycle the FCU.

> **Note:** `/dev/ttyS3` corresponds to `TELEM2` on Pixhawk 6C. If you wire the onboard computer to a different UART or flight controller board (such as MicoAir H743v2), adjust the `-d /dev/ttyS*` device in `etc/extras.txt` and the corresponding `SER_TEL*_BAUD` parameter in `etc/config.txt`.

### ArduPilot: configure serial DDS

`ap.launch.py` connects `micro_ros_agent` to the flight controller at `2000000` baud on `/dev/fcu`. On the ArduPilot controller, configure the wired UART (`SERIALx`) for DDS:

- `DDS_ENABLE = 1`
- `SERIALx_PROTOCOL = 45` (DDS XRCE)
- `SERIALx_BAUD = 2000` (2,000,000 baud)
- `DDS_DOMAIN_ID = <ROS_DOMAIN_ID>` (must match the onboard computer)

Notes specific to `laser_uav_hw_api`'s ArduPilot interface (`ap_api.launch.py`):

- Firmware topics use fixed `/ap/...` paths, so one ArduPilot vehicle per `ROS_DOMAIN_ID` is required.
- `ap_api` consumes body-rate + normalized-thrust commands (`nmpc_mode: "angular_rates_and_thrust"`).
- `ap_api` rejects ROS `/hw_api/arm` and `/hw_api/disarm` calls when `real_uav=true`; arm and switch to `GUIDED` mode via the RC transmitter.

---

## 3. Airframe and motor thrust-curve calibration

Before flying a real vehicle, calibrate the physical parameters in your `uav.yaml` (or `laser_uav_managers/params/laser_uavs/<UAV_TYPE>.yaml`):

- `mass`: measured total takeoff mass in kg (including battery, onboard PC, sensors and payload).
- `inertia`: diagonal inertia `[Ixx, Iyy, Izz]` in kg·m².
- `n_motors`, `G1`, `G2`, `c_thrust`: rotor count, arm-geometry allocation matrix, motor inertia gain, and thrust coefficient.
- `thrust_min`, `thrust_max`, `total_thrust_max`, `omega_max`: per-motor thrust, total thrust and angular-rate limits.
- `quadratic_motor_model.a` and `.b`: static thrust-to-normalized-throttle curve.

### Fit `quadratic_motor_model` (`a` and `b`)

`miscellaneous/motor_model/thrust_curve.py` fits the model $\text{throttle} = a\sqrt{T_{\text{motor}}} + b$ from either a single-motor thrust stand or hover tests at multiple weights:

```bash
cd ~/laser_uav_system_ws/src/laser_uav_deployment/miscellaneous/motor_model
python3 thrust_curve.py example_uav.yaml
```

Three input templates are provided:

| File | Measurement method | Required keys |
| --- | --- | --- |
| `example_test_stand.yaml` | Single motor on a thrust stand (`num_motors: 1`). | `num_motors`, `mass` (kg-force), `throttle` (`[0, 1]`). |
| `example_uav.yaml` | Full UAV hover throttle at several known weights. | `num_motors`, `mass` (kg), `throttle` (`[0, 1]`). |
| `example_uav_pwm.yaml` | Full UAV hover PWM values at several known weights. | `num_motors`, `mass` (kg), `pwm_min`, `pwm_max`, `pwm_throttle`. |

The script prints the estimated thrust at 50% and 100% throttle as a sanity check, displays a fit plot, and writes `output.yaml`. Copy `a` and `b` from `output.yaml` into `multirotor_parameters.quadratic_motor_model` in your `uav.yaml`. You can also plot an existing `(ka, kc)` curve with `model_to_graph.py`.

### Match controller and hardware API modes

Ensure `control_input_mode` in `px4_api.yaml` matches `nmpc_controller.nmpc_mode` in `nmpc_controller.yaml`:

- `angular_rates_and_thrust` (recommended starting point on real hardware): LUS sends body rates and normalized collective thrust to the flight controller's inner rate loop.
- `individual_thrust`: LUS sends normalized per-motor commands directly (`ActuatorMotors`), bypassing the FCU mixer (requires verified `G1`, `G2`, `c_thrust` and ESC telemetry).

---

## 4. Onboard sensors and static transforms

`sensors.launch.py` reads a YAML list of sensors, publishes a `tf2_ros/static_transform_publisher` from `<UAV_NAME>/fcu` to `<UAV_NAME>/<name>/link` for each entry, and includes the matching driver launch file from `laser_uav_drivers`.

Example configuration ([config/example_sensor_config.yaml](config/example_sensor_config.yaml)):

```yaml
/**/**:
  ros__parameters:
    sensors:
      - name: "livox"
        type: "livox"
        transform: [0.0, 0.0, 0.05, 0.0, 0.0, 0.0] # [x, y, z, roll, pitch, yaw]

      - name: "realsense_front"
        type: "realsense"
        transform: [0.08, 0.0, 0.0, 0.0, 0.0, 0.0]
        # config_file_path: "/path/to/custom_realsense.yaml" # optional

      - name: "s11_front"
        type: "lx_camera"
        transform: [0.08, 0.0, 0.0, 0.0, 0.0, 0.0]
        # config_file_path: "/path/to/custom_lx_camera.yaml" # optional
```

Supported `type` values:

| `type` | Included driver launch | Optional `config_file_path` |
| --- | --- | --- |
| `livox` | `livox_ros_driver2/launch/msg_MID360_launch.py` | Configured via `livox_ros_driver2/config/MID360_config.json` |
| `realsense` | `realsense2_camera/launch/rs_camera.launch.py` | Defaults to `realsense2_camera/params/default.yaml` |
| `lx_camera` | `lx_camera_ros/launch/lx_camera_ros.launch.py` | Defaults to `lx_camera_ros/params/default.yaml` |

Measure `transform: [x, y, z, roll, pitch, yaw]` (metres and radians) from the FCU center to each sensor's mounting frame, and keep `fast_lio.yaml`'s `transform.fcu_frame`, `world_frame`, `lidar_frame`, and `imu_frame` consistent with `<UAV_NAME>` and the Livox sensor `name`.

---

## 5. Launch files and utilities

### `px4.launch.py`

Starts `sudo MicroXRCEAgent serial --dev <serial_port> -b 2000000` if `MicroXRCEAgent` is not already running:

```bash
ros2 launch laser_uav_deployment px4.launch.py serial_port:=/dev/fcu
```

| Argument | Default | Description |
| --- | --- | --- |
| `serial_port` | `/dev/fcu` | Serial device connected to the PX4 flight controller. |

### `ap.launch.py`

Starts `micro_ros_agent serial -v4 -b 2000000 -D <serial_port>` if `micro_ros_agent` is not already running:

```bash
ros2 launch laser_uav_deployment ap.launch.py serial_port:=/dev/fcu
```

| Argument | Default | Description |
| --- | --- | --- |
| `serial_port` | `/dev/fcu` | Serial device connected to the ArduPilot flight controller. |

### `sensors.launch.py`

Publishes static transforms and starts the configured sensor drivers. Requires `UAV_NAME` in the environment:

```bash
export UAV_NAME=uav1
ros2 launch laser_uav_deployment sensors.launch.py sensors_start_file:=/path/to/sensors.yaml
```

| Argument | Default | Description |
| --- | --- | --- |
| `sensors_start_file` | `""` | Path to the sensor configuration YAML file. |

### `autostart.py` (PX4)

Automates the takeoff service trigger once the safety pilot arms the vehicle and switches PX4 to Offboard mode:

```bash
ros2 run laser_uav_deployment autostart.py
```

The node subscribes to `/<UAV_NAME>/hw_api/diagnostics` and `/<UAV_NAME>/estimation_manager/estimation`. Once position estimation is received and diagnostics report `preflight_checks_passed`, `armed`, and `offboard_mode`, it calls `/<UAV_NAME>/control_manager/takeoff` once and exits.

> **Note:** `autostart.py` is intended for **PX4** setups (`ap_api` does not populate `preflight_checks_passed`). On ArduPilot, trigger takeoff manually via `laser_uav_tui` or `ros2 service call /<UAV_NAME>/control_manager/takeoff std_srvs/srv/Trigger {}`.

---

## 6. Example real-UAV `tmux` sessions

The [tmux/](tmux/) directory provides two complete, self-contained `tmuxinator` templates modeled on real LUS flight deployments:

| Session | Target setup | Windows included |
| --- | --- | --- |
| [tmux/one_drone_px4/](tmux/one_drone_px4/) | PX4 + Livox Mid-360 + IMU filter + FAST-LIO + LUS managers | `px4_communication`, `sensors`, `fast_lio`, `estimation_manager`, `control_manager`, `planning_manager`, `tui`, `commands`, `odometry`, `rosbag_record` |
| [tmux/one_drone_ap/](tmux/one_drone_ap/) | ArduPilot + FCU odometry (`hw_api/odometry`) + LUS managers | `ap_communication`, `estimation_manager`, `control_manager`, `planning_manager`, `tui`, `commands`, `odometry`, `rosbag_record` |

### Customize before flying

Copy the matching session directory to your mission workspace (or edit a local copy) and review its `configs/` files:

1. **`session.yml`**: Check `pre_window` (`UAV_NAME`, `UAV_TYPE`, `REAL_UAV=true`) and `serial_port` (`/dev/fcu`).
2. **`configs/uav.yaml`**: Insert your vehicle's measured `mass`, `inertia`, `G1`, thrust bounds, and fitted `quadratic_motor_model.{a, b}`.
3. **`configs/sensors.yaml`**: Enable only the sensors mounted on your drone and enter their measured transforms relative to `<UAV_NAME>/fcu`.
4. **`configs/fast_lio.yaml`** (PX4 + Livox): Update `transform.{fcu_frame, world_frame, lidar_frame, imu_frame}` to match your `UAV_NAME` and Livox sensor name.
5. **`configs/estimation_manager.yaml`**: Keep `initial_odometry_source: "fast_lio_odom"` for Livox/FAST-LIO, or switch to `"px4_api_odom"` for GNSS/EKF2 flight without LiDAR (and disable the `fast_lio` window).
6. **`configs/control_manager.yaml`** and **`configs/planning_manager.yaml`**: Check `takeoff.height`, `safe_area` bounds, and `minco.max_velocity` / `minco.max_acceleration`.
7. **`configs/topics.yaml`**: Update `/uav1/...` topic prefixes to match your `UAV_NAME`.

### Launch the session

```bash
cd ~/laser_uav_system_ws/src/laser_uav_deployment/tmux/one_drone_px4
./start.sh
```

(Or `tmux/one_drone_ap` for ArduPilot.) `start.sh` links `session.yml` to `.tmuxinator.yml` and starts the `tmux` session.

---

## 7. Pre-flight verification checklist

Always run the first verification on the bench **with propellers removed**:

1. **FCU link**: Confirm `/dev/fcu` exists, `MicroXRCEAgent` or `micro_ros_agent` connects cleanly, and `/<UAV_NAME>/hw_api/diagnostics` and `/<UAV_NAME>/hw_api/imu` publish at the expected rates.
2. **Sensors & TF**: Check `ros2 topic hz` on LiDAR/camera streams and verify the static TF tree (`<UAV_NAME>/fcu` -> `<UAV_NAME>/<sensor>/link`).
3. **State estimation**: Move the UAV by hand and verify in the `odometry` or `tui` window that `/<UAV_NAME>/estimation_manager/estimation` responds smoothly with the right sign in X (forward), Y (left), Z (up), and yaw (CCW positive).
4. **Control & planning readiness**: Confirm `estimation_manager`, `control_manager`, and `planning_manager` reach the `active` lifecycle state without timeouts or errors in `laser_uav_tui`.
5. **Safety & logging**: Verify the RC manual takeover switch overrides Offboard/Guided immediately, enable `safe_area` in `control_manager.yaml` if flying in a bounded area, and start the prepared `ros2 bag record` command in the `rosbag_record` window before arming.
6. **Takeoff and landing**: Arm the vehicle with the RC transmitter, switch to Offboard (PX4 — `autostart.py` triggers takeoff automatically) or Guided (ArduPilot — trigger takeoff from TUI or `control_manager` window), verify stable hover before sending `goto` / `trajectory_path` commands, and land via TUI or `control_manager/land`.

## License

`laser_uav_deployment` is distributed under the [BSD 3-Clause License](LICENSE).
