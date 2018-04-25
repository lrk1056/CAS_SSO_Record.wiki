<h3>
    一、什么是 Cas代理认证
</h3>
<p>
    考虑这样一种场景：有两个应用App1和App2，它们都是受Cas Server保护的，即请求它们时都需要通过Cas Server的认证。现需要在App1中通过Http请求访问App2，显然该请求将会被App2配置的Cas的<code>AuthenticationFilter</code>拦截并转向Cas Server，Cas Server将引导用户进行登录认证，这样我们也就不能真正的访问到App2了。针对这种应用场景，Cas也提供了对应的支持。
</p>
<h3>
    二、Cas 代理认证原理
</h3>
<p>
    Cas Proxy可以让我们轻松的通过App1访问App2时通过Cas Server的认证，从而访问到App2。其主要原理是这样的，App1先通过Cas Server的认证，然后向Cas Server申请一个针对于App2的proxy ticket，之后在访问App2时把申请到的针对于App2的<code>proxy ticket</code>以参数<code>ticket</code>传递过去。App2的<code>AuthenticationFilter</code>将拦截到该请求，发现该请求携带了<code>ticket</code>参数后将放行交由后续的Ticket Validation Filter处理。Ticket Validation Filter将会传递该ticket到Cas Server进行认证，显然该ticket是由Cas Server针对于App2发行的，App2在申请校验时是可以校验通过的，这样我们就可以正常的访问到App2了。
</p>
<p>
    针对Cas Proxy的原理，官网有一张图很能说明问题（官网看着不爽，我重新写了一个），如下所示。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524209923963641.png" alt="cas_proxy_flow_diagram.png"/>
</p>
<h3>
    三、Cas 代理如何配置
</h3>
<p>
    Cas Proxy实现的核心是<code>Cas20ProxyReceivingTicketValidationFilter</code>，该Filter是Ticket Validation Filter的一种。使用Cas Proxy时我们需要使用<code>Cas20ProxyReceivingTicketValidationFilter</code>作为我们的Ticket Validation Filter，而且对于代理端而言该Filter需要放置在<code>AuthenticationFilter</code>之前。对于上述应用场景而言，App1就是我们的代理端，而App2就是我们的被代理端。
</p>
<p>
    <code>Cas20ProxyReceivingTicketValidationFilter</code>在代理端与被代理端的配置是不一样的。
</p>
<p>
    在我的Demo中，用的是<code>Cas30ProxyReceivingTicketValidationFilter</code>验证器，但其实如果你观察源码就会发现<code>Cas30ProxyReceivingTicketValidationFilter</code>实际上是继承自<code>Cas20ProxyReceivingTicketValidationFilter</code>，通过下面的图可以看出继承关系
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524212409105073.png" alt="001.png"/>
</p>
<h4>
    我为什么会使用<code>Cas30ProxyReceivingTicketValidationFilter</code>？
</h4>
<p>
    这是因为我喜欢最新的内容，CAS是基于HTTP2，3的协议，要求每个组件都可以通过特定的URI访问。
</p>
<p>
    如下表格，&nbsp;<code>Cas30</code>用的就是<code>/p3/xxx</code>，这点通过debug或查看cas-client.jar源码就能发现.
</p>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                URI
            </th>
            <th>
                描述
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                /login
            </td>
            <td>
                登录
            </td>
        </tr>
        <tr>
            <td>
                /logout
            </td>
            <td>
                销毁CAS会话（注销）
            </td>
        </tr>
        <tr>
            <td>
                /validate
            </td>
            <td>
                service ticket validation
            </td>
        </tr>
        <tr>
            <td>
                /serviceValidate
            </td>
            <td>
                service ticket validation [CAS 2.0]
            </td>
        </tr>
        <tr>
            <td>
                /proxyValidate
            </td>
            <td>
                service/proxy ticket validation [CAS 2.0]
            </td>
        </tr>
        <tr>
            <td>
                /proxy
            </td>
            <td>
                proxy ticket service [CAS 2.0]
            </td>
        </tr>
        <tr>
            <td>
                /p3/serviceValidate
            </td>
            <td>
                service ticket validation [CAS 3.0]
            </td>
        </tr>
        <tr>
            <td>
                /p3/proxyValidate
            </td>
            <td>
                service/proxy ticket validation [CAS 3.0]
            </td>
        </tr>
    </tbody>
