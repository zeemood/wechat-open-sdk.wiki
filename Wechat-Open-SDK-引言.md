> 说好的重构，懒癌拖了一年。说四月份更新，最后也只是更新了一部分，拖延症晚期，没救了。主要是所在公司没有怎么使用这方面的东西。微信支付的代码估计会难产了。说实话，看到以前自己写的代码，自己都嫌弃。这次的重构把项目接口和代码结构都做了调整，尽自己的能力让它变得优雅起来。

## 使用前的准备

使用了jitpack打包发布，所以使用之前要添加jitpack的仓库

```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
然后添加对应组件的依赖
```xml
	<dependency>
	    <groupId>com.github.zeemood.wechat-open-sdk</groupId>
	    <artifactId>{对应组件名}</artifactId>
	    <version>{TAG}</version>
	</dependency>
```
## 具体的代码示例：

### 1.[微信登录  wechat-open-sdk-login-spring-boot-starter](https://github.com/zeemood/wechat-open-sdk/wiki/%E5%BE%AE%E4%BF%A1%E7%99%BB%E5%BD%95)
### 2.[微信支付 wechat-open-sdk-pay-spring-boot-starter](https://github.com/zeemood/wechat-open-sdk/wiki/%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98)