### Dubbo 的简单介绍
它是一个分布式的服务框架，提供了 SOA 的解决方案。最大的特点是按照分层的方式来架构，使各层充分解耦。
主要分为以下几部分：
Provider.暴露服务的服务提供方
Consumer.调用远程服务的服务消费方
Registry.服务注册与发现的注册中心
Monitor.统计服务的调用次数和调用时间的监控中心
## 调用流程
0.服务容器负责启动，加载，运行服务提供者。 
1.服务提供者在启动时，向注册中心注册自己提供的服务。 
2.服务消费者在启动时，向注册中心订阅自己所需的服务。 
3.注册中心返回服务提供者地址列表给消费者，如果有变更，注册中心将基于长连接推送变更数据给消费者。 
4.服务消费者，从提供者地址列表中，基于软负载均衡算法，选一台提供者进行调用，如果调用失败，再选另一台调用。 
5.服务消费者和提供者，在内存中累计调用次数和调用时间，定时每分钟发送一次统计数据到监控中心

## 优点
1. 透明化的远程方法调用 
- 像调用本地方法一样调用远程方法；只需简单配置，没有任何API侵入。 
2. 软负载均衡及容错机制 
- 可在内网替代nginx lvs等硬件负载均衡器。 
3. 服务注册中心自动注册 & 配置管理 
-不需要写死服务提供者地址，注册中心基于接口名自动查询提供者ip。 
使用类似zookeeper等分布式协调服务作为服务注册中心，可以将绝大部分项目配置移入zookeeper集群。 
4. 服务接口监控与治理 
-Dubbo-admin与Dubbo-monitor提供了完善的服务接口管理与监控功能，针对不同应用的不同接口，可以进行 多版本，多协议，多注册中心管理。


## 安装
1.首先要安装 zookeeper，对配置无需修改，直接启动即可（直接启动为默认配置，可以将 conf 文件夹下的 zoo_sample.cfg复制一份 zoo.cfg,然后修改 dataDir=/home/zookeeper/data 指定的数据路径）

2.从 github 上下载管理平台源码 https://github.com/alibaba/dubbo
  mvn package -Dmaven.skip.test=true  编译 （这里只对 Dubbo-admin 工程编译即可，进入到该文件夹，执行打包命令）
  然后将打包好的 war 放到 tomcat 的 webapps 下(如果 zookeeper 修改了端口，则需要在 dubbo.pro 配置文件中修改) 启动  tomcat
 这里有个问题，如果你用的是 jdk1.8 启动会报错

 org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'uriBrokerService': Cannot create 
 inner bean '(inner bean)' of type [com.alibaba.citrus.service.uribroker.impl.URIBrokerServiceImpl$URIBrokerInfo] while 
 setting bean property 'brokers' with key [0]; 

 如果不想修改 tomcat 指定的 jdk 版本，那可以参考如下网址，重新打包
 http://blog.csdn.net/blue_dd/article/details/51298438

 也可以用别人打包好的，下载地址
 https://pan.baidu.com/s/1b1OP6A


启动 tomcat 就可以访问 其后台了，默认用户名和密码都是 root

3.编写实例
提供下载地址
https://pan.baidu.com/s/1cLHQBc 