</table>
<h4>
    Cas20ProxyReceivingTicketValidationFilter 配置参数介绍
</h4>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                属性
            </th>
            <th>
                描述
            </th>
            <th align="center">
                需要
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                <code>casServerUrlPrefix</code>
            </td>
            <td>
                CAS服务器URL的开始，即<code>https://localhost:8443/cas</code>
            </td>
            <td align="center">
                是
            </td>
        </tr>
        <tr>
            <td>
                <code>serverName</code>
            </td>
            <td>
                此应用程序所在的服务器的名称。服务URL将使用此动态构建,即<code>https://localhost:8443</code>（您必须包含协议，但如果端口是标准端口，则端口是可选的）
            </td>
            <td align="center">
                是
            </td>
        </tr>
        <tr>
            <td>
                <code>renew</code>
            </td>
            <td>
                指定是否<code>renew=true</code>应该发送到CAS服务器。有效值是<code>true/false</code>（或根本没有值）。请注意，<code>renew</code>不能将其指定为本地<code>init-param</code>设置
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>redirectAfterValidation</code>
            </td>
            <td>
                是否在故障单验证后重定向到相同的URL，但没有参数中的故障单。默认为true
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>useSession</code>
            </td>
            <td>
                是否在会话中存储断言。如果不使用会话，则每个请求都需要票证。默认为<code>true</code>
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>exceptionOnValidationFailure</code>
            </td>
            <td>
                是否在票证验证失败时抛出异常。默认为<code>true</code>
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>proxyReceptorUrl</code>
            </td>
            <td>
                要查看<code>PGTIOU/PGT</code>来自CAS服务器的响应的URL 。应该从上下文的根来定义。例如，如果您的应用程序部署在<code>/cas-client-app</code>您想要的代理服务器URL中，``/cas-client-app/my/receptor<code>您需要配置proxyReceptorUrl</code>/my/receptor`
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>acceptAnyProxy</code>
            </td>
            <td>
                指定是否有任何代理正常。默认为<code>false</code>。
            </td>
            <td align="center">
                没有
            </td>
        </tr>
        <tr>
            <td>
                <code>allowedProxyChains</code>
            </td>
            <td>
                指定代理链。每个可接受的代理链应包含一个由空格分隔的URL列表（用于完全匹配）或URL的正则表达式（由^字符开始）。每个可接受的代理链应该出现在自己的行上
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>proxyCallbackUrl</code>
            </td>
            <td>
                用于提供CAS服务器以接受代理授予票证的回叫URL
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>proxyGrantingTicketStorageClass</code>
            </td>
            <td>
                指定具有无参数构造函数的<code>ProxyGrantingTicketStorage</code>类的实现。
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>sslConfigFile</code>
            </td>
            <td>
                包含用于客户端SSL配置的SSL设置的属性文件的引用，用于反向通道调用期间。该配置包括用于键protocol默认为<code>SSL</code>，<code>keyStoreType</code>，<code>keyStorePath</code>，<code>keyStorePass</code>，<code>keyManagerType</code>默认为<code>SunX509</code>和<code>certificatePassword</code>。
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>encoding</code>
            </td>
            <td>
                指定客户端应使用的编码字符集
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>secretKey</code>
            </td>
            <td>
                <code>proxyGrantingTicketStorageClass</code>它使用的密钥，如果它支持加密。
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>cipherAlgorithm</code>
            </td>
            <td>
                该算法使用的<code>proxyGrantingTicketStorageClass</code>是否支持加密。默认为DESede
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>millisBetweenCleanUps</code>
            </td>
            <td>
                清理任务的启动延迟从存储中删除过期票证。默认为<code>60000 msec</code>
            </td>
            <td align="center">
                否
            </td>
        </tr>
        <tr>
            <td>
                <code>ticketValidatorClass</code>
            </td>
            <td>
                要使用/创建票证验证程序类
            </td>
            <td align="center">
                没有
            </td>
        </tr>
        <tr>
            <td>
                <code>hostnameVerifier</code>
            </td>
            <td>
                主机名验证程序类名称，用于进行反向通话
            </td>
            <td align="center" style="word-break: break-all;">
                否
            </td>
        </tr>
    </tbody>
</table>
<h3>
    四、项目实战
</h3>
<p>
    项目采用 SpringBoot + maven 方式构建
</p>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                文件名称
            </th>
            <th>
                域名
            </th>
            <th>
                功能
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                client1
            </td>
            <td style="word-break: break-all;">
                http://client1.com:8888/
            </td>
            <td>
                客户端1 后台接口（代理方）
            </td>
        </tr>
        <tr>
            <td>
                client2
            </td>
            <td>
                http://client2.com:8889/
            </td>
            <td>
                客户端2 后台接口（被代理方）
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
<h4>
    1、本地hosts文件配置如下
</h4>
<pre>127.0.0.1    cas.server.com
127.0.0.1    client1.com
127.0.0.1    client2.com</pre>
<h4>
    2、代理方配置
</h4>
<p>
    既然<code>Cas20ProxyReceivingTicketValidationFilter</code>是一个Ticket Validation Filter，所以之前我们介绍的Ticket Validation Filter需要配置的参数，在这里也需要配置，所不同的是对于代理端的<code>Cas20ProxyReceivingTicketValidationFilter</code>必须指定另外的两个参数：<code>roxyCallbackUrl</code>和<code>proxyReceptorUrl</code>。
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            proxyCallbackUrl：用于指定一个回调地址，在代理端通过Cas Server校验ticket成功后，Cas Server将回调该地址以传递<code>pgtId</code>和<code>pgtIou</code>，<code>Cas20ProxyReceivingTicketValidationFilter</code>在接收到对应的响应后会将它们保存在内部持有的<code>ProxyGrantingTicketStorage</code>中。之后在对传递过来的<code>ticket</code>进行<code>validate</code>的时候又会根据<code>pgtIou</code>从<code>ProxyGrantingTicketStorage</code>中获取对应的<code>pgtId</code>，用以保存在<code>AttributePrincipal</code>中，而<code>AttributePrincipal</code>又会保存在<code>Assertion</code>中。<code>proxyCallbackUrl</code>因为是指定Cas Server回调的地址，所以其必须是一个可以供外部访问的绝对地址。此外，因为Cas Server默认只回调使用安全通道协议<code>https</code>进行通信的地址，所以我们的<code>proxyCallbackUrl</code>需要是一个使用<code>https</code>协议访问的地址。
        </p>
    </li>
    <li>
        <p>
            proxyReceptorUrl：该地址是<code>proxyCallbackUrl</code>相对于代理端的一个地址，&nbsp;<code>Cas20ProxyReceivingTicketValidationFilter</code>将根据该地址来决定请求是否来自Cas Server的回调。
        </p>
    </li>
</ul>
<p>
    下面是一个<code>Cas30ProxyReceivingTicketValidationFilter</code>在代理端配置的示例
</p>

```java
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
    registration.addUrlPatterns(&quot;/*&quot;);
    Map&lt;String, String&gt; initParameters = new HashMap();
    initParameters.put(&quot;casServerUrlPrefix&quot;, CasConfig.CAS_SERVER_PATH);
    initParameters.put(&quot;serverName&quot;, CasConfig.SERVER_NAME);
    
    initParameters.put(&quot;proxyCallbackUrl&quot;, CasConfig.PROXY_CALLBACK_URL);
    initParameters.put(&quot;proxyReceptorUrl&quot;, &quot;/proxy/callback&quot;);
    
    // 是否对serviceUrl进行编码，默认true：设置false可以在302对URL跳转时取消显示;jsessionid=xxx的字符串
    // 观察CommonUtils.constructServiceUrl方法可以看到
    initParameters.put(&quot;encodeServiceUrl&quot;, &quot;false&quot;);
    
    registration.setInitParameters(initParameters);
    // 设定加载的顺序
    registration.setOrder(1);
    return registration;
}
```

<p>
    代理请求示例
</p>

```java
package com.tingfeng.controller;

import com.tingfeng.utils.HttpProxy;
import org.jasig.cas.client.authentication.AttributePrincipal;
import org.jasig.cas.client.util.AssertionHolder;
import org.springframework.http.HttpMethod;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.net.URLEncoder;
import java.security.Principal;
import java.util.Arrays;

/**
 * Cas代理回调处理
 */
@RestController
@RequestMapping(&quot;/proxy&quot;)
public class CasProxyController {

    @GetMapping(&quot;/users&quot;)
    public String proxyUsers(HttpServletRequest request, HttpServletResponse response) {

        String result = &quot;无结果&quot;;
        try {
            String serviceUrl = &quot;http://client2.com:8889/user/users&quot;;

            AttributePrincipal principal = (AttributePrincipal) request.getUserPrincipal();

            //1、获取到AttributePrincipal对象
//            AttributePrincipal principal = AssertionHolder.getAssertion().getPrincipal();
            if (principal == null) {
                return &quot;用户未登录&quot;;
            }

            //2、获取对应的(PT)proxy ticket
            String proxyTicket = principal.getProxyTicketFor(serviceUrl);
            if (proxyTicket == null) {
                return &quot;PGT 或 PT 不存在&quot;;
            }

            //3、请求被代理应用时将获取到的proxy ticket以参数ticket进行传递
            String url = serviceUrl + &quot;?ticket=&quot; + URLEncoder.encode(proxyTicket, &quot;UTF-8&quot;);
            result = HttpProxy.httpRequest(url, &quot;&quot;, HttpMethod.GET);

            System.out.println(&quot;result结果：&quot; + result);
        } catch (Exception e) {
            e.printStackTrace();
        }

        return result;
    }


    @GetMapping(&quot;/books&quot;)
    public String proxyBooks(HttpServletRequest request, HttpServletResponse response) {

        String result = &quot;无结果&quot;;
        try {
            String serviceUrl = &quot;http://client2.com:8889/book/books&quot;;

            //1、获取到AttributePrincipal对象
            AttributePrincipal principal = AssertionHolder.getAssertion().getPrincipal();
            if (principal == null) {
                return &quot;用户未登录&quot;;
            }

            //2、获取对应的(PT)proxy ticket
            String proxyTicket = principal.getProxyTicketFor(serviceUrl);
            if (proxyTicket == null) {
                return &quot;PGT 或 PT 不存在&quot;;
            }

            //3、请求被代理应用时将获取到的proxy ticket以参数ticket进行传递
            String url = serviceUrl + &quot;?ticket=&quot; + URLEncoder.encode(proxyTicket, &quot;UTF-8&quot;);
            result = HttpProxy.httpRequest(url, &quot;&quot;, HttpMethod.GET);

            System.out.println(&quot;result结果：&quot; + result);
        } catch (Exception e) {
            e.printStackTrace();
        }

        return result;
    }
}
```

<h4>
    3、被代理端配置
</h4>
<p>
    在被代理端<code>Cas30ProxyReceivingTicketValidationFilter</code>是扮演Ticket Validation Filter的角色，它可以验证正常通过Cas Server登录认证成功后返回的<code>ticket</code>，也可以认证来自其它代理端传递过来的<code>proxy ticket（PT）</code>，当然，最终的认证都是通过Cas Server来完成的。既然<code>Cas30ProxyReceivingTicketValidationFilter</code>在被代理端是作为Ticket Validation Filter来使用的，可以有的参数其都可以配置。在被代理端需要配置一个参数用以表示接受来自哪些应用的代理，这个参数可以是<code>acceptAnyProxy</code>，也可以是<code>allowedProxyChains</code>。
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            acceptAnyProxy：表示接受所有的，其对应的参数值是true或者false
        </p>
    </li>
    <li>
        <p>
            allowedProxyChains：指定具体接受哪些应用的代理，多个应用就写多行，<code>allowedProxyChains</code>的值对应的是代理端提供给Cas Server的回调地址，如果使用前文示例的代理端配置，我们就可以指定被代理端的<code>allowedProxyChains</code>为<code>https://elim:8043/app1/proxyCallback</code>，这样当app1作为代理端来访问该被代理端时就能通过验证，得到正确的响应。
        </p>
    </li>
</ul>
<p>
    下面是一个被代理端配置<code>Cas30ProxyReceivingTicketValidationFilter</code>的配置示例。 多了一个<code>acceptAnyProxy</code>参数而已。
</p>

```java
@Bean
public FilterRegistrationBean filterValidationRegistration() {
    FilterRegistrationBean registration = new FilterRegistrationBean();
    registration.setFilter(new Cas30ProxyReceivingTicketValidationFilter());
    // 设定匹配的路径
    registration.addUrlPatterns(&quot;/*&quot;);
    Map&lt;String, String&gt; initParameters = new HashMap();
    initParameters.put(&quot;casServerUrlPrefix&quot;, CasConfig.CAS_SERVER_PATH);
    initParameters.put(&quot;serverName&quot;, CasConfig.SERVER_NAME);
    initParameters.put(&quot;encodeServiceUrl&quot;, &quot;false&quot;);
    
    initParameters.put(&quot;acceptAnyProxy&quot;, &quot;true&quot;);   // 接收任何代理
    
    registration.setInitParameters(initParameters);
    // 设定加载的顺序
    registration.setOrder(1);
    return registration;
}
```

<h4>
    4、cas-server端配置
</h4>
<p>
    <code>proxyCallbackUrl</code>回调地址官方默认必须要配置一个<code>https</code>的协议，这也就意味着我们的线上项目，必须支持<code>https</code>才可以。而我们的线上项目，大多只支持<code>http</code>协议，这该怎么办呢？
</p>
<p>
    经过不懈的google和cas官网文档查询，并没有发现有相关文章介绍如何支持http协议。最后经过debug查询cas-server源码发现，最终cas是根据一个有关代理认证策略的正则有关系，默认不允许颁发<code>PGT</code>，于是就修改了json格式<code>service</code>文件服务中的策略。问题得以解决。（非常郁闷，为啥CAS默认都https了，怎么就不能好好地默认代理策略开放呢！）
</p>
<p>
    <span style="color: #FF0000;"><strong>cas代理认证取消HTTPS，支持HTTP方式</strong></span>
</p>
<p>
    默认的json服务策略中，不支持代理返回PGT，需要在自定义的<code>service</code>中增加<code>proxyPolicy</code>策略。在pattern中，设置协议的正则规则即可。
</p>

```
{
  &quot;@class&quot; : &quot;org.apereo.cas.services.RegexRegisteredService&quot;,
  &quot;serviceId&quot; : &quot;^(https|http|imaps)://.*&quot;,
  &quot;name&quot; : &quot;HTTPS and HTTP and IMAPS&quot;,
  &quot;id&quot; : 10000001,
  &quot;description&quot; : &quot;This service definition authorizes all application urls that support HTTPS and HTTP and IMAPS protocols.&quot;,
  &quot;evaluationOrder&quot; : 10000,
  &quot;attributeReleasePolicy&quot;: {
    &quot;@class&quot;: &quot;org.apereo.cas.services.ReturnAllAttributeReleasePolicy&quot;
  },
  &quot;proxyPolicy&quot;: {
    &quot;@class&quot;: &quot;org.apereo.cas.services.RegexMatchingRegisteredServiceProxyPolicy&quot;,
    &quot;pattern&quot;: &quot;^(https|http)?://.*&quot;
  }
}
```

<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524211135724303.png" alt="002.png"/>
</p>
<h5>
    4.1 cas代理使用HTTPS，支持HTTP方式
</h5>
<p>
    如果你认真的看源代码，会观察到cas-server的HttpBasedServiceCredentialsAuthenticationHandler类中authenticate方法，如下
</p>

```java
public HandlerResult authenticate(Credential credential) throws GeneralSecurityException {
    HttpBasedServiceCredential httpCredential = (HttpBasedServiceCredential)credential;
    if (!httpCredential.getService().getProxyPolicy().isAllowedProxyCallbackUrl(httpCredential.getCallbackUrl())) {
        LOGGER.warn(&quot;Proxy policy for service [{}] cannot authorize the requested callback url [{}].&quot;, httpCredential.getService().getServiceId(), httpCredential.getCallbackUrl());
        throw new FailedLoginException(httpCredential.getCallbackUrl() + &quot; cannot be authorized&quot;);
    } else {
        LOGGER.debug(&quot;Attempting to authenticate [{}]&quot;, httpCredential);
        URL callbackUrl = httpCredential.getCallbackUrl();
        if (!this.httpClient.isValidEndPoint(callbackUrl)) {
            throw new FailedLoginException(callbackUrl.toExternalForm() + &quot; sent an unacceptable response status code&quot;);
        } else {
            return new DefaultHandlerResult(this, httpCredential, this.principalFactory.createPrincipal(httpCredential.getId()));
        }
    }
}
```

<p>
    <code>getProxyPolicy（）</code>方法获取service的策略并根据<code>isAllowedProxyCallbackUrl</code>方法判断正则表达式是否允许使用https或http，那么直接设置正则就好了。将上面的<code>&quot;pattern&quot;: &quot;^http?://.*&quot;</code>&nbsp;修改为<code>&quot;pattern&quot;: &quot;^(https|http)?://.*&quot;</code>即可，我已经测试过没问题。
</p>
<p>
    使用https，你需要配置client支持https才行。配置很简单，查看我的github源码即可。 如果你不会配置，可能会遇到cas-server向客户端发送代理回调时出现<code>PKIX path building failed</code>等问题。查看下面的常见问题解决即可。
</p>
<h5>
    4.2 补充1：
</h5>
<p>
    在pom.xml文件中，加入如下配置，虽然对正确结果没有影响，只是方便Debug查看出现的验证方面问题。
</p>
<div>
    <pre>&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-validation&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
</div>
<h5>
    4.3 补充2:
</h5>
<p>
    另外看到官网给出的参数有关于http代理的，但是具体和代理认证有没有关系没得到答案，难道是取消cas服务端的https协议？测试过程中没有明星感知，就删除了，后面的就没再application.properties中配置，如有知道代表什么含义的，还请给我留言，感激不尽。<br style="box-sizing: border-box;"/>http-proxying：<a href="https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#http-proxying" rel="nofollow">https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#http-proxying</a>
</p>
<h3>
    五、我的源码
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record/tree/master/proxy-sso" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/tree/master/proxy-sso</a>
</p>
<h3>
    六、测试
</h3>
<p>
    client1 访问受限地址，先进行登录。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524226077612761.png" style=""/>
</p>
<p>
    访问代理的url时，直接返回给正确值。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524226077785383.png" style="white-space: normal;"/>
</p>
<p>
    一处登录，其他无需登录
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/14/201804201524226077967835.png" style=""/>
</p>
<h3>
    七、视频演示
</h3>
<p>
    视频地址：<a href="https://v.qq.com/x/page/y0614dn6mpr.html" target="_blank">https://v.qq.com/x/page/y0614dn6mpr.html</a>
</p>
<h3>
    八、参考文档
</h3>
<ul class=" list-paddingleft-2" style="width: 1150.4375px; white-space: normal;">
    <li>
        <p>
            CAS代理协议流程图：<a href="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/pdf/cas_proxy_protocol.pdf" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/pdf/cas_proxy_protocol.pdf</a>
        </p>
    </li>
    <li>
        <p>
            CAS协议3.0规范，参考：<a href="https://apereo.github.io/cas/5.2.x/protocol/CAS-Protocol-Specification.html" rel="nofollow">https://apereo.github.io/cas/5.2.x/protocol/CAS-Protocol-Specification.html</a>
        </p>
    </li>
    <li>
        <p>
            cas-client.jar 配置项参数，参考：<a href="https://github.com/apereo/java-cas-client">https://github.com/apereo/java-cas-client</a>
        </p>
    </li>
</ul>
<h3>
    九、总结
</h3>
<ul class=" list-paddingleft-2" style="width: 1150.4375px; white-space: normal;">
    <li>
        <p>
            不能一味的google，只有在实践中才能明白含义
        </p>
    </li>
    <li>
        <p>
            不能眼高手低，你以为看个图就明白了，其实里面遇到的各种问题真的会让你抓狂
        </p>
    </li>
    <li>
        <p>
            官网文档不一定是对的，该看源码就看源码，了解其中含义才明白配置参数表示什么意义
        </p>
    </li>
    <li>
        <p>
            凡事不要轻易下结论。先了解实现流程再写代码。
        </p>
    </li>
</ul>
<p>
    <br/>
</p>