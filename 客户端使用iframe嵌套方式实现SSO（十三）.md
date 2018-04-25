<h3>
    一、简介
</h3>
<p>
    经过<a href="http://www.ibloger.net/article/3126.html" target="_blank">Cas 5.2.x版本使用 —— 实现SSO单点登录（九）</a> 和&nbsp;<a href="http://www.ibloger.net/article/3128.html" target="_blank">Cas 5.2.x版本使用 —— 自定义登录界面 / 自定义主题风格（十二）</a>文章介绍，我们的登录跳转都是302到了cas-server端的界面。<br/>
</p>
<p>
    现在有这么一个需求，假设我现在有6个子系统 A、B、C、D、E、F 需要接入CAS的单点登录。这几个系统相互之间没有太多联系，在没有接入单点登录之前，各自都有自己风格的登录界面。
</p>
<p>
    那么，以往的做法我们需要在CAS-Server中创建6个不同的主题来实现SSO。（所以cas提供了自定义风格方案）
</p>
<p>
    相比之下，我更倾向于授权时<span style="color: #FF0000;">依然使用子系统原有的登录界面</span>。稍作改动实现单点需求。
</p>
<p>
    这样好处就是，
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            cas-server服务端不需要过多更改，不懂webflow语法的朋友不至于陷入困境。
        </p>
    </li>
    <li>
        <p>
            客户端随意更改不牵连cas服务端，比如A系统修改背景图片，修改字体颜色。改完直接上线即可。cas服务端并不干预。因为cas服务一旦重启肯定会牵连其他子系统的登录认证；
        </p>
    </li>
</ul>
<p class="黄色文本框">
    备注：这几篇文章根据自身理解，并不一定正确，所以如果您有好的<span style="color: #AD9948; background-color: #FFF4B9;">CAS</span>前后端分离的单点登录架构，请在底部留言或给我联系。互相学习互相成长，感激不尽。
</p>
<h3>
    二、项目介绍
</h3>
<p style="white-space: normal;">
    这篇文章介绍的简单的前后端分离sso实现，很简单，2个app1前端，用于浏览器访问，2个Restful Api后端，用于提供接口数据，一个cas-server服务器<br/>
</p>
<p style="white-space: normal;">
    前端就是html页面，所有数据来自后端api接口提供，只是把cas-client设置在了前端而已，由于自己对nodejs掌握不够深入，暂且是用这种方式前后端分离吧。
</p>
<p style="white-space: normal;">
    在观察淘宝、天猫、阿里巴巴的登录界面时发现，其实他们也是用到了Iframe嵌套方式实现SSO，嵌套的URL中，根据参数来区分不同的风格
</p>
<p style="white-space: normal;">
    个人根据这个启发做了这篇文章的尝试。<span style="color: #FF0000;"><strong>仅供学习参考</strong></span>。至于线上使用，慎重考虑。
</p>
<p style="white-space: normal;">
    这种方式有点讨巧，是吧CAS的TGC和ST验证，在Iframe中进行了，可自行通过浏览器debug查看整个过程。
</p>
<p style="white-space: normal;">
    <strong>主要难点，iframe 中登录完成之后，如何跳转回来。</strong>
</p>
<p style="white-space: normal;">
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/13/201804201524197999115474.png" alt="WX20180420-121544@2x.png"/>
</p>
<p style="white-space: normal;">
    比较推荐做法是，先观察理解下淘宝和京东的SSO实现。当然，底部已经提供了相关文章，自行打开阅读。
