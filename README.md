# iris_mid360_d435i仿真模型
根据下面的流程，可以在gazebo中创建一个带有mid360和d435i的无人机仿真模型
## 版本要求：Ubuntu 20.04 + ROS Noetic + PX4-v1.13.3

## 1 PX4安装
### 1.1 下载PX4源码：  
```
git clone -b v1.13.3 https://github.com/PX4/PX4-Autopilot.git --recursive
```
### 1.2 更新子模块
```
cd PX4-Autopilot/
git submodule update --init --recursive
```
### 1.3 安装工具链
```
cd ..
bash ./PX4-Autopilot/Tools/setup/ubuntu.sh
```
### 1.4 编译PX4源码
```
cd PX4-Autopilot/
make px4_sitl_default gazebo
```
### 1.5 安装MAVROS
```
sudo apt-get install ros-noetic-mavros ros-noetic-mavros-extras
sudo /opt/ros/noetic/lib/mavros/install_geographiclib_datasets.sh
```
### 1.6 修改环境变量  
在主目录的.bashrc文件中添加如下命令，其代表可以运行PX4固件中的launch文件
```
source ~/PX4-Autopilot/Tools/setup_gazebo.bash ~/PX4-Autopilot ~/PX4-Autopilot/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/PX4-Autopilot
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/PX4-Autopilot/Tools/sitl_gazebo
```

## 2 复制模型
### 2.1 复制文件夹
将`iris_mid360_d435i`，`Mid360`,`D435i`,`livox_mid40`这四个文件夹全部拷贝到`~/PX4-Autopilot/Tools/sitl_gazebo/models`路径下

### 2.2 修改csv文件路径 
修改`~/Mid360/Mid360.sdf`中第71行为自己的路径
```
<csv_file_name>/home/lzc/PX4_Autopilot/Tools/sitl_gazebo/models/livox_mid40/scan_mode/mid360.csv</csv_file_name>
```

## 3 Livox相关驱动配置
### 3.1下载并编译Livox-SDK2和 livox_ros_driver2
```
mkdir -p livox_ws/src
cd ~/livox_ws/src/
git clone https://github.com/Livox-SDK/livox_ros_driver2.git
git clone https://github.com/Livox-SDK/Livox-SDK2.git
 
cd Livox-SDK2/
mkdir build
cd build
cmake .. && make -j
sudo make install
 
cd livox_ros_driver2/
source /opt/ros/noetic/setup.sh
./build.sh ROS1
```
### 3.2 编译配置livox_laser_simulation
由于使用mid360需要依赖livox_ros_driver2,需先完成livox_ros_driver2的编译
```
cd ~/Model/
#直接将仿真功能包复制到 livox_ws/src下
cp livox_laser_simulation ~/livox_ws/src


cd livox_ws/
code livox_points_plugin.cpp
# 将第54行的内容改为自己电脑实际的csv文件路径
# 例如：std::string file_name = "/home/lzc/PX4_Autopilot/Tools/sitl_gazebo/models/livox_mid40/scan_mode/mid360.csv";
 
# 将101行改为自己需要的点云格式：0->PointCloud；1/2->PointCloud2；3->CustomMsg

# 编译
cd ~/livox_ws/
catkin_make
```
如果安装过多个livox_laser_simulation库可能会出现打不开雷达的问题，如果有，请修改`Mid360.sdf`中的41行
```
name='gazebo_ros_laser_controller' filename='liblivox_laser_simulation.so'>
```

## 4.配置realsense相机
### 4.1 编译realsense_ros_gazebo
```
mkdir -p realsense_ws/src
cd  ~/Model/
cp realsense_ros_gazebo ~/realsense_ws/src

cd realsense_ws/
catkin_make
```

### 4.2 连接共享库
在`realsense_ws/devel/lib`目录下得到了`librealsense_gazebo_plugin.so`共享库  
查询gazabo插件位置：
```
echo $GAZEBO_PLUGIN_PATH
```
将`librealsense_gazebo_plugin.so`文件复制到输出的路径下，再把`realsense_ros_gazebo`文件夹复制到`~/PX4-Autopilot/Tools/sitl_gazebo/models`路径下

## 4.3 复制launch文件
把`/launch/iris_mid360_d435i.launch`复制到`~/PX4-Autopilot/launch`文件下，运行
```
roslaunch px4 iris_mid360_d435i.launch
```
即可在gazebo中加载出模型，且有相机和雷达数据传输，可以进一步使用该模型进行单机仿真

# 补充 iris_mid360多机仿真

将`iris_mid360`这个文件夹拷贝到`~/PX4-Autopilot/Tools/sitl_gazebo/models`路径下.  
把`/launch/iris_mid360.launch和multi_uav_mid360.launch`复制到`~/PX4-Autopilot/launch`文件下，即可运行单机和多机的mid360雷达仿真