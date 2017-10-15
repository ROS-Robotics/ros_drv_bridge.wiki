### **ROS_DRV_BRIDGE 架构介绍**

我们把上层ROS系统发出的底盘驱动指令的解析以及对运动速度的控制和底盘实时速度和计算里程计数据等功能统一划归在底盘控制系统中完成

ROS_DRV_BRIDGE 程序就是建立在上层软件ROS系统与底盘实时控制系统之间数据交换的桥梁。

**程序功能架构图**

![](http://www.easy-water.cn/robot/img/robot.png)

![](http://www.easy-water.cn/img/bridge1_v3.png)
[![Watch the video]](http://www.easy-water.cn/robot/video/wx_control.mp4)


### Robot Drive-Kit 套件组成：
 包括有 2个6.5吋直驱轮毂电机车轮和驱动器，一个内置IMU的底盘控制器。(两轮支持载重量可达50KG)

 车轮前进速度控制范围：0.01米/秒 ~ 1米/秒

 控制误差 < 5%

![](http://www.easy-water.cn/img/bridge_v5.jpg)

已安装到通用轮式开发平台的介绍

https://github.com/ROS-Robotics/Webot-ROS-Setup-Docment/wiki/Webot-通用轮式机器人开发平台说明详解