</p>
<table width="-105">
    <thead>
        <tr class="firstRow">
            <th style="word-break: break-all;">
                项目名称
            </th>
            <th style="word-break: break-all;">
                访问地址
            </th>
            <th>
                功能
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="word-break: break-all;">
                cas-app1
            </td>
            <td style="word-break: break-all;">
                http://app1.com:8181/fire
            </td>
            <td style="word-break: break-all;">
                客户端1（浏览器访问）[cas-client在此]
            </td>
        </tr>
        <tr>
            <td style="word-break: break-all;">
                cas-app2
            </td>
            <td style="word-break: break-all;">
                http://app2.com:8282/water
            </td>
            <td>
                客户端2（浏览器访问）[cas-client在此]
            </td>
        </tr>
        <tr>
            <td style="word-break: break-all;">
                cas-client1
            </td>
            <td>
                http://client1.com:8888/
            </td>
            <td>
                后端接口1
            </td>
        </tr>
        <tr>
            <td style="word-break: break-all;">
                cas-client2
            </td>
            <td>
                http://client2.com:8889/
            </td>
            <td>
                后端接口2
            </td>
        </tr>
        <tr>
            <td>
                cas-server-rest
            </td>
            <td style="word-break: break-all;">
                http://cas.server.com:8484/cas
            </td>
            <td>
                CAS-Server
            </td>
        </tr>
    </tbody>
</table>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            app1 和 app2 内容一致
        </p>
    </li>
    <li>
        <p>
            client1 和 client2 内容一致
        </p>
    </li>
</ul>
<p>
    本地hosts文件配置如下
</p>
<pre>127.0.0.1    cas.server.com
127.0.0.1    app1.com 
127.0.0.1    app2.com 
127.0.0.1    client1.com 
127.0.0.1    client2.com</pre>
<h4>
    问：为什么要把 cas-client 放在了 app 前端，而不是 client 后端？<br/>
</h4>
<p>
    答：后端 api 接口功能，只生产数据即可，不用关注太多业务上的逻辑（实际上，CAS也是建议把cas-client设置在你所访问请求的一方）。
</p>
<h2>
    三、实战
</h2>
<h3>
    cas&nbsp;服务端
</h3>
<h4>
    1、application.properties 配置<br/>
</h4>
<p>
    客户端自定义登录的 login.html 页面，然后使用<code>iframe</code>方式嵌套了cas-server 的自定义登录界面时，默认是不允许的，会出现<span style="color: #FF0000;">X-Frame-Options</span>错误
</p>
<pre class="prism-highlight prism-language-markdown">Refused to display &#39;https://cas.server.com:8443/cas/login?service=http://app1.com:8181/api/hello&#39; in a frame because it set &#39;X-Frame-Options&#39; to &#39;deny&#39;.</pre>
<p>
    默认CAS中，将<code>X-Frame-Options</code>设置为了<code>deny</code>
</p>
<p>
    解决方案：在<code>application.properties</code>文件中，加入下面配置
</p>
<pre class="prism-highlight prism-language-markdown">##
# CAS Authentication Credentials
#
cas.authn.accept.users=tingfeng::tingfeng

#取消x-frame-options为deny限制，允许外部项目使用iframe嵌入cas-server登录页面
cas.httpWebRequest.header.xframe=false</pre>
<h4 style="white-space: normal;">
    2、casLoginView.html&nbsp;登录界面
</h4>
<p>
    在JavaScript中增加来源，用于登录之后跳转<br/>
</p>

