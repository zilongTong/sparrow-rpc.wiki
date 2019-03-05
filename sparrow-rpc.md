基于Springboot1.5.X--Netty4--Protostuff--ZooKeeper--Javasist的分布式RPC框架

## rpc原理介绍 ##
   RPC（Remote Procedure Call Protocol）——远程过程调用协议，它是一种通过网络从远程计算机程序上请求服务，而不需要了解底层网络技术的协议。RPC协议假定某些传输协议的存在，如TCP或UDP，为通信程序之间携带信息数据。在OSI网络通信模型中，RPC跨越了传输层和应用层。RPC使得开发包括网络分布式多程序在内的应用程序更加容易，RPC 最核心要解决的问题就是在分布式系统间，如何执行另外一个地址空间上的函数、方法，就仿佛在本地调用一样。

## 技术栈 ##
   Springboot-Netty-Protostuff-ZooKeeper


protocol：传输协议

proxy：client代理，服务引用方调用方法通过代理发送远程消息

codec：协议编解码压缩等

transport：协议传输

registry：注册中心，服务注册服务发现

cluster：负载均衡，服务容错策略

其他：服务降级，服务隔离，服务治理