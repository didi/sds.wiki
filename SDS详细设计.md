

# SDS中的关键概念
大家都知道**限流**的含义，或者说是**流控**，而**熔断**

# SDS架构设计
就如前面所说，SDS采用的是传统的C/S架构，只要Java应用依赖并使用了sds-client包，那么它就是一个SDS的客户端，sds-client中包含了限流、熔断和数据统计等功能。SDS-WEB作为Server端主要是为了配置降级策略、提供丰富的仪表盘并且保存客户端上传的统计数据、并应答最新的降级策略，如下图：
<div align="center">    
  <img src="https://pt-starimg.didistatic.com/static/starimg/img/fxnHAtPgtS1575906494316.png" alt="SDS架构图" align="center" />
</div>

那么sds-client.jar是如何和sds-web进行交互的？SDS客户端每10秒钟向SDS服务端发送一次心跳，用于上传SDS客户端在最近一个完整周期（10秒）内的统计和降级数据，并从服务端拉取最新的降级点策略信息。值得注意的是，sds-client.jar的依赖比较少，只靠内存来统计数据，各客户端的数据在服务端才进行聚合展现，服务端借助客户端的心跳来分发最新的降级点策略。