```java
&lt;!DOCTYPE html&gt;
&lt;html&gt;

&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot; /&gt;
    &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1&quot; /&gt;
    &lt;meta http-equiv=&quot;X-UA-Compatible&quot; content=&quot;IE=edge&quot; /&gt;
    &lt;title th:text=&quot;${#themes.code(&#39;pageTitle&#39;)}&quot;&gt;&lt;/title&gt;
    &lt;link rel=&quot;stylesheet&quot; th:href=&quot;@{${#themes.code(&#39;css.file&#39;)}}&quot; /&gt;
&lt;/head&gt;

&lt;body&gt;
&lt;h3 th:text=&quot;${#themes.code(&#39;pageTitle&#39;)}&quot;&gt;&lt;/h3&gt;
&lt;div&gt;
    &lt;form id=&quot;loginForm&quot; method=&quot;post&quot; th:object=&quot;${credential}&quot;&gt;
        &lt;div th:if=&quot;${#fields.hasErrors(&#39;*&#39;)}&quot;&gt;&lt;span th:each=&quot;err : ${#fields.errors(&#39;*&#39;)}&quot; th:utext=&quot;${err}&quot; /&gt;
        &lt;/div&gt;
        &lt;h4 th:utext=&quot;#{screen.welcome.instructions}&quot;&gt;&lt;/h4&gt;
        &lt;section class=&quot;row&quot;&gt;
            &lt;label for=&quot;username&quot; th:utext=&quot;#{screen.welcome.label.netid}&quot; /&gt;
            &lt;div th:unless=&quot;${openIdLocalId}&quot;&gt;
                &lt;input class=&quot;required&quot; id=&quot;username&quot; size=&quot;25&quot; tabindex=&quot;1&quot; type=&quot;text&quot; th:disabled=&quot;${guaEnabled}&quot; th:field=&quot;*{username}&quot; th:accesskey=&quot;#{screen.welcome.label.netid.accesskey}&quot; autocomplete=&quot;off&quot; th:value=&quot;casuser&quot; /&gt;
            &lt;/div&gt;
        &lt;/section&gt;
        &lt;section class=&quot;row&quot;&gt;
            &lt;label for=&quot;password&quot; th:utext=&quot;#{screen.welcome.label.password}&quot; /&gt;
            &lt;div&gt;
                &lt;input class=&quot;required&quot; type=&quot;password&quot; id=&quot;password&quot; size=&quot;25&quot; tabindex=&quot;2&quot; th:accesskey=&quot;#{screen.welcome.label.password.accesskey}&quot; th:field=&quot;*{password}&quot; autocomplete=&quot;off&quot; th:value=&quot;Mellon&quot; /&gt;
            &lt;/div&gt;
        &lt;/section&gt;

        &lt;section&gt;
            &lt;input type=&quot;hidden&quot; name=&quot;execution&quot; th:value=&quot;${flowExecutionKey}&quot;/&gt;
            &lt;input type=&quot;hidden&quot; name=&quot;_eventId&quot; value=&quot;submit&quot;/&gt;
            &lt;input type=&quot;hidden&quot; name=&quot;geolocation&quot;/&gt;
            &lt;input class=&quot;btn btn-submit btn-block&quot;
                   accesskey=&quot;l&quot;
                   th:value=&quot;#{screen.welcome.button.login}&quot;
                   tabindex=&quot;6&quot;
                   type=&quot;button&quot; onclick=&quot;login()&quot;/&gt;
        &lt;/section&gt;
    &lt;/form&gt;
&lt;/div&gt;
&lt;script&gt;
    var targetUrl = &#39;&#39;;
    window.onload = function () {
        targetUrl = window.location.search.split(&#39;=&#39;)[1];
        console.log(&#39;来自父窗口：&#39;, targetUrl);
    };

    function login() {
        document.getElementById(&#39;loginForm&#39;).submit();
        parent.postMessage(JSON.stringify({target: targetUrl}), &#39;*&#39;);
    }

&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
```

<h3>
    app&nbsp;客户端
</h3>
<h4>
    项目结构
</h4>

```bash
➜  src tree
.
└── main
    ├── java
    │   └── com
    │       └── tingfeng
    │           ├── AppRun.java （程序入口）
    │           ├── cas
    │           │   ├── auth
    │           │   │   └── SimpleUrlPatternMatcherStrategy.java （不拦截过滤）
    │           │   └── config
    │           │       └── CasConfig.java （常用配置）
    │           ├── controller
    │           │   └── HelloController.java （api接口地址）
    │           ├── domain
    │           │   └── User.java （普通用户Bean）
    │           └── utils
    │               └── HttpClientProxyUtil.java （http请求工具）
    ├── resources
    │   └── application.yml
    └── webapp
        ├── assets
        │   └── js
        │       └── common.js
        ├── books.html （拦截）
        ├── hello.html （不拦截）
        ├── index.html （不拦截）
        ├── login.html （不拦截）
        ├── users.html （拦截）
        └── world.html （不拦截）

14 directories, 14 files
```

<h4>
    login.html 登录界面
</h4>
<p>
    JavaScript中接受用于登录后的跳转<br/>
</p>

