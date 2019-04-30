> 微信登录主要做了app，网站应用和公众号的。其实这三个都是获取用户信息的接口，流程都差不多，甚至连授权后回调地址都一样。

使用了jitpack发布版本依赖，不懂引入的请看引言

## 1. 关键类
- 注解：@EnableWechatWebAppLogin(网站应用)、@EnableWechatMobileAppLogin(移动应用)、@EnableWechatMpLogin(公众号)
- 业务类：WebAppLoginServiceImpl、MobileAppLoginServiceImpl、MpLoginServiceImpl
- 父类：WechatLoginServiceImpl
- 配置类：WebAppProperties、MobileAppProperties、MpProperties

## 2. 类说明

- **注解**：注解主要是开启spring boot的自动装配，把类实例交给ioc管理。如果不是使用spring boot开发的也不要紧。只要将对应的propreties类注入到业务类中就可以正常使用了。

- **业务类**：都继承了父类。因为拿到code之后获取用户信息啥之类的都是一样的，没必要重复造轮子。不同的是获取code的方式。app可以自己去拿到code，只要提供appid给他们就可以，另外两个只要提供链接重定向就好。app-secret是绝对不能交给前端的。否则别人反编译你的前端就嗨了。

- **配置类**: 就是应用id啥的配置，到时候做微信支付还会用到，我就抽出来做成common包了。

## 3.示例（以网站应用登录为例）

### 3.1 spring boot

- demo代码

```java
@SpringBootApplication
@Controller
@EnableWechatWebAppLogin
public class DemoApplication {

    @Autowired
    private WebAppLoginServiceImpl webAppLoginService;

    /**
     * 获取code
     * @return
     * @throws Exception
     */
    @GetMapping("/")
    public String login()throws Exception{
        String s = webAppLoginService.buildCodeUrl(RandomStringUtils.randomAlphanumeric(32));
        return "redirect:"+s;
    }

    /**
     * 回调获取用户信息
     * @param code
     * @param state
     * @param request
     * @return
     * @throws Exception
     */
    @RequestMapping("/userinfo")
    @ResponseBody
    public WechatUserInfo getUserInfo(String code, String state, HttpServletRequest request) throws Exception{
        System.out.println(request.getMethod()+" state:"+state);
        AccessTokenResp accessTokenResp = webAppLoginService.achieveAccessToken(code);
        WechatUserInfo wechatUserInfo = webAppLoginService.achieveUserInfo(accessTokenResp.getAccessToken(), accessTokenResp.getOpenid(), UserInfoLangEnum.EN);
        return wechatUserInfo;
    }

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```

- 配置
```yml
zeemoo:
  wechat:
    webapp:
      login-callback-url: 
      appid: 
      app-secret: 
    mp:
      login-callback-url: 
      appid: 
      app-secret: 
```

### 3.2 spring xml配置

```xml
    <bean id="mapping" class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations" value="classpath:loginConfig.properties"></property>

    </bean>
    <bean scope="prototype" id="webAppProperties" class="com.github.zeemood.wechat.common.config.webapp.WebAppProperties">
        <property name="appid" value="${webApp.appid}"></property>
        <property name="appSecret" value="${webApp.appsecret}"></property>
        <property name="loginCallbackUrl" value="${webApp.loginCallbackUrl}"></property>
    </bean>
```