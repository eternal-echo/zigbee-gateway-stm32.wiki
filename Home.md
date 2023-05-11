本项目是一个基于Zigbee无线网络的医疗监护系统，可以实现远程监护和数据存储分析。本项目通过传感器节点采集人体生理参数数据（如血压、血氧、脉率和体温等），使用Zigbee无线网络将数据传输到协调器网关，最终通过WiFi模块或NB-IoT模块上传至阿里云物联网平台实现远程监护和数据存储分析。  
![image](https://user-images.githubusercontent.com/78364027/220541477-7aeb1423-8f5c-4cba-ad53-54c569a3d04a.png)

## 传感器节点
传感器节点采用常用的传感器模块，包括血压模块、血氧模块、脉率模块和温度模块等，并使用CC2530进行数据采集和传输。传感器节点负责采集人体生理参数数据，并将数据通过Zigbee无线网络传输至协调器网关。  
修改Z-Stack中提供的Home Automation例程，将CC2530核心板作为zigbee传感器节点。  
目前使用一个DH11模块作为温度传感器，设置zigbee的Device ID、集群、属性等参数，编写DH11的驱动，通过CC2530将温度上报到zigbee协调器中。  

## 协调器
zigbee网关以STM32F103RET6作为主控，连接ESP8266或BC26模块。移植了阿里云提供的LinkSDK来进行子设备管理并与阿里云IoT平台建立连接。同时，zigbee网关通过串口命令控制 ZNP 模块，接收传感器节点的生理参数数据，并将数据上传至主控，最终通过WiFi模块或NB-IoT模块上传至阿里云物联网平台，实现远程监护和数据存储分析。    
代码的架构图如下：   
![image](https://user-images.githubusercontent.com/78364027/224266810-a648cba9-2be8-4a61-9320-3e57db805d44.png)

- 协调器网关使用STM32RET6作为主控，并且移植了RT-Thread实时操作系统
  - CC2530 Zigbee模块烧录ZNP固件，主控参考TI提供的[znp host framework](https://git.ti.com/cgit/znp-host-framework/znp-host-framework)，控制zigbee模块工作在协调器模式下，接收传感器数据
  - 分别使用BC26模块和ESP8266模块，适配LinkSDK的底层通信接口，将数据上传至阿里云物联网平台
  - 移植LinkSDK，与阿里云IoT平台建立连接，基于实现网关接入和子设备管理 

### APP
通过APP显示生理参数的数据和血压脉率的波形图：  
<img src=https://user-images.githubusercontent.com/78364027/224270406-169dd226-2ff7-40c6-9372-8d3b6a41af40.png width=30% />

- 显示生理参数：血压（舒张压、收缩压）、血氧、体温、脉率
- 显示血压和脉率的波形图
- 用户选择对应的传感器节点  
