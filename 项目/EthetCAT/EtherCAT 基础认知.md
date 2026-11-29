# 全称
EtherCAT = Ethernet Control Automation Technology (以太网控制自动化技术)
# 技术定位与底层特点
- 定位：超高速以太网现场总线，是一种修改以太网底层的实时以太网方案
- 物理层：沿用标准以太网物理层->硬件驱动性架构，对软件协议栈的性能依赖性最小(可定制化程度高)
- 链路层：抛弃标准的以太网的[[CSMA/CD机制]]，修改链路层以保障实时性
ethercat的物理层与以太网类似(EtherType)
IPV4 0x8000
IPV6 0x86DD
ErherCAT 0x88A4

# 硬件与传输参数
- 传输速率：100Mbit/s (100base-TX)
- 传输介质：超 5 类屏蔽网线、光纤
- 设备硬件要求：
    - 主站：普通网卡即可实现
    - 从站：必须使用专用从站控制芯片
    
# 起源与标准化

- 开发方：德国 Beckhoff（倍福）公司
- 推广组织：ETG（EtherCAT Technology Group）协会
- 时间线：2003 年推向市场，2007 年成为国际标准
# 以太网为什么不适合
## 带宽利用率 
![[Pasted image 20261120102203.png]]
以太网帧的长度最小要求：82bit
## 
# EtherCAT slave station
ESC通识
ECAT Procesing Unit内部包括：
- Moniting 
- PHY_Management
- FMMU
- SyncManager
- Distributed_Clocks(DC分布式时钟)
- EEPROM(

# SOES
ethercat精简版的从站**Simple EtherCAT Slave**
针对 EtherCat 协议实现的从站（Slave）代码库，名为SOES
不同于ethercat官方的从站，==soes属于是开源==，轻量化，为嵌入式场景而刻意裁切过的，运行时用的ram也没有官方多
其次，官方的虽然也是free，但是它要求注册会员，其次那个ssc tool用来生成从站协议栈代码的东西特别难用，恶心到我了

# SOEM
全称：Simple Open EtherCAT Master Library
是一个上位机的程序，用来充当ethercat的主站
它给的示例工程里面就包涵了几个示例程序

|程序|用途|
|---|---|
|`slaveinfo`|扫描总线，显示从站型号、厂商 ID、PDO 映射、状态等，最适合先用来检测连接|
|`ec_sample`|完整示例：初始化主站、进入运行状态、循环收发 PDO、读取 SDO、处理异常|
|`simple_ng`|更简洁的主站初始化和通信示例|
|`eni_test`|演示如何使用 ENI 网络配置 XML|
|`eoe_test`|测试 EoE，即 Ethernet over EtherCAT|
|`eepromtool`|读写从站 EEPROM|
|`firm_update`|通过 FoE 给从站升级固件|
可以通过运行直接执行，也可以通过写以下命令运行
``` bash
cd 该目录下
sudo build/sample/xxxx程序/xxxx程序
```
具体的看[[SOEM使用]]

# PDO PDI

# SDO

# FMMU

# MailBox

# EEPROM

# Distributed_Clocks

# SyncManager

# PHY_Management


