# OmniLink-Edge：端边协同工业测控系统

> **架构形态：** PC 上位机 + 嵌入式主控 + 多路工业传感器

项目仓库地址：https://github.com/DavidRedVest/OMNILINK-EDGE

## 项目方案介绍

### 1.功能介绍

- 上位机可以监测多个传感器 
- 中控向下通过RS485连接多个传感器，向上通过USB口连接PC
- 传感器，有多个机位，每个机位都有传感器

使用场景如下：

- 设置传感器ID：拿到一个传感器后，通过上位机设置它的ID，然后把它放在某个机位
- 中控监测传感器的状态：在线/离线，上位机周期性的读取传感器信息
- 中控读取传感器数据，上位机周期性的读取这些数据
- 上位机显示传感器状态、显示传感器数据
- 上位机可以读取中控、各个传感器的程序版本信息，升级固件

### 2.硬件方案 
### 

![](images/hard_describe.png) 

- 上位机：功能强大，方便操作，比如记录历史数据、图像化数据显示、升级硬件程序
- 中控：在上位机和传感器之间转发数据，当传感器很多时，不使用中控无法快速准确获得各个传感器数据
- 传感器：采集数据，上报数据

### 3.软件方案 

#### 3.1 上位机方案 

- 界面使用LVGL编写，界面和底层数据通过JSON进行隔离，方便更换GUI
- 数据传输基于libmodbus，可以使用ModebusRTU协议，也可以使用ModbusTCP协议
- 自定义协议，以实现设备ID写入、设备状态监测、数据读写、程序升级等功能

#### 3.2 中控方案 

中控程序复杂，基于FreeRTOS编写，中控程序分为两个：

- Bootloader
- 应用程序

中控的Flash划分如下：

 ![](images/software_flash_config.png) 

中控上电后，首先运行Bootloader，它根据配置信息决定是否启动App1还是App2，还是运行Bootloader本身。

- Bootloader：接收上位机下发的固件，升级APP
- App1或App2：平时运行的程序，手机传感器数据，等待上位机读取

上位机和中控Bootloader的程序框架如下：

![](images/pc_control_boot.png) 

上位机和中控APP的程序框图如下：

![](images/pc_control_app.png)  



#### 3.3 传感器方案 

传感器上的程序也分为2个：

- Bootloader（用于升级应用程序）
- 应用程序

传感器的Flash划分如下：

![](images/software_flash_config.png)

传感器上电之后，首先运行Bootloader，它根据配置信息决定是否启动APP1或APP2，还是运行Bootloader本身：

- Bootloader：上位机给中控下发传感器的固件，中控再把它传给传感器的Bootloader，Bootloader升级APP
- App1或App2：平时运行的程序，读取传感器数据，返回给中控

中控APP和传感器Bootloader的程序框架如下：

![](images/midcontrol_sensor_comu.png) 



中控APP和传感器APP的程序框架如下：

![](images/midcontrol_sensor_app_comu.png)  



#### 3.4 技术难点 

难点在于如何保证多个传感器数据上报以及上位机下发不丢包，因为它不仅仅是单块板子了，还可以集联多个，所以它的拓展性很强。后期还可以非常方便的给传感器进行批量升级；另外在工厂场景下，会涉及到数据监控，产线情况监控等场景。项目涉及上位机开发、FreeRTOS程序开发、裸机程序开发、单片机控制。涉及传感器数据通信、传感器协议定义、程序升级等。一套代码如何适应不同的主控芯片、不同的操作系统。




