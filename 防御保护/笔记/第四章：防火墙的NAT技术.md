```mermaid
mindmap
  root((第四章：防火墙的NAT技术))
    分类
      源NAT、目的NAT、NAT Server、NAT ALG
    源NAT技术
      NAT NO-PAT
        私网与公网IP动态一对一映射
      Easy IP
        使用出接口公网IP，适用于无固定公网IP场景
      NAPT
        端口多路复用、地址池配置
        UNR黑洞路由 (防环与防无用数据包)
    目的NAT技术
      特点
        公网用户访问内部Server、地址与端口转换
      分类
        静态目的NAT、动态目的NAT、地址组转换
    NAT Server
      特点与区别
        双向主动访问、基于Server-map表、与目的NAT差异
    NAT ALG
      定义与原理
        应用级网关、配合ASPF完成应用层地址及端口转换
```

## **一、防火墙NAT技术的分类**

1、源NAT技术

2、目的NAT技术

3、NAT server

4、NAT ALG

# **二、源NAT**技术(Source NAT)

## **特点**

源NAT技术只对报文的源地址进行转换。通过源NAT策略对IPv4报文头中的源地址进行转换，可以实现私网用户通过公网IP地址访问Internet的目的。

![image](assets/44721)



源NAT技术可以分为：NAT NO-PAT、NAPT、EaSyIP和三元组NAT等。

## **1、NAT NO-PAT**

特点：将私有IP和公有IP做一个动态的映射，本质是一对一映射，没很好解决公网IP不够用问题

![image](assets/44722)

## **2、Esay ip**

### **（1）特点：**

1. Easy IP：一种简易的NAPT实现原理和NAPT相同，同时转换IP地址和传输层端口，区别在于EasyIP没有地址池的概念，使用出接口的公网IP地址作为NAT转后的地址。
1. Easy IP适用于不具备固定公网IP地址的场景。例如:拨号上网(PPPoE)。

![image](assets/44724)



```ada
[FW1]nat-policy //进入nat策略 
[FW1-policy-nat]rule name pc1-internet      //设置策略名字 
[FW1-policy-nat-rule-pc1-internet]source-zone trust    //放行的源区域是信任区域的流量 
[FW1-policy-nat-rule-pc1-internet]destination-zone untrust     //去往目标区域是非信任区域
[FW1-policy-nat-rule-pc1-internet]source-address 192.168.1.1 32      //源地址是192.168.1.1/32，精确放行PC地址 
[FW1-policy-nat-rule-pc1-internet]action source-nat easy-ip       //配置源NAT中的easy ip
```

![image](assets/56744)

### **（2）问题：**

在现实组网中，如果不想让内网的某个PC访问公网，是做NAT策略拦截流量，还是在安全策略中拦截流量？

答案：在安全策略中拦截流量。因为如果安全策略放行流量，NAT策略拦截，不访问公网但PC流量会从通过安全策略出去，照样占用公网资源。所以做安全策略拦截是从根源上拦截，不会占用公网资源。

### **（3）总结：**

1. 只要安全策略和NAT策略都放行的流量才会既从防火墙发送出去，又能帮忙完成NAT转换。
1. 内网流量到达防火墙，先匹配安全策略，再匹配NAT策略。

## **3、NAPT**

### **（1）特点：**

基于端口的动态NAT技术，将私有IP地址和端口号与公网IP地址和端口号做一个映射，解决公网IP不够用问题。

![image](assets/44723)



```ada
（1）防火墙上创建地址池
[FW1]nat address-group aa  //创建地址池名字为aa
[FW1-address-group-aa]mode pat    //设置NAT模式是NAPT，做端口转换
[FW1-address-group-aa]section 100.1.1.10 100.1.1.20   //设置地址池的地址范围，可以是一个或者多个（网段）地址
（2）做NAT策略，调用地址池
[FW1]nat-policy 
[FW1-policy-nat]rule name napt
[FW1-policy-nat-rule-napt]source-zone trust  
[FW1-policy-nat-rule-napt]destination-zone untrust 
[FW1-policy-nat-rule-napt]source-address 192.168.1.0 24
[FW1-policy-nat-rule-napt]action source-nat address-group aa    //调用地址池aa
```

![image](assets/44911)

### **（2）在NAT地址池中开启NUR功能**

作用：防止无用数据包的发送和防环

[FW1]nat address-group aa  //创建地址池名字为aa

[FW1-address-group-aa]route enable    //为 NAT 地址组生成一条指向该地址组的黑洞路由，关闭此功能则不会生成UNR路由

![image](assets/44934)

注：UnR路由：用户自定义路由，由于掩码的原因，表面看表中有4条，其他存在10条NUR路由

#### **作用1：**

发送无用数据包的场景：FW1的公网接口地址与地址池中地址在一个网段。

如果没有UNR路由，当R1大量 ping防火墙的公网地址池中没有被使用的地址时，会导致在防火墙和R1之间发送大量无用数据包