```java
&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;en&quot;&gt;
&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;title&gt;登录界面&lt;/title&gt;
&lt;/head&gt;

&lt;script src=&quot;https://cdn.bootcss.com/jquery/3.3.1/jquery.min.js&quot;&gt;&lt;/script&gt;
&lt;script src=&quot;assets/js/common.js&quot;&gt;&lt;/script&gt;
&lt;script&gt;

 $(document).ready(function () {

        var cas_loginUrl = &quot;https://cas.server.com:8443/cas/login&quot;;
 var service = GetQueryString(&quot;service&quot;);

 if (service == null) {
            $(&#39;#myIframe&#39;).attr(&#39;src&#39;, cas_loginUrl);
 } else {
            cas_loginUrl = cas_loginUrl + &quot;?service=&quot; + service;
 $(&#39;#myIframe&#39;).attr(&#39;src&#39;, cas_loginUrl);
 }
    });

&lt;/script&gt;
&lt;body&gt;

&lt;h2&gt;Iframe方式嵌入Cas Server自定义登录页&lt;/h2&gt;
&lt;iframe id=&quot;myIframe&quot; src=&quot;&quot; width=&quot;1000px&quot; style=&quot;height: 800px;&quot;&gt;

&lt;/iframe&gt;
&lt;script&gt;
 //接收子窗口消息
 window.addEventListener(&quot;message&quot;, function (e) {
        console.info(&#39;来自子窗口:&#39;, e);
 setTimeout(function () {
            window.location.replace(decodeURIComponent(JSON.parse(e.data).target));// 必须decodeURIComponent页面才刷新，否则有问题
 }, 1500)
    }, false);
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
```

<h4>
    AppRun.java
</h4>
<p>
    SpringBoot程序入口，包含cas-client.jar的过滤器配置信息（前后端分离，只拦截了 xxx.html 的文件，并不是拦截所有或api接口url）
</p>

