# **一、技术背景**

在企业网多出口的组网环境中，企业内网用户的客户端通常只配置一个DNS服务器地址，导致上网流量集中在一个ISP链路进行转发，导致该链路出现拥塞现象，严重影响用户体验，同时该出口的其他运营商链路的带宽资源将被闲置利用，造成网络资源的浪费

![image](assets/58488)

![image](assets/58478)



# **二、定义**

在防火墙上启用透明DNS功能，对于命中DNS透明代理策略的DNS请求报文，防火墙会根据DNS请求报文选择的出接口，修改请求报文的目的地址（DNS服务器地址），即将其修改为其他ISP内的DNS服务器地址，DNS请求被转发到不同的ISP，解析后的Web服务器地址也就属于不同的ISP，从而引导业务流量在多条链路间实现均衡分配。整个过程中，内网用户完全感知不到防火墙设备对DNS请求报文所做的技术处理。

![image](assets/58490)

实际场景中，DNS透明代理、ISP选路和全局选路通常一起使用，通过配置DNS透明代理，可以根据DNS请求报文选择的出接口，从而修改DNS请求报文的目的地址（DNS服务器地址）。通过配置ISP选路和全局选路策略，设备根据报文目的地址所属ISP网络选择相应的出接口，并根据全局选路策略，实现链路资源的合理利用。

# **三、工作过程**

![image](assets/58502)

1. 当DNS请求报文到达DeviceA时，DeviceA首先进行DNS透明代理策略的匹配。
1. 报文命中DNS透明代理策略后，DeviceA根据路由查询结果选择一个出接口。
1. DeviceA使用出接口上绑定的DNS服务器地址替换DNS请求报文的目的地址。
1. DNS服务器将解析后的Web服务器地址返给用户，此Web服务器和DNS服务器属于同一个ISP网络。
1. 用户根据返回的地址访问Web服务器。此时需要结合[配置ISP选路](https://support.huawei.com/hedex/api/pages/EDOC1100435565/AZP01097/06/resources/security_multi_interface_cfg_0018.html)功能，使用户能够通过Web服务器所属的ISP网络进行访问，防止发生跨ISP网络访问的情况。

# **四、华为防火墙DNS透明代理策略**

DNS透明代理策略的配置是实现[智能DNS](https://info.support.huawei.com/info-finder/encyclopedia/zh/%E6%99%BA%E8%83%BDDNS.html)请求分配的核心机制。管理员可通过在华为[防火墙](https://info.support.huawei.com/info-finder/encyclopedia/zh/%E9%98%B2%E7%81%AB%E5%A2%99.html)上配置策略匹配条件来定义需要进行透明代理处理的[DNS](https://info.support.huawei.com/info-finder/encyclopedia/zh/DNS.html)请求。

（1）策略匹配条件

DNS透明代理策略的匹配条件包括DNS请求报文的源[IP地址](https://info.support.huawei.com/info-finder/encyclopedia/zh/IPv4.html)和请求报文的目的IP地址。

（2）匹配逻辑

1. “与”关系：策略中配置的多个匹配条件需全部满足（逻辑“与”），报文才视为匹配该策略。
1. “或”关系：若某一匹配条件中包含多个值（如多个IP地址），报文属性只需匹配任意一个值（逻辑“或”），即可满足该条件。

（3）策略执行动作

1. 代理：将DNS请求转发至指定出口链路。
1. 不代理：保留原始DNS请求处理方式。

（4）策略优先级

1. DNS请求将按策略配置顺序依次匹配。
1. 建议优先配置匹配范围较小的策略，后配置匹配范围较大的策略，以避免大范围策略覆盖小范围策略。

（5）默认策略

系统内置一条优先级最低的缺省DNS透明代理策略default。系统预设一条优先级最低的默认策略default，其匹配条件均为any（匹配所有报文），动作默认为“不代理”。

注意：对于几种选路方法配置并存的情况下，其优先级关系为：DNS透明代理自身配置的智能选路 > 策略路由智能选路 > 全局选路 > 普通明细路由选路

# **五、配置**

![image](assets/58534)

（1）开启DNS代理功能，出口设备接口绑定所属运营商的DNS服务器地址---模拟器智能命令行做

```ada
[FW1]dns-transparent-policy 	     //配置DNS代理策略
[FW1-policy-dns]dns transparent-proxy enable          //开启DNS透明代理功能
[FW1-policy-dns]dns server bind interface g1/0/1 preferred  8.8.8.8 alternate 8.8.8.9 health-check enable  //配置出接口的首选、备选DNS服务器地址，开启接口的健康检查功能
[FW1-policy-dns]dns server bind interface g1/0/3 preferred 9.9.9.8 alternate 9.9.9.9  health-check enable
```

![image](assets/58593)



![image](assets/58539)

（2）配置DNS服务器列表

![image](assets/58554)

（3）配置DNS透明代理策略

![image](assets/58550)

