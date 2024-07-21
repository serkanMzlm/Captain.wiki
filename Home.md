This repository contains software written for ground vehicle control. The software is designed to be used both in the Gazebo Garden simulation environment and on a real vehicle. The vehicle attempts to avoid obstacles using mounted distance sensors (Lidar). To make the system more realistic, noise has been added to the sensors in the simulation environment. Future versions will include additions for artificial intelligence (AI) and image processing **For the most recent and detailed information, please refer to the [wiki](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/wiki) page.**

https://github.com/user-attachments/assets/59023c52-a4bc-4c01-aa8e-c8ea53fad5f9

### System Requirements
The code is based on the specifications of the computer on which it was written. With minor adjustments, it should work without issues on different versions as well. As an example, for those using ROS2 Foxy, the subscription functions need to be adjusted. In Foxy, subscription functions should be written as `function_type function_name(const data_type::SharedPtr msg)`. This requirement does not exist in Humble.
- **OS:** [Ubuntu 22.04 (Jammy Jellyfish)](https://releases.ubuntu.com/jammy/)
- **ROS2:** [ROS2 Humble](https://docs.ros.org/en/humble/index.html)
    - It is used for communication between packages.
    - Tools like RViz are used to analyze the data.
    - It is used to add models to the Gazebo environment.
- **Simulation Program:** [Gazebo Garden](https://gazebosim.org/docs/garden/install/)
    - It has been used for software testing
    - Different models and worlds have been added.

### Install
- Set the directory where the project will be downloaded (for example, the home directory is used in this example).

```bash
cd ~
git clone git@github.com:serkanMzlm/Vehicle-Control-Sotfware.git --recursive

# A branch can be downloaded directly.
git clone git@github.com:serkanMzlm/Vehicle-Control-Sotfware.git -b [branch_name]

# --recursive is used to download additional modules.
git clone git@github.com:serkanMzlm/Vehicle-Control-Sotfware.git
```

### Compile
- The path to the model should be added to the GZ_SIM_RESOURCE_PAT environment variable
- In Gazebo, any change made to the world environment directly affects the system; there is no need to rebuild anything.
```bash
export GZ_SIM_RESOURCE_PATH=/home/${USER}/Vehicle-Control-Sotfware/Tools/simulation/models"
```
- The purpose of the code specified in the [drive_launch.py](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/blob/main/src/modules/vehicle_control_software/launch/drive_launch.py#L16) file is to parse the data in GZ_SIM_RESOURCE_PATH to determine the environment in which the simulation will run and to locate the models. Therefore, ensure that 'GZ_SIM_RESOURCE_PATH' is correctly assigned.

```python
if gz_sim_resource_path:
    paths = gz_sim_resource_path.split(":")
    desired_path = None

    for path in paths:
        if "Vehicle-Control-Sotfware" in path:
            desired_path = path
            break
    
    if desired_path:
        directory = desired_path.split("/")
        sim_world_path = "/".join(directory[:-1])
        sim_world_file = simulation_world_path = Path(sim_world_path, "worlds", "land_vehicle.sdf")
        simulation = ExecuteProcess(cmd=["gz", "sim", "-r", sim_world_file])
    else:
        print("Vehicle-Control-Sotfware directory not found in GZ_SIM_RESOURCE_PATH.")
        simulation = ExecuteProcess(cmd=["gz", "sim"])
```

- Optionally, to have this command automatically executed every time a terminal is opened, it can be added to the `.bashrc` file.
- If you directly added it to the `.bashrc` file, run the `.bashrc` file once

```bash
echo "export GZ_SIM_RESOURCE_PATH=/home/${USER}/Vehicle-Control-Sotfware/Tools/simulation/models" >> ~/.bashrc 

source ~/.bashrc # or bash or simply restart the terminal
```
- When using the `bash` command to reload the terminal, it restarts the terminal session, while `source ~/.bashrc` reloads the .bashrc file, applying the changes for the current session

- Build the project.
    - First, build the packages located in src/include. For example, build and include the geometric_operations, num_tools, and time_utils packages in the system. We use these modules as libraries in the packages.
    
```bash
cd ~/Vehicle-Control-Sotfware
colcon build --packages-select geometric_operations num_tools time_utils
. install/setup.bash
```
```bash
#Builds all files in the project.
colcon build  
```

### Run
```bash
source /opt/ros/humble/setup.bash
source ~/Vehicle-Control-Sotfware/install/setup.bash
```

- To avoid entering the `source ~/Vehicle-Control-Sotfware/install/setup.bash` command every time a new terminal is opened, these commands are written to the `~/.bashrc` file.
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "source /home/${USER}/Vehicle-Control-Sotfware/install/setup.bash >> ~/.bashrc
```

- The control method is specified in the 'control_unit' variable in the params file to control the vehicle. By default, it is set to keyboard control. If desired, it can also be controlled using a joystick or an ESP8266.

1. **Keyboard controls are as follows**
```
    w
a   s   d   
    x
```
2. **Joystick control:** Control is achieved using the left joystick.
3. **ESP8266 control:** Joy data is sent to the computer's serial port via an interface prepared using [RemoteXY](https://remotexy.com/en/). 
    - To connect to the ESP8266 board, it is necessary to write the port to which the board is connected in the file_name variable in the params file. By default, it is /dev/ttyUSB0
    - The RemoteXY application is downloaded to the phone, and to connect to the access point broadcasted by ESP8266, you connect to `joy` in the Wi-Fi section. The password is `135798642`.
    - Arduino Code [nodemcu_esp8266.ino](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/blob/main/Tools/arduino/nodemcu_esp8266/nodemcu_esp8266.ino)

![remotexy](https://github.com/user-attachments/assets/29a6654e-0424-47bd-80db-8beaa7ec1d34)

- Instead of running each code individually, the launch file is executed.
```bash
ros2 launch vehicle_control_software drive_launch.py
```
- If files are to be launched individually, the path to the params file should be provided during the launch.
```bash
ros2 run commander commander_node  --ros-args --params-file /home/${USER}/Vehicle-Control-Sotfware/src/modules/vehicle_control_software/config/params.yml
```

### Features:
- Obstacle avoidance using a Lidar sensor.
- Adding models to the Gazebo environment using C++.
- Accessing and using packages located in different places.
- Recording camera data and camera calibration
- URDF files for RViz
- For vehicle control, RemoteXY (esp8266 NODEMCU), joystick, and keyboard can be used.

### Features to be Added:
- **Position Keeping:** The IMU sensor mounted on it will ensure that the vehicle remains continuously aware of its position during movement. Additionally, in the event of external disturbances, such as impacts, it will attempt to return to its previous position if its direction changes.
- **Sensor filtering and fusion:** Reducing noise in the sensors and using sensor fusion (EKF) to obtain more accurate results.
- **Control Methods:** One of the control methods such as PID, LQR, or MPC will be added.
- **Configure:** A menuconfig file will be added to facilitate the selection of packages.
- **Parallel Processing:** Threads will be used for parallel operations
- **Path Planning**
- **Motion Planning**
- **Mapping**
- **OpenCV:** Object detection, filtering noise in camera data, and applying masking to camera images
- **AI**