```java
package com.tingfeng;

import com.tingfeng.cas.config.CasConfig;
import org.jasig.cas.client.authentication.AuthenticationFilter;
import org.jasig.cas.client.session.SingleSignOutFilter;
import org.jasig.cas.client.session.SingleSignOutHttpSessionListener;
import org.jasig.cas.client.util.HttpServletRequestWrapperFilter;
import org.jasig.cas.client.validation.Cas30ProxyReceivingTicketValidationFilter;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.boot.web.servlet.ServletListenerRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;
import org.springframework.web.filter.CharacterEncodingFilter;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;

import java.util.EventListener;
import java.util.HashMap;
import java.util.Map;

@SpringBootApplication
public class AppRun {
    private static final String ENCODING = &quot;UTF-8&quot;;

    /*************************************   SSO配置-开始   ************************************************/

    /**
     * SingleSignOutHttpSessionListener 添加监听器
     * 用于单点退出，该过滤器用于实现单点登出功能，可选配置
     *
     * @return
     */
    @Bean
    public ServletListenerRegistrationBean&lt;EventListener&gt; singleSignOutListenerRegistration() {
        ServletListenerRegistrationBean&lt;EventListener&gt; registrationBean = new ServletListenerRegistrationBean&lt;EventListener&gt;();
        registrationBean.setListener(new SingleSignOutHttpSessionListener());
        registrationBean.setOrder(1);
        return registrationBean;
    }

    /**
     * SingleSignOutFilter 登出过滤器
     * 该过滤器用于实现单点登出功能，可选配置
     *
     * @return
     */
    @Bean
    public FilterRegistrationBean filterSingleRegistration() {
        FilterRegistrationBean registration = new FilterRegistrationBean();
        registration.setFilter(new SingleSignOutFilter());
        // 设定匹配的路径
        registration.addUrlPatterns(&quot;/*&quot;);
        Map&lt;String, String&gt; initParameters = new HashMap();
        initParameters.put(&quot;casServerUrlPrefix&quot;, CasConfig.CAS_SERVER_LOGIN_PATH);
        registration.setInitParameters(initParameters);
        // 设定加载的顺序
        registration.setOrder(1);
        return registration;
    }


    /**
     * AuthenticationFilter 授权过滤器
     *
     * @return
     */
    @Bean
    public FilterRegistrationBean filterAuthenticationRegistration() {

        FilterRegistrationBean registration = new FilterRegistrationBean();
        Map&lt;String, String&gt; initParameters = new HashMap();

        registration.setFilter(new AuthenticationFilter());
        registration.addUrlPatterns(&quot;*.html&quot;);
        initParameters.put(&quot;casServerLoginUrl&quot;, CasConfig.APP_LOGIN_PAGE);
        initParameters.put(&quot;serverName&quot;, CasConfig.SERVER_NAME);

        // 不拦截的请求
        initParameters.put(&quot;ignorePattern&quot;, &quot;^.*[.](js|css|gif|png|zip)$&quot;);

        // 表示过滤所有
        initParameters.put(&quot;ignoreUrlPatternType&quot;, &quot;com.tingfeng.cas.auth.SimpleUrlPatternMatcherStrategy&quot;);

        registration.setInitParameters(initParameters);
        // 设定加载的顺序
        registration.setOrder(1);
        return registration;
    }


    /**
     * Cas30ProxyReceivingTicketValidationFilter 验证过滤器
     * 该过滤器负责对Ticket的校验工作，必须启用它
     *
     * @return
     */
    @Bean
    public FilterRegistrationBean filterValidationRegistration() {
        FilterRegistrationBean registration = new FilterRegistrationBean();
        registration.setFilter(new Cas30ProxyReceivingTicketValidationFilter());
        // 设定匹配的路径
        registration.addUrlPatterns(&quot;*.html&quot;);
        Map&lt;String, String&gt; initParameters = new HashMap();
        initParameters.put(&quot;casServerUrlPrefix&quot;, CasConfig.CAS_SERVER_PATH);
        initParameters.put(&quot;serverName&quot;, CasConfig.SERVER_NAME);
        initParameters.put(&quot;useSession&quot;, &quot;true&quot;);
        initParameters.put(&quot;redirectAfterValidation&quot;, &quot;true&quot;);
        registration.setInitParameters(initParameters);
        // 设定加载的顺序
        registration.setOrder(1);
        return registration;
    }

    /**
     * HttpServletRequestWrapperFilter wraper过滤器
     * 该过滤器负责实现HttpServletRequest请求的包裹，
     * 比如允许开发者通过HttpServletRequest的getRemoteUser()方法获得SSO登录用户的登录名，可选配置。
     *
     * @return
     */
    @Bean
    public FilterRegistrationBean filterWrapperRegistration() {
        FilterRegistrationBean registration = new FilterRegistrationBean();
        registration.setFilter(new HttpServletRequestWrapperFilter());
        // 设定匹配的路径
        registration.addUrlPatterns(&quot;/*&quot;);
        // 设定加载的顺序
        registration.setOrder(1);
        return registration;
    }


    /*************************************   SSO配置-结束   ************************************************/


    /**
     * CharacterEncodingFilter 编码过滤器
     *
     * @return
     */
    @Bean
    public FilterRegistrationBean filterEncodeRegistration() {
        FilterRegistrationBean registration = new FilterRegistrationBean();
        registration.setFilter(new CharacterEncodingFilter());
        // 设定匹配的路径
        registration.addUrlPatterns(&quot;/*&quot;);
        Map&lt;String, String&gt; initParameters = new HashMap();
        initParameters.put(&quot;encoding&quot;, ENCODING);
        registration.setInitParameters(initParameters);
        // 设定加载的顺序
        registration.setOrder(1);
        return registration;
    }

    /**
     * 设定首页
     */
    @Configuration
    public class DefaultView extends WebMvcConfigurerAdapter {

        @Override
        public void addViewControllers(ViewControllerRegistry registry) {
            //设定首页为index
            registry.addViewController(&quot;/&quot;).setViewName(&quot;forward:/index.html&quot;);

            //设定匹配的优先级
            registry.setOrder(Ordered.HIGHEST_PRECEDENCE);

            //添加视图控制类
            super.addViewControllers(registry);
        }
    }

    public static void main(String[] args) {
        SpringApplication.run(AppRun.class, args);
    }
}
```

<h4>
    books.html
</h4>

