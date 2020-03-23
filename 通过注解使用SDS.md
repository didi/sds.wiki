## 1. 两种注解接入方式
SDS也支持使用注解接入，我们只需要在方法上使用 **@SdsDowngradeMethod** 即可。注解的接入方式有两种，一种是使用**Java 
Agent**的能力来在类加载时将SDS代码植入（类似于Pinpoint的做法），另一种是利用**Aspectj**的能力来动态植入。
## 2. 方式一：通过Java Agent来接入SDS注解
第一步：通过maven依赖sds-bootstrap.jar（或者将sds-bootstrap.jar放到某个绝对路径下，例如/home/sds/lib/sds-bootstrap.jar）
```xml
    <dependency>
        <groupId>com.didiglobal.sds</groupId>
        <artifactId>sds-bootstrap</artifactId>
        <version>1.0.1-SNAPSHOT</version>
    </dependency>
```
第二步：在JVM启动时通过javaagent来引入sds-bootstrap.jar，所以我们需要修改启动脚本，例如：
```jvm
### 通过相对路径引入sds-bootstrap.jar (这里假设项目打完包后sds-bootstrap.jar在启动脚本当前目录的lib目录下)
java -javaagent:lib/sds-bootstrap.jar MyApplication

## 当然也可以通过绝对路径引入sds-bootstrap.jar
java -javaagent:/home/sds/lib/sds-bootstrap.jar MyApplication
```
第三步：这样就可以直接在类方法中使用 **@SdsDowngradeMethod** 了。
> 注意：该方式对类中的任何方法，不管是private还是public都有效。

## 3. 方式二：通过Spring AOP(Aspectj方式）来接入SDS注解
第一步：项目需要依赖sds-aspectj.jar，例如：
```xml
    <dependency>
        <groupId>com.didiglobal.sds</groupId>
        <artifactId>sds-aspectj</artifactId>
        <version>1.0.1-SNAPSHOT</version>
    </dependency>
```
第二步：如果使用了Spring(当然也包含Spring Boot)，那么需要创建一个SdsPointAspect Bean：
```java
@Configuration
public class SdsConfiguration {
    @Bean
    public SdsPointAspect createSdsPointAspect() {
        return new SdsPointAspect();
    }
}
```
或者使用XML配置：
```xml
    <bean id="sdsPointAspect" class="com.didiglobal.sds.aspectj.SdsPointAspect"/>
```
第三步：确保开启了Spring的Aspectj的自动代理(参见Spring文档：https://docs.spring.io/spring/docs/4.3.26.RELEASE/spring-framework-reference/htmlsingle/#aop-aspectj-support)：
```java
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {
}
```
也可以通过XML配置开启：
```xml 
    <aop:aspectj-autoproxy/>
```
第四步：这样就可以直接在Spring Bean的方法中使用 **@SdsDowngradeMethod** 了。
> 注意：该方式无法对类的private方法生效。

> 提醒：Java Agent方式和Spring AOP方式请不要同时使用！