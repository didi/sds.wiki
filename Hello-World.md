## 第一次体验SDS
之前说过，SDS是C/S架构，分为两部分，一部分是使用了sds-client.jar的业务系统（即SDS的客户端），另一部分是sds-admin（即SDS的控制台）。sds-client.jar其实也可以脱离sds-admin来单独使用，只需要降级策略在编码阶段就确定好即可。

## 单独使用sds-client.jar的Hello World
### 1. 初始化SdsClient对象（作为单例使用）
```java
    // 随便写个地址，因为我们此次的演示不会用到sds-admin
    private static final String SERVER_URL = "http://127.0.0.1:8887";

    // 保证SdsClient对象的单例使用(线程安全)
    private static SdsClient sdsClient = SdsClientFactory.getOrCreateSdsClient("BikeBusinessDepartment", "order", SERVER_URL);
```
> 参见：https://github.com/didi/sds/blob/master/sds-example/src/main/java/com/didiglobal/sds/example/chapter1/UseOriginApi.java

## 连接sds-admin来使用的Hello World