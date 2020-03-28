## 使用sds-easy来简化SDS的使用
> JDK8在函数式编程上的实践，通过Lambda来简化使用匿名函数时的编程方式，sds-easy也利用了这点，接下来我们来看个例子。
### 1. 确保添加了sds-easy的依赖
```xml
        <dependency>
            <groupId>com.didiglobal.sds</groupId>
            <artifactId>sds-easy</artifactId>
            <version>1.0.1-SNAPSHOT</version>
        </dependency>
```
### 2. 初始化SdsClient对象，作为单例使用即可。
```java
    // 这里配置我们官方的远程演示sds-admin地址
    private static final String SERVER_URL = "https://sds.chpengzh.com/";

    // 保证SdsClient对象的单例使用(线程安全)
    private static SdsClient sdsClient = SdsClientFactory.getOrCreateSdsClient("BikeBusinessDepartment", "order",
            SERVER_URL);
```
### 3. 设置一个降级点名称
```java
    // 创建订单的降级点名称
    private static final String CREATE_ORDER_POINT = "createOrderPoint";
```
### 4. 这里假定createOrder是我们需要SDS保护的业务方法，那么我们直接使用SdsEasyUtil即可。
```java
     Long orderId = SdsEasyUtil.invokerMethod(CREATE_ORDER_POINT, null,
            () -> createOrder(12345L, "杭州西湖区西溪谷G座")
     );
```
> 参见：https://github.com/didi/sds/blob/master/sds-example/src/main/java/com/didiglobal/sds/example/chapter2/UserSdsEasyAndSdsAdmin.java