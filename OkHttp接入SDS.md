SDS提供了对OKHttp的扩展，可以让你在使用OKHttp时轻松接入对Sds的依赖。
我们提供了sds-okhttp的依赖，用实现Interceptor的方式对工程中访问的http接口进行切面，自动添加对应的降级点。
使用方式：

添加依赖
```xml
<dependency>
   <groupId>com.didiglobal.sds</groupId>
   <artifactId>sds-okhttp</artifactId>
   <version>1.0.1-SNAPSHOT</version>
</dependency>
```
注意：

1、sds-okhttp内置了sds-client的依赖

2、内置okhttp的版本是3.8.0