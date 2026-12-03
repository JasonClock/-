# SOEM使用

## SOEM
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

## 工程结构与工具操作

soem文件夹内

|位置|作用|
|---|---|
|`src/`|SOEM 核心：主站初始化、从站扫描、PDO、SDO、分布式时钟、通信状态处理等|
|`include/soem/`|对外提供的头文件和 API|
|`osal/`|操作系统适配层，支持 Linux、Windows 和实时内核|
|`oshw/`|网卡底层收发，并在 Linux 和 Windows 上实现 EtherCAT 原始数据帧通信|
|`samples/`|示例程序和测试工具|
|`contrib/`|RTEMS、VxWorks、macOS 等平台移植参考|
|`scripts/eniconv.py`|将 EtherCAT ENI XML 配置转换成 C 代码|
|`CMakeLists.txt`|编译入口，要求 CMake 3.28 以上|
|`README.md`|项目简介；详细说明在 [README.md](/home/jasonbrown/RM/27/OpenEtherCATsociety/README.md)|

示例程序

|程序|用途|
|---|---|
|`slaveinfo`|扫描总线，显示从站型号、厂商 ID、PDO 映射、状态等，最适合先用来检测连接|
|`ec_sample`|完整示例：初始化主站、进入运行状态、循环收发 PDO、读取 SDO、处理异常|
|`simple_ng`|更简洁的主站初始化和通信示例|
|`eni_test`|演示如何使用 ENI 网络配置 XML|
|`eoe_test`|测试 EoE，即 Ethernet over EtherCAT|
|`eepromtool`|读写从站 EEPROM|
|`firm_update`|通过 FoE 给从站升级固件|

## slaveinfo
用slaveinfo扫描网口，找到我们需要的`网口`
eg.
```
输入
sudo build/samples/slaveinfo/slaveinfo
输出：
SOEM (Simple Open EtherCAT Master)
Slaveinfo

Usage: slaveinfo ifname [options]

ifname = eth0 for example
Options :
 -sdo : print SDO info
 -map : print mapping

Available adapters://下面这些就是ifname
    - lo  (lo)
    - wlp3s0  (wlp3s0)
    - enp2s0  (enp2s0)
    - enx6c1ff7eaace9  (enx6c1ff7eaace9)
End program

```
或者用`ip -br linek show`
OUTPUT:
```
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
wlp3s0           UP             84:9e:56:e1:03:bd <BROADCAST,MULTICAST,UP,LOWER_UP> 
enp2s0           DOWN           38:05:25:31:c4:90 <NO-CARRIER,BROADCAST,MULTICAST,UP> 
enx6c1ff7eaace9  UP             6c:1f:f7:ea:ac:e9 <BROADCAST,MULTICAST,UP,LOWER_UP> 
```
找到后使用`sudo build/samples/slaveinfo/slaveinfo ifname（前面查到的网口）[options]`
- 没有options时：输出
```
SOEM (Simple Open EtherCAT Master)  
Slaveinfo  
Starting slaveinfo  //开始命令
ecx_init on enx6c1ff7eaace9 succeeded.  
1 slaves found and configured.  //发现了一个从站，通讯正常，“configured”表示 SOEM 已完成从站编号、配置地址、SII/EEPROM 信息读取、SM、FMMU 和 PDO 映射等基本配置。
Calculated workcounter 3//SOEM 预计周期过程数据报文应返回 WKC=3 outputsWKC=1，inputsWKC=1，expectedWKC = 1×2 + 1 = 3。 不是在线实测值


Slave:1  //第一个从站的信息
Name:CAN  //从站身份
Output size: 296bits  //输出数据长度
Input size: 1384bits  //输入数据长度
State: 4                          //4对应safe_OP，邮箱
Delay: 0[ns]                      //state
Has DC: 1                         //支持dc，具有分布式时钟的功能
DCParentport:0  
Activeports:0.1.0.0  
Configured address: 1001  
Man: 00000000 ID: 000ab123 Rev: 00000002  //
//SM同步管理器，SN = 主站和从站约定的数据收
SM0 A:1000 L: 512 F:00010026 Type:1  
SM1 A:1200 L: 512 F:00010022 Type:2  
SM2 A:1600 L: 37 F:00010024 Type:3  
SM3 A:1a00 L: 173 F:00010020 Type:4  
FMMU0 Ls:00000000 Ll: 37 Lsb:0 Leb:7 Ps:1600 Psb:0 Ty:02 Act:01  
FMMU1 Ls:00000025 Ll: 173 Lsb:0 Leb:7 Ps:1a00 Psb:0 Ty:01 Act:01  
FMMU2 Ls:000000d2 Ll: 1 Lsb:0 Leb:7 Ps:080d Psb:0 Ty:01 Act:01  
FMMUfunc 0:1 1:2 2:3 3:0  
MBX length wr: 512 rd: 512 
MBX protocols : 04  //
CoE details: 33 //固定PDO映射
FoE details: 00 
EoE details: 00 
SoE details: 00  
Ebus current: 0[mA]  
only LRD/LWR:0  
End slaveinfo, close socket
```

## ec_sample
``` shell
sudo build/samples/ec_sample/ec_sample enx6c1ff7eaace9

SOEM (Simple Open EtherCAT Master)
ec_sample
EtherCAT Startup
1 slaves found and configured.
segments : 1 : 7 0 0 0
 Slave 1 added to cyclic mailbox handler
EtherCAT OP
Processdata cycle 85747 , Wck   3, DCtime 849194411062197162, dt   302838, O: 00 I: 00 de ed 9b 50
EtherCAT to SAFE_OP
EtherCAT to INIT
End program
```

## eepromtool
``` shell
输入：
sudo build/samples/eepromtool/eepromtool 
输出：      
SOEM (Simple Open EtherCAT Master)
EEPROM tool//程序名称
Usage: eepromtool ifname slave OPTION fname|alias   //指导怎么使用这个工具
ifname = eth0 for example //写下网口
slave = slave number in EtherCAT order 1..n //写下第几个从站
    -i      display EEPROM information  //展示eeprom信息
    -walias write slave alias      //写入从站别名
    -r      read EEPROM, output binary format  //读取eeprom 输出二进制格式文件？
    -ri     read EEPROM, output Intel Hex format   //同理，输出十六进制文件？
    -w      write EEPROM, input binary format//写入二进制文件到eeprom
    -wi     write EEPROM, input Intel Hex format//写入十六进制文件到eeprom

Available adapters: //表示可以看到的网口端号
    - lo  (lo)
    - wlp3s0  (wlp3s0)
    - enp2s0  (enp2s0)
```

eg.
``` shell
sudo build/samples/eepromtool/eepromtool enx6c1ff7eaace9 1 -i

SOEM (Simple Open EtherCAT Master)
EEPROM tool
ecx_init on enx6c1ff7eaace9 succeeded.
1 slaves found.
Slave 1 data
 PDI Control      : 0E05
 PDI Config       : 0603
 Config Alias     : 0000
 Checksum         : 00D7
   calculated     : 00D7
 Vendor ID        : 000004B0
 Product Code     : 12783456
 Revision Number  : 00000001
 Serial Number    : 00000000
 Mailbox Protocol : 0004
 Size             : 001E = 3968 bytes
 Version          : 0001

```
