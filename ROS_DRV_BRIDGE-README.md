### **ROS_DRV_BRIDGE 架构介绍**

我们把上层ROS系统发出的底盘驱动指令的解析，和对前进速度的控制以及底盘实时速度数据的回传等功能 统一划归在底盘控制系统中完成

ROS_DRV_BRIDGE 程序就是建立在上层软件ROS系统与底盘实时控制系统之间数据交换的桥梁。

**程序功能架构图**


![](http://www.easy-water.cn/img/bridge1_v2.png)


