The contents of the src folder
![tree_2](https://github.com/user-attachments/assets/57f86c7e-163f-45c6-be06-33fdc11a0627)

**1. [drivers:](https://github.com/serkanMzlm/Sensor-Drivers/tree/2b5228538e5d041b34f09c7f603990f4b1cd3ab6)** Libraries necessary for the operation of sensors are included. **(Not required in the simulation environment.)**

**2. [include:](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/tree/main/src/include)** Packages containing libraries that can be used across all packages are included. These packages cannot be executed with `ros2 run` they can only be added as libraries to other packages. During system setup, the packages in this directory are built first, and after being included in the system using the .install/setup.bash command, the other packages are built.
```cmake
find_package(geometric_operations REQUIRED) 
```
**3. [src:](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/tree/main/src)**
- **camera_calibration:** It allows for the calibration of the camera by taking images recorded by the camera.
- **camera_streamer:** The camera allows for the recording and playback of the broadcasted video.
- **commander:** The package that enables the vehicle to avoid obstacles around it operates by receiving and processing Lidar data broadcasted from the vehicle. The rules necessary for obstacle avoidance to function can be configured through the [config](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/blob/main/src/modules/vehicle_control_software/config/params.yaml#L6) file.
- **control_unit:** For the vehicle to move, a movement command must be sent by the user. This package allows configuring the control options for the vehicle according to the `control_unit` option specified in the [config](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/blob/main/src/modules/vehicle_control_software/config/params.yaml) file.
- **gz_bridge:** Intervention in the Gazebo simulation from an external C++ file is enabled. This package allows the specified model to be added after the Gazebo simulation environment is launched. Allows the position of the model or the model itself to be changed directly during runtime.
- **save_image:** Allows the data received from the camera to be saved as images.
- **vehicle_control_software:** It is created to manage the directories that should be in the build folder. Additionally, it contains config and launch files
- **filter_scan:** Filters laser scan data by angle and distance, and republishes it.
![rviz2_filter_scan_1](https://github.com/user-attachments/assets/d5942f57-4d68-45df-a2f0-f94f1fb69db3)
![rviz2_filter_scan_2](https://github.com/user-attachments/assets/abc50f50-1410-4ed0-8b58-2a4b180fe700)
  
**4. [arduino](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/tree/main/Tools/arduino):** Contains the code for the ESP8266 NodeMCU with RemoteXY installed.

**5. [simulation](https://github.com/serkanMzlm/Vehicle-Control-Sotfware/tree/main/Tools/simulation):** It is the package that contains the models and worlds in the simulation environment.