![image](assets/44939)

![image](assets/44948)

开启unr功能后，R1访问不使用的公网地址池中的地址时，FW1就不会发送无用的ARP报文了。

![image](assets/44969)

#### **作用2：**

形成环路的场景：

场景：FW1公网接口的地址改为100.1.1.1/30，R1接口地址为100.1.1.2/30，此时FW1的公网接口地址与地址池中地址不在一个网段，R1 ping FW1地址池中的任何一个地址，就会导致环路问题。

![image](assets/44993)

![image](assets/57376)



![image](assets/45000)

R1中只有5个PING包，但抓包可以抓很多，这就是环路

![image](assets/44998)



成环原因：当公网用户主动访问NAT地址池中的没有被使用的地址时，设备收到此报文后，无法匹配到会话表，根据缺省路由转发给路由器时，路由器收到报文后，查找路由表再转发给设备。此报文就会在设备和路由器之间循环转发，造成路由环路。



开启unr功能后，R1访问的公网地址池中的任何地址时，FW1回包，抓包就不会出现很多PING包，这说明FW1上的防环路由起作用了，环路解除了。

![image](assets/45009)



![image](assets/45007)



![image](assets/45011)



### **（3）配置NAPT总结**

1. 当我们在做地址池的 NAPT 方式时，当地址池跟出口IP地址在同一网段时，虽然无环路但是会由防火墙(出口设备)自己产生大量的 ARP 的报文去询问地址池的地址的 MAC 地址是多少。造成资源的浪费。
1. 当地址池跟出口IP地址在不在一网段时，只要出口设备配置了缺省路由，就会产生环路。因为对方主动访问地址池里的地址时，出口设备自身先查IP 址是否是自己本机接口地址(display ip inter breif)，发现地址不是自己的真实的IP 地址，于是乎设备查询路由表(因为跨网段了)，此时出口设备大概率有一个缺省路由，那么从 Untrust 进来的流量再从 untrust 出去时是不需要匹配安全策略的，所以这个环路无论如何，在这种场景下默认就是会产生的。
1. 如果设备不支持自动生成NAT地址池黑洞路由，就手动在设备上ip route-static 100.1.1.10  32(地址池中的地址及掩码--主机路由)null 0



### 

# **四、目的NAT技术**

## **特点**

使公网用户可以利用公网地址访问内部Server。对报文中的目的地址和端口进行转换。通过目的NAT技术将公网IP地址和公网端口号转换成私网IP地址和私网端口号。

![image](assets/45034)

当外网用户访问内部Server时，防火墙的处理过程如下:

1. 当外网用户访问内网Server的报文到达防火墙时，防火墙将报文的目的IP地址由公网地址转换为私网地址，同时生成会话表。
1. 当回程报文返回至防火墙时，防火墙匹配会话表，再将报文的源地址由私网地址转换为公网地址。

根据转换后的目的地址是否固定，目的NAT分为静态目的NAT和动态目的NAT。

## **1、目的NAT**

以静态NAT为例

在内网有安全策略能访问公网的前提下



![image](assets/56762)

### **（1）配置思路**

```ada
（1）配置安全策略，允许公网用户访问内网中服务器（WEB1）
[FW1]security-policy
[FW1-policy-security]rule name gongwang-WEB1
[FW1-policy-security-rule-gongwang-WEB1]source-zone untrust 
[FW1-policy-security-rule-gongwang-WEB1]destination-zone trust 
[FW1-policy-security-rule-gongwang-WEB1]destination-address 192.168.1.3 32   //精确放行公网流量，只访问内网WEB1，不访问内网其他设备
[FW1-policy-security-rule-gongwang-WEB1]action permit 
（2）内网出口设备做NAT policy，帮助公网设备找到内网服务器（WEB1）
[FW1]nat-policy 
[FW1-policy-nat]rule name gongwang-WEB1 
[FW1-policy-nat-rule-gongwang-WEB1]source-zone untrust 
[FW1-policy-nat-rule-gongwang-WEB1]destination-address 100.1.1.1 32   //目标IP是内网出口设备中的公网接口IP
（3）创建目的NAT地址池，以便目的NAT进行公网和私网地址的转换
[FW1]destination-nat address-group WEB1
[FW1-dnat-address-group-WEB1]section 192.168.1.3 192.168.1.3  //地址池中地址为私网服务器的地址
（4）NAT-POLICY中调用地址池WEB1
[FW1]nat-policy 
[FW1-policy-nat]rule name gongwang-WEB1
[FW1-policy-nat-rule-gongwang-WEB1]action destination-nat static address-to-address address-group WEB1    //只做公网地址和私网WEB1地址的转换，做静态地址一对一映射。
(5))测试，公网访问PC1
```



### **（2）会话表**

![image](assets/45589)

### **（3）NAT匹配顺序**

先匹配NAT-POLICY，再匹配安全策略

![image](assets/45473)



### **（4）补充**

