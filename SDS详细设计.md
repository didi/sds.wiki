# SDS的设计初衷
SDS设计的初衷是提供一个简单、易用的降级工具，它需要提供一个jar，我们业务系统只要依赖它，使用其API，就可以使用常见的限流、熔断和降级功能，当然，它还需要有一个控制台，我们能动态调整限流、熔断策略。对，SDS就是如此简单、易用的一个系统。

# SDS中的关键概念

# SDS架构设计
SDS采用C/S架构，只要Java应用依赖并使用了sds-client包，那么它就是一个SDS的客户端，sds-client中包含了限流、熔断和数据统计等功能。SDS-WEB作为Server端主要是为了配置降级策略、提供丰富的仪表盘并且保存客户端上传的统计数据、并应答最新的降级策略，如下图：
<div align="center">    
  <img src="https://pt-starimg.didistatic.com/static/starimg/img/fxnHAtPgtS1575906494316.png" alt="SDS架构图" align="center" />
</div>

那么sds-client.jar是如何和sds-web进行交互的？SDS客户端每10秒钟向SDS服务端发送一次心跳，用于上传SDS客户端在最近一个完整周期（10秒）内的统计和降级数据，并从服务端拉取最新的降级点策略信息。值得注意的是，sds-client.jar的依赖比较少，只靠内存来统计数据，各客户端的数据在服务端才进行聚合展现，服务端借助客户端的心跳来分发最新的降级点策略。