```java
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;title&gt;图书列表数据&lt;/title&gt;
&lt;/head&gt;
&lt;script src=&quot;https://cdn.bootcss.com/jquery/3.3.1/jquery.min.js&quot;&gt;&lt;/script&gt;
&lt;script src=&quot;assets/js/common.js&quot;&gt;&lt;/script&gt;
&lt;script&gt;
    function load() {
        $.ajax({
            type: &quot;GET&quot;,
            async: false,
            cache: false,
            url: getRootPath() + &quot;/api/books&quot;,
            success: function (msg) {
                console.info(&quot;请求成功&quot;);
                console.info(msg);
                $.each(msg, function (i, item) {
                    $(&quot;#msg&quot;).append(JSON.stringify(item)).append(&#39;&lt;br/&gt;&#39;);
                });
            },
            error: function (msg) {
                console.info(&quot;请求Error&quot;);
                console.info(msg);
            }
        });
    }
&lt;/script&gt;
&lt;body onload=&quot;load()&quot;&gt;
访问 books.html
&lt;h1&gt;图书列表&lt;/h1&gt;
&lt;div id=&quot;msg&quot;&gt;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;
```

<h4>
    HelloController.java
</h4>

```java
package com.tingfeng.controller;

import com.google.gson.Gson;
import com.tingfeng.domain.User;
import com.tingfeng.utils.HttpClientProxyUtil;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping(&quot;/api&quot;)
public class HelloController {

    private static String API_BASE_URL = &quot;http://client1.com:8888/api&quot;;

    @GetMapping(&quot;/hello&quot;)
    public String hello() {
        return &quot;前端 Hello 接口响应&quot;;
    }

    @GetMapping(&quot;/world&quot;)
    public String world() {

        String result = HttpClientProxyUtil.sendGet(API_BASE_URL + &quot;/world&quot;, &quot;&quot;);
        System.out.println(&quot;Client1 接口响应结果：&quot; + result);

        return result;
    }

    @GetMapping(&quot;/users&quot;)
    public List&lt;User&gt; users() {
        String result = HttpClientProxyUtil.sendGet(API_BASE_URL + &quot;/users&quot;, &quot;&quot;);
        System.out.println(&quot;Client1 接口响应结果：&quot; + result);

        if (null != result &amp;&amp; !result.equals(&quot;&quot;)) {
            Gson gson = new Gson();
            List&lt;User&gt; userList = gson.fromJson(result, List.class);
            return userList;
        }

        return null;
    }

    @GetMapping(&quot;/books&quot;)
    public List&lt;String&gt; books() {

        String result = HttpClientProxyUtil.sendGet(API_BASE_URL + &quot;/books&quot;, &quot;&quot;);
        System.out.println(&quot;Client1 接口响应结果：&quot; + result);

        if (null != result &amp;&amp; !result.equals(&quot;&quot;)) {
            Gson gson = new Gson();
            List&lt;String&gt; nameList = gson.fromJson(result, List.class);
            return nameList;
        }

        return null;
    }

}
```

<h3>
    测试演示
</h3>
<p>
    访问到books.html 受限资源时，跳转到登陆界面
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/13/201804201524208015201955.png" alt="WX20180420-143935@2x.png"/>
</p>
<p>
    出现上面原因是因为我的证书是自己生成的
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/13/201804201524208097686882.png" alt="WX20180420-144036@2x.png"/>
</p>
<p>
    先给授权下，然后再刷新就好了
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/13/201804201524208120130488.png" alt="WX20180420-143541@2x.png"/>
</p>
<p>
    跳转，用了笨方法做了一个setTimeout函数
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/13/201804201524208208550174.gif" alt="Untitled.gif"/>
</p>
<h3>
    我的源码
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record/tree/master/iframe-sso" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/tree/master/iframe-sso</a>
</p>
<h3>
    视频完整演示
</h3>
<p>
    <a href="http://v.qq.com/x/page/p0614wjt2gy.html" target="_blank" textvalue="http://v.qq.com/x/page/p0614wjt2gy.html">http://v.qq.com/x/page/p0614wjt2gy.html</a>
</p>
<h3>
    参考文档
</h3>
<p>
    <a href="http://www.ibloger.net/article/3052.html" target="_blank">阿里（淘宝、天猫、一淘）、京东SSO分析</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#http-web-requests" target="_blank">https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#http-web-requests</a>
</p>