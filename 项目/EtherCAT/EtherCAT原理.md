# EtherCAT原理

## 全称
EtherCAT = Ethernet Control Automation Technology (以太网控制自动化技术)
## 技术定位与底层特点
- 定位：超高速以太网现场总线，是一种修改以太网底层的实时以太网方案
- 物理层：沿用标准以太网物理层->硬件驱动性架构，对软件协议栈的性能依赖性最小(可定制化程度高)
- 链路层：抛弃标准的以太网的[[CSMA/CD机制]]，修改链路层以保障实时性
ethercat的物理层与以太网类似(EtherType)
帧类型：
IPV4 0x8000
IPV6 0x86DD
ErherCAT 0x88A4

## 硬件与传输参数
- 传输速率：100Mbit/s (100base-TX)
- 传输介质：超 5 类屏蔽网线、光纤
- 设备硬件要求：
    - 主站：普通网卡即可实现
    - 从站：必须使用专用从站控制芯片
    
## 起源与标准化

- 开发方：德国 Beckhoff（倍福）公司
- 推广组织：ETG（EtherCAT Technology Group）协会
- 时间线：2003 年推向市场，2007 年成为国际标准
## 以太网为什么不适合
### 带宽利用率 
![[Pasted image 20261120102203.png]]
以太网帧的长度最小要求：82bit
### 
## EtherCAT slave station
ESC通识
ECAT Procesing Unit内部包括：
- Moniting 
- PHY_Management
- FMMU
- SyncManager
- Distributed_Clocks(DC分布式时钟)
- EEPROM(

## PDI
Process Data Interface过程数据接口
就是连接mcu和esc控制器的，让两者可以相互访问
![[Pasted image 20261205122741.png]]
PDI存在实时性的影响，PDI的速度和数据量会影响PDI发送周期的时间，PDI的周期一定需要小于ethercat的周期。
$占用通讯周期 = PDI的周期/Ethercat的周期$
就算ethercat足够快，但是PDI太慢的话就会称为系统瓶颈
### 接口类型
| 接口 | 特点 |
| :-- | :--|
| SPI | 引脚少，硬件简单，串行传输 |
| 8-bit 并行接口 |  并行访问，所需引脚较多 |
|16-bit 并行接口 |较高的数据访问带宽 |
| Digital I/O | 适合简单数字量输入输出从站 | 
| 芯片内部总线 | 适用于集成 ESC 的 MCU 或 SoC |
### 作用
1. mcu读取esc状态寄存器
2. 读取主站发送的RxPDO
3. 写入需要上发的TxPDO
4.  处理Mailbox数据
5. 响应esc产生的中断
6. 配合协议栈完成从站的切换
### 驱动封装接口范式
读写esc
``` C
void ESC_Read(uint16_t address,
              uint8_t *buffer,
              uint16_t length);

void ESC_Write(uint16_t address,
               const uint8_t *buffer,
               uint16_t length);
```


## PDO 
全称: Process Data Object 过程数据对象
用于实时过程数据交换(好像就是后面面提到的周期性过程数据通讯)
其中的RxPDO和TxPDO都都是站在从站的视角命名，RxPDO即从站receive数据，主站transmit数据
![[Pasted image 20261205155249.png]]

### PDO Mapping
PDO映射定义了参与通讯的对象和他们的排列顺序和长度
一般就是用一个32位数值去表示一个数据对象的信息
比如.
在[[#^11111|CoE]]中我们定义了一群字典对象即==obj==
一个index为==0x7000== subindex为==0x01==的can通道，其长度为==8==位
我们就可以用==0x70000108== 表示
![[Pasted image 20261207233557.png]]

#### pdo mapping内部
常见对象字典地址：

|地址|用途|
|:---:|:---:|
|0x1600–0x17FF|RxPDO Mapping|
|0x1A00–0x1BFF|TxPDO Mapping|
|0x1C12|RxPDO Assignment|
|0x1C13|TxPDO Assignment|
|0x6000 系列|常见输入数据对象|
|0x7000 系列|常见输出数据对象|
assignment决定用那几个mapping 调用的那个mapping决定了他的数据对象的映射关系
好比 assignment就是一个快递公司，mapping就是每一个包裹，mapping里的包裹内容就是一个映射关系
一般来说，一个从站就只有一个RxPDO assignment和一个TxPDO assignment
```
0x1C12  RxPDO Assignment
    │
    └── 0x1600  RxPDO Mapping
            ├── 0x70000108
            ├── 0x70000210
            ├── 0x70000308
            └── 0x70000440
```


## SDO
==其功能和pdo类似==，在通讯方面都是master和slave之间的通讯方式。
但是pdo负责的是主从之间通讯的数据读写，高频率，广播式，无确认，快递发出去就不管了，效率高
而==sdo负责的是字典对象或者其他的设备信息等的读取和修改==，一般用在初始化阶段。速度慢了点，但是可靠性高，就像，买了个快递，到了之后你会点一个确认收货，保证货到手上并且产品质量ok

sdo依赖==mailbox==，按请求和响应通讯
pdo不依赖mailbox，周期性通讯

pdo管通讯数据的发送
sdo管发送的配置

eg.情境
想在我需要修改一个pdo包含的数据，就必须用sdo去修改0x1600 RxMapping的这个字典对象
所以pdo就只管看着这个配置单子往里面放东西然后发出去，sdo就会过来修改配置单子
而我们需要提前写好从站提供了哪些对象和访问权限

### 字典对象
字典对象就是我们需要从站对外提供的一个对象字典
每个对象有一个index(16位)和一个subindex(8位)定位
比如
我们可以设计一个这样子的对象字典，最后一列就是sdo的权限

|Index|SubIndex|数据内容|权限|
|---|---|---|---|
|0x1000|0x00|Device Type|RO|
|0x1018|0x01|Vendor ID|RO|
|0x1018|0x02|Product Code|RO|
|0x2000|0x01|CAN1 波特率|RW|
|0x2000|0x02|CAN2 波特率|RW|
|0x2001|0x01|CAN1 错误计数|RO|
|0x2002|0x01|通信超时时间|RW|
|0x6000|0x01|CAN 反馈数据|RO|
|0x7000|0x01|CAN 控制数据|RW|

然后在.json文件里面可以把这些数据写入
### sdo通讯过程
sdo upload:主站读取从站对象
sdo download：主站写入从站对象

## FMMU
全称:Fieldbus Memory Magament Uint 即 现场总线内存管理单元
功能:地址映射，把逻辑地址映射到esc内部的物理地址

### 处理数据的方法
如果有三个从站的话，他们自己的物理地址可能都是0x1100,假设主站直接访问0x1100,那就无法区分这数据来自哪一个从站。所以，用ethercat可以使用一个叫作全局逻辑空间的东西去管理，感觉有点想网络中，分内网外网的感觉，内部一个ip自己用，外部一个ip跑在公网上。
![[Pasted image 20261208202737.png]]

### fmmu处理数据的过程
当master发送一个起始逻辑地址为0x00010000,length 12字节(0x00010000是ethercat帧中的子报文的地址)，几个ethercat的地址相同(ethercat帧的目标地址相同)，此时当这个子报文到达三个ethercat的时候，fmmu会通过地址偏移去读取0x00010000 地址的子报文数据段对应的部分。然后存到dpram的物理地址内
![[Pasted image 20261208220831.png]]

#### 主要配置参数

|参数|含义|
|---|---|
|Logical Start Address|全局逻辑起始地址|
|Length|映射长度|
|Logical Start Bit|逻辑起始位|
|Logical End Bit|逻辑结束位|
|Physical Start Address|本地物理起始地址|
|Physical Start Bit|本地起始位|
|Read Enable|是否允许逻辑读取|
|Write Enable|是否允许逻辑写入|
|Activate|是否激活|

FMMU 甚至可以进行位级映射(~~好高级的感觉~~)
#### 和sm区别
fmmu管数据放在哪里 常见寄存器地址0x0600
sm管怎么读写 常见寄存器地址0x0800

## MailBox

## DPRAM（Dual-Port RAM双端口ram）
和主站之间的一块共享的内存(不过是有SM控制读写的)
## EEPROM

## Distributed_Clocks
分布式时钟

## SyncManager(同步管理器)
esc内有一个可以让ethercat和mcu访问的dpram
如果此时直接就是允许他们读写同一个ram的地址。这个时候就有问题了，如果master在写入而slave正好在读取，那么就会出现slave读取到一个半新半旧的数据，导致几个电机命令不一致，可能前一般是加速，后一半还是减速之类的猎奇情况
如图![[Pasted image 20261208161547.png]]
所以sm出现了
用于协调这种数据一致性的问题，sm协调pdi侧和ethercat侧的硬件问题
### sm常见分配方法
一个支持 Mailbox 和过程数据通信的典型从站，通常这样分配：

|通道|功能|方向|常见模式|
|---|---|---|---|
|SM0|Mailbox Output|Master → Slave|Mailbox|
|SM1|Mailbox Input|Slave → Master|Mailbox|
|SM2|Process Data Output|Master → Slave|Buffered|
|SM3|Process Data Input|Slave → Master|Buffered|
不过这是一种常见配置，并非所有 ESC 或所有从站都必须采用完全相同的分配。
### sm工作模式
#### mailbox mode单缓冲区模式
sdo这类用的比较多
![[Pasted image 20261208195244.png]]
只有读取方说了ok，master才可以再次写入
#### buffered mode 三缓冲模式
适合pdo这类需要就进行需要周期数据交换的
![[Pasted image 20261208200921.png]]
保证不同时使用同一块缓冲区


#### syncmanager寄存器
每一个syncmanager寄存器包含8个字节
其地址偏移关系

|地址偏移|功能|
|---|---|
|+0x00|Physical Start Address|
|+0x02|Length|
|+0x04|Control|
|+0x05|Status|
|+0x06|Activate|
|+0x07|PDI Control|
配置dpram地址，长度，访问方向等

## PHY_Management

## ESM (ethercat slave machine)
从站状态机

## 通讯

### 核心运行机制：Ethernet on the fly（实时帧处理）
on the fly处理机制是在系统运行中及时处理完成处理和调整，不需要各种等待
目的就是为了提升实时性和吞吐效率
#### 工作过程
- 主站发送含有各从站的帧(有寻址的部分，命令和过程数据等)，这些帧会依次流经所有从站
- 接着到从站后，esc会在报文进过时读取自己的控制指令，在对应位置写入输入/状态数据，更新wkc，一边过数据一边处理好高级
- esc具有硬件crc32校验(FCS)，会重新计算数值
```
从站硬件在报文不停的情况下实时读取输出输出并且写入输入数据，由最后一个从站发回给主站。
类似：一辆火车(报文)从主站(首发站)出发，一路飞驰，在中间进入从站时，从站会在火车不停下的情况下往里面塞新车厢~~(有点像飞机在空中加油的感觉哈哈哈)~~
```

通讯过程：
master -> slave
![[Pasted image 20261208222422.png]]
slave -> master
![[Pasted image 20261208222517.png]]

### ethercat帧结构 Datagram
![[Pasted image 20261203210511.png]]
以太网帧头：
- 目标地址(6字节)和源地址(6字节)分别是从机和主机的mac地址
- 以太网帧类型：0x88A4(2字节)
Ethercat头：
- 数据长度11位(子报文长度之和)
- 保留位1位
- 类型：固定为1(4位)
Ethercat数据段:(44-1498字节!)
- 子报文
    - 子报文头(10字节组成)
        - 命令 8位/1字节(寻址方式及读写方式)
        - 索引(~~?~~) 8位:帧编码
        - 地址区 32位:从站地址
        - 长度 11位：报文数据长度
        - R 4位：保留位
        - M 1位：后续报文标志位
        - 状态位(~~?~~)：中断到来标志
    - 数据(max:1486字节)
    - wkc 2字节：记录子报文被从站操作的次数，初始由主站设置为0,当帧回到主站时比对实际和预期的wkc，判断报文是否被正确处理
    
- 子报文
········
- 子报文
类型
![[Pasted image 20261203210620.png]]

### ethercat寻址方式
一种通过ethercat帧内的目标地址寻找网段
一种通过子报文内的32位地址
1. **网段寻址**
    主从站连接方式有两种
    1.1. **直接连接**
    这个时候，etherecat所在的网段通过网线直接连接到主站==以太网控制器==，主站广播mac地址，以太网帧的目的地址写0xFFFFFFFFFFFF以此找到ethercat的从站网段(~~为啥呀，我不懂这样子写这么就可以找到自己的网段了~~)
    1.2. **开放模式**
    ethercat主站和从站网段都连接到了一个保准以太网交换机。每个ethercat从站网段的第一个从设备的mac地址代表这整个从设备网段的mac地址
    这个从站也被称为==段地址从站==
2. **设备寻址**
    子报文内的32位中，前16位是从站设备地址，后16位是设备内存偏移地址(~~?这是啥~~)
    先子报文先根据前16位找到从站，根据后16位进行数据的写入/读取从设备相应的内存地址。
        2.1. **顺序寻址**
        从站地址由从设备的物理连接顺序决定
        2.2. **设置寻址**
        根据从站eeprom的配置文件中读取。在一个ethercat网段下从站都有唯一的一个设备地址，用于获取子报文
3. 逻辑寻址
    

### Ethercat分布式时钟DC
通过dc分布时钟来同步从站
相比于完全同步，分布式类似有一个调度员，可以自己控制发车，会自己去控制各车站的同步控制，保证了容错性，各从设备稳定运行
ethercat在上电时后会初始化分布时钟，通过测量和计算出各个设备的时钟和参考时钟的偏移对从设备时钟做校正。
实现方式:硬件校准，同步信号抖动小于1us(~~咋校准&&怎么测出来的呀~~)
### 通讯模式
主从通讯模式进行
根据通讯数据的关键性分为时间关键和非时间关键
以此分为周期性过程数据通讯和非周期性邮箱通讯
- 周期性过程数据通信
通常使用[[FMMU]]进行[[逻辑寻址]]，主站通过读写命令操作从站。用两个sm来进行数据交换的一致性和安全。通讯采用缓存模式，用三个大小相同的缓冲区实现
![[Pasted image 20261204103238.png]]
- 非周期性邮箱通信
采用单个缓冲区。数据交换采用握手机制。一端用完另一端才可以用

### 应用层
直接面向应用任务
把常用协议进行简单修改使其余ethercat协议兼容。
拥有许多上层应用层协议

|协议|全称|作用|
|---|---|---|
|CoE|CANopen over EtherCAT|对象字典、SDO、PDO 模型|
|FoE|File over EtherCAT|文件传输、固件升级|
|EoE|Ethernet over EtherCAT|以太网帧隧道传输|
|SoE|Servo drive profile over EtherCAT|伺服驱动通信|
|AoE|ADS over EtherCAT|ADS 通信|

CoE是基于CANopen协议进行补充；（tip：sia402行规用于伺服和运动控制
SERCOS 高性能数字 伺服 实时 通讯接口协议
SoE就是在ethercat下运行sercos协议规定下的伺服控制行规
#### CoE ^11111
CANopen over EtherCAT，基于ethercat的canopen通讯模型，借用canopen的东西
canopen模型内的东西，如字典对象 pdo sdo emergency 和sdo information
一种应用层通讯模型和协议
把canopen协议机制(对象字典、pdo和sdo)封装进入ethercat数据帧内
##### canopen和coe链路结构区别

| canopen |CoE |
|:---:| :---:|
|app|app|
|字典对象等|字典对象等|
|canopen通讯|ethercat通讯|
|can总线|ethercat物理层|

##### coe 和mailbox的区别
coe中pdo走快通道而sdo用mailbox走另外一条通道
用的sm也不同
![[Pasted image 20261208155522.png]]

由于can电机协议不一定相同，不一定是canopen，不过不影响
可以使用上下链路分离
上层用ethercat+coe
在ethercat用自定义的can转换方式
再下发到can控制器