[FW1-policy-nat-rule-gongwang-pc1]action destination-nat ?

address ： 指定**单个目的 NAT 转换后的地址**（即把原始目的地址转换为该参数指定的单个 IP 地址）。

address-group  ：指定**地址组形式的 NAT 转换方式**（即把原始目的地址转换为该地址组内的 IP 地址，通常用于多地址负载或批量转换场景）

static ：表示**静态目的 NAT 映射**（将原始目的地址与指定地址做固定的一对一 / 多对多映射，转换关系长期有效）。

static：多对多的映射，实现多个公网地址和多个内网服务器地址映射

![image](assets/45606)

[R1]ping 100.1.1.10

[R1]ping 100.1.1.11

[R1]ping 100.1.1.12

![image](assets/45603)

address-group ：实现一个公网地址和多个内网服务器地址的映射，实现服务器的负载分担

动态目的NAT

![image](assets/45614)

<R1>ping 100.1.1.1

![image](assets/45612)

address ：把原始目的地址转换为该参数指定的单个 IP 地址，实现一对一的映射

动态目的NAT

![image](assets/45621)



![image](assets/57379)

[FW1-policy-nat-rule-gongwang-WEB]action destination-nat static address-to-port  address-group WEB 80   //公网地址池中只有一个地址时，做公网地址、公网端口和私网地址的转换



问题：

不适合内网服务的发布，做目标NAT时，私网端口号无法写

# **五、NAT SERVER**

## **1、特点**

它提供了公网地址和私网地址的映射关系（端口也可做映射关系，不做也无所谓），实现外网用户通过公网地址访问私网内部服务器的需求。

在内网有安全策略访问公网的前提下，配置NAT SERVER。

[FW1]nat server gongwang-WEB1 global 100.1.1.10 inside 192.168.1.4

![image](assets/56766)



## **2、NAT SERVER 与目的NAT的区别**

（1）NAT SERVER 本质上属于目的NAT，前者做的是公私网地址的双向转换（公网设备能和内网服务器能相互主动访问），后者做的是公私网地址的单向转换（公网设备能访问内网服务器，但内网设备不能主动访问公网设备）

防火墙nat server的映射表，实现双向主动访问：

![image](assets/56769)

注释： Nat Server Reverse：做反向映射，当然也可以不做反向映射（配置NAT SERVER 后也可以禁止内网服务器主动访问公网），这个效果就和目的NAT一致了

```ada
[FW1] nat server gongwang-WEB1 global 100.1.1.10 inside 192.168.1.3 no-reverse
```

（2）两者匹配的东西不一致。

nat server 匹配server-map表，做双向转换

目的NAT匹配nat-policy策略，做单向转换



## **3、NAT server发送报文的处理流程---踩坑点**

（1）当你做完 NAT-SERVER之后，会生成一张双向映射的SERVER-MAP表，SERVER-MAP中的信息是会被装入会话表(session的)，故只要会话表中有会话了，有了会话表之后，哪怕你的安全策略中没有放行，我也可以匹配会话表发送出去。

（2）但是实际在 NAT-SERVER的处理流程中，数据包经过 NAT的SERVER-MAP表之后还是需要匹配内网访问公网的安全策略才能发送，可能是考虑到安全性的问题，在这个场景下没有体现出NAT SERVER的双向转换的优势。



## **4、ASPF和NAT SERVER 都可以产生server-map表，两者区别？**

ASPF生成的server-map表，当做临时的安全策略用

NAT SERVER生成的server-map表，当做nat映射表用



# **六、NAT ALG（Application Level Gateway，应用级网关）**

## **1、定义**

特定的应用协议的转换代理，可以完成应用层数据中携带的IP地址及端口号的转换

## **2、区别**

（1）ASPF功能的主要目的是通过对应用层协议的报文分析，根据应用层信息中的IP地址和端口创建Server-map表，为其开放相应的包过滤规则；（不用担心由于安全策略写少了或者无法写安全策略，导致某个协议的包不能通过防火墙）

（2）NAT ALG（Application Level Gateway，应用级网关）的主要目的是为其开放相应的NAT规则；(NAT策略)

（3）由于两者通常都是结合使用的，所以使用同一条命令就可以将两者同时开启。[FW1]firewall detect ftp

![image](assets/45704)

## **3、NAT ALG实现原理**

举例：FTP协议主动模式：普通NAT建立控制连接和数据连接

![image](assets/45705)

## 



若没有ALG对报文载荷的处理，私网主机发送的PORT报文到达服务器端后，服务器无法根据私网地址进行寻址，也就无法建立正确的数据连接。

PORT报文在经过支持ALG特性的NAT设备时，报文载荷中的私网地址和端口会被转换成对应的公网地址和端口。并将这一转换结果做记录，这样当FTP server收到PORT包后，



![image](assets/45706)

注意：此实验没有必要做，只要激活了防火墙的ASPF功能，则防火墙主动开启NAT ALG功能