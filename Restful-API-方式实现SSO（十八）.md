<p>
    假设有6个单独的子项目A、B、C、D、E、F，都有各自的客户端登录界面（6个），现在要实现SSO效果，所以加上了一个CAS-Server服务
</p>
<p >
    我想实现的效果是：登陆界面还是在客户端（不是在Server端增加主题登录界面）实现【同域名、不同域名】之间的SSO
</p>
<p>
    <strong>举例：</strong>
</p>
<p>
    &nbsp; 1、当我访问子项目 A 的受保护资源时，跳转到 A 的登录界面。（其他子项目同理）
</p>
<p>
    &nbsp; 2、子项目 A 登录界面输入用户名，密码实现 CAS登录成功。
</p>
<p>
    &nbsp; 3、当我访问任意子项目（B、C、D、E、F）的受保护资源时，用于 A 已经登录过了，所以可以直接访问
</p>
<p>
    &nbsp; 4、当我在任意子项目（B、C、D、E、F）登出时，全局实现登出效果。
</p>
<h2>
    一、系统架构
</h2>
<p>
    统一使用 SpringBoot+Meven，app1 和 app2 内容一致、client1 和 client2 内容一致
</p>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                文件名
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
                cas-app1
            </td>
            <td>
                http://app1.com:8181/fire
            </td>
            <td>
                客户端1（浏览器访问）[cas-client在此]
            </td>
        </tr>
        <tr>
            <td>
                cas-app2
            </td>
            <td>
                http://app2.com:8282/water
            </td>
            <td>
                客户端2（浏览器访问）[cas-client在此]
            </td>
        </tr>
        <tr>
            <td>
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
            <td>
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
                sso-server
            </td>
            <td>
                http://sso.server.com:8889/sso
            </td>
            <td>
                自定义SSO服务，管理单点登录的用户
            </td>
        </tr>
        <tr>
            <td>
                cas-server-rest
            </td>
            <td>
                http://cas.server.com:8484/cas
            </td>
            <td>
                CAS-Server
            </td>
        </tr>
    </tbody>
</table>
<p>
    本地hosts文件配置如下
</p>
<pre>127.0.0.1    cas.server.com
127.0.0.1    sso.server.com
127.0.0.1    app1.com
127.0.0.1    app2.com
127.0.0.1    client1.com
127.0.0.1    client2.com</pre>
<h4>
    架构图
</h4>
<p>
    其实我是将cas-server中的TGT管理，单独使用自定义的sso-server进行管理了。<br/>
</p>
<p>
    这种方式，个人感觉，比之前写的iframe方式要好很多。与不同建议和方案，请在底部留言 谢谢！。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524481316874446.png" alt="WX20180423-185833@2x.png"/>
</p>
<h4>
    操作流程
</h4>
<p>
    1、用户访问受限资源 <span style="color: #548DD4;">http://app1.com:8181/fire/books.html&nbsp;</span>
</p>
<p>
    2、由于未登录，跳转自定义的登录界面 <span style="color: #548DD4;">http://app1.com:8181/fire/login.html?service=http%3A%2F%2Fapp1.com%3A8181%2Ffire%2Fbooks.html</span>
</p>
<p>
    3、登录页面首先向 <span style="color: #548DD4;">sso-server</span> 发起 <span style="color: #548DD4;">jsonp</span> 的登录验证请求（提交<span style="color: #00B0F0;">sso-server</span>域名下的<span style="color: #00B0F0;">cookie</span>），根据&nbsp;<span style="color: #548DD4;">Cookie&nbsp;</span>判断是否登录过
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;未登录返回：<span style="color: #548DD4;">jQuery33109023589333109241_1524470965614({&quot;status&quot;:0,&quot;data&quot;:&quot;nothing&quot;})</span>
</p>
<p>
    &nbsp; &nbsp; 登录过返回：<span style="color: #548DD4;">jQuery33109023589333109241_1524470965614({&quot;status&quot;:1,&quot;data&quot;:&quot;http://app1.com:8181/fire/books.html?ticket=ST值&quot;})</span>
</p>
<p>
    <strong>（1）未登录</strong>
</p>
<p>
    4、未登录，渲染登录表单，用户进行<span style="color: #548DD4;">username、password、service </span>登录，登录地址提交到<span style="color: #548DD4;"> sso-server</span> 的 <span style="color: #548DD4;">login</span> 接口
</p>
<p>
    5、<span style="color: #548DD4;">login&nbsp;</span>接口通过账号密码调用 <span style="color: #548DD4;">cas-server </span>服务的 <span style="color: #548DD4;">v1/tickets</span> 接口，获取 <span style="color: #548DD4;">TGT</span>，然后根据用户名规则，将 <span style="color: #548DD4;">TGT</span> 保存到 <span style="color: #548DD4;">Cookie</span> 和 <span style="color: #548DD4;">Redis</span> 缓存中
</p>
<p>
    6、<span style="color: #548DD4;">login&nbsp;</span>接口通过&nbsp;<span style="color: #548DD4;">TGT&nbsp;</span>获取 <span style="color: #548DD4;">ST</span>，拼接成 <span style="color: #548DD4;">http://app1.com:8181/fire/books.html?ticket=ST值</span>，进行<span style="color: #548DD4;">redirect</span> 该字符串作为响应
</p>
<p>
    7、<span style="color: #548DD4;">http://app1.com:8181/fire/books.html?ticket=ST值&nbsp;&nbsp;</span>由 <span style="color: #548DD4;">app</span> 中的<span style="color: #548DD4;"> cas-client</span> 过滤器进行验证 <span style="color: #548DD4;">ST</span> 的正确性
</p>
<p>
    8、验证通过，建立成功的<span style="color: #548DD4;">SessionId</span>
</p>
<p>
    <strong>（2）已登录</strong>
</p>
<p>
    4、已登录，接收 <span style="color: #548DD4;">jsonp</span> 响应的值&nbsp;<span style="color: #548DD4;">http://app1.com:8181/fire/books.html?ticket=ST值</span>，并进行&nbsp;<span style="color: #548DD4;">JS</span> 的重定向
</p>
<p>
    5、<span style="color: #548DD4;">http://app1.com:8181/fire/books.html?ticket=ST值&nbsp;&nbsp;</span>由 <span style="color: #548DD4;">app</span> 中的 <span style="color: #548DD4;">cas-client </span>过滤器进行验证 <span style="color: #548DD4;">ST</span> 的正确性
</p>
<p>
    6、验证通过，建立成功的<span style="color: #548DD4;">SessionId</span>
</p>
<h2>
    二、实战
</h2>
<h3>
    1、cas-server 配置
</h3>
<h4>
    pom.xml 配置
</h4>
<p>
    如果需要使用rest的请求方式，就需要添加下面的依赖。
</p>
<pre class="prism-highlight prism-language-markup">&lt;!--开启cas server的rest支持--&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-rest&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h3>
    2、sso-server 配置
</h3>
<h4>
    pom.xml配置<br/>
</h4>
<p>
    一些常规依赖，主要是redis<br/>
</p>
<pre class="prism-highlight prism-language-markup">&lt;!--HttpClient--&gt;
&lt;dependency&gt;
   &lt;groupId&gt;org.apache.httpcomponents&lt;/groupId&gt;
   &lt;artifactId&gt;httpclient&lt;/artifactId&gt;
   &lt;version&gt;4.5.3&lt;/version&gt;
&lt;/dependency&gt;

&lt;!--Gson--&gt;
&lt;dependency&gt;
   &lt;groupId&gt;com.google.code.gson&lt;/groupId&gt;
   &lt;artifactId&gt;gson&lt;/artifactId&gt;
   &lt;version&gt;2.8.2&lt;/version&gt;
&lt;/dependency&gt;

&lt;!--redis--&gt;
&lt;dependency&gt;
   &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
   &lt;artifactId&gt;spring-boot-starter-data-redis&lt;/artifactId&gt;
&lt;/dependency&gt;</pre>
<h4>
    CasConfig.java
</h4>

```java
package com.tingfeng.config;

public class CasConfig {

    /**
     * CAS登录地址的token
     */
    public static String GET_TOKEN_URL = &quot;https://cas.server.com:8443/cas/v1/tickets&quot;;

    /**
     * 设置Cookie的有效时长（1小时）
     */
    public static int COOKIE_VALID_TIME = 1 * 60 * 60;

    /*
     * 设置Cookie的有效时长（1小时）
     */
    public static String COOKIE_NAME = &quot;UToken&quot;;


}
```

<h4>
    UserController.java
</h4>

```java
package com.tingfeng.controller;

import com.google.gson.Gson;
import com.tingfeng.config.CasConfig;
import com.tingfeng.server.TgtServer;
import com.tingfeng.utils.CasServerUtil;
import com.tingfeng.viewmodel.res.UserCheckResponse;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@Controller
@RequestMapping(&quot;/user&quot;)
public class UserController {

    @Autowired
    private TgtServer tgtServer;

    /**
     * CAS 登录授权
     */
    @PostMapping(&quot;/login&quot;)
    public Object login(HttpServletRequest request, HttpServletResponse response) throws Exception {

        String username = request.getParameter(&quot;username&quot;);
        String password = request.getParameter(&quot;password&quot;);
        String service = request.getParameter(&quot;service&quot;);

        System.out.println(&quot;username：&quot; + username + &quot;，password：&quot; + password + &quot;，service：&quot; + service);

        // 1、获取 TGT
        String tgt = CasServerUtil.getTGT(username, password);
        System.out.println(&quot;TGT：&quot; + tgt);

        // 2、获取 ST
        String st = CasServerUtil.getST(tgt, service);
        System.out.println(&quot;ST：&quot; + st);

        if (tgt == null || st==null){
            return new ResponseEntity(&quot;用户名或密码错误。&quot;, HttpStatus.BAD_REQUEST);
        }

        // 3、设置cookie（1小时）
        Cookie cookie = new Cookie(CasConfig.COOKIE_NAME, username + &quot;@&quot; + tgt);
        cookie.setMaxAge(CasConfig.COOKIE_VALID_TIME);             // Cookie有效时间
        cookie.setPath(&quot;/&quot;);                       // Cookie有效路径
        cookie.setHttpOnly(true);                  // 只允许服务器获取cookie
        response.addCookie(cookie);

        // 4、将当前用户的TGT信息存储在Redis上
        tgtServer.setTGT(username, tgt, CasConfig.COOKIE_VALID_TIME);

        // 5、302重定向最后授权
        String redirectUrl = service + &quot;?ticket=&quot; + st;
        System.out.println(&quot;redirectUrl:&quot; + redirectUrl);

        return &quot;redirect:&quot; + redirectUrl;
    }

    /**
     * 检查用户是否登录过
     */
    @RequestMapping(&quot;/check&quot;)
    @ResponseBody
    public String checkLoginUser(HttpServletRequest request) throws Exception {

        String service = request.getParameter(&quot;service&quot;);
        String callback = request.getParameter(&quot;callback&quot;);
        Cookie[] cookies = request.getCookies();
        String username = null;
        String tgt = null;

        UserCheckResponse result = new UserCheckResponse();

        if (cookies != null) {
            System.out.println(new Gson().toJson(cookies));

            for (Cookie cookie : request.getCookies()) {
                if (cookie.getName().equals(CasConfig.COOKIE_NAME)) {
                    username = cookie.getValue().split(&quot;@&quot;)[0];
                    tgt = cookie.getValue().split(&quot;@&quot;)[1];
                    break;
                }
            }

            if (username != null) {
                // 获取Redis值
                String value = tgtServer.getTGT(username);
                System.out.println(&quot;Redis value：&quot; + value);

                // 匹配Redis中的TGT与Cookie中的TGT是否相等
                if (tgt.equals(value)) {

                    // 获取 ST
                    String st = CasServerUtil.getST(tgt, service);
                    System.out.println(&quot;ST：&quot; + st);

                    result.setStatus(1);
                    result.setData(service + &quot;?ticket=&quot; + st);
                }
            }
        }

        System.out.println(&quot;callback：&quot; + callback);
        String tmp = callback + &quot;(&quot; + new Gson().toJson(result) + &quot;)&quot;;
        System.out.println(&quot;result：&quot; + tmp);

        return tmp;
    }

    /**
     * 因为TGT在SSO服务端维护，并不在CAS-Server，所以只需要想办法把redis中匹配的tgt信息删除即可。
     */
    @GetMapping(&quot;/logout&quot;)
    @ResponseBody
    public String logout(HttpServletRequest request) {
        String callback = request.getParameter(&quot;callback&quot;);
        Cookie[] cookies = request.getCookies();
        String username = null;
        String tgt = null;

        if (cookies != null) {
            System.out.println(new Gson().toJson(cookies));

            for (Cookie cookie : request.getCookies()) {
                if (cookie.getName().equals(CasConfig.COOKIE_NAME)) {
                    username = cookie.getValue().split(&quot;@&quot;)[0];
                    tgt = cookie.getValue().split(&quot;@&quot;)[1];
                    break;
                }
            }

            if (username != null) {
                // 获取Redis值
                String value = tgtServer.getTGT(username);
                System.out.println(&quot;Redis value：&quot; + value);

                // 匹配Redis中的TGT与Cookie中的TGT是否相等
                if (tgt.equals(value)) {
                    // 删除TGT
                    tgtServer.delTGT(username);
                }
            }
        }

        System.out.println(&quot;callback：&quot; + callback);
        String tmp = callback + &quot;({&#39;code&#39;:&#39;0&#39;,&#39;msg&#39;:&#39;登出成功&#39;})&quot;;
        System.out.println(&quot;result：&quot; + tmp);

        return null;
    }

}
```

<h4>
    TgtServer.java
</h4>

```java
package com.tingfeng.server;

import org.apache.commons.lang3.StringUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ValueOperations;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

/**
 * 通过 Redis 存储/获取/删除 TGT 数据
 */
@Component
public class TgtServer {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    /**
     * 设置用户TGT到Redis
     *
     * @param username
     * @param tgt
     * @param time
     * @return
     */
    public void setTGT(String username, String tgt, long time) {
        ValueOperations&lt;String, String&gt; operations = stringRedisTemplate.opsForValue();
        String value = operations.get(username);
        if (StringUtils.isNotBlank(value)) {
            System.out.println(&quot;用户：&quot; + username + &quot; 缓存中旧值：&quot; + value + &quot; 替换为新值：&quot; + tgt);
        }
        operations.set(username, tgt, time, TimeUnit.SECONDS);
    }

    /**
     * 获取 TGT
     *
     * @param username
     * @return
     */
    public String getTGT(String username) {
        ValueOperations&lt;String, String&gt; operations = stringRedisTemplate.opsForValue();
        String value = operations.get(username);
        if (StringUtils.isNotBlank(value)) {
            return value;
        }
        return null;
    }

    /**
     * 删除 TGT
     *
     * @param username
     * @return
     */
    public void delTGT(String username) {
        stringRedisTemplate.delete(username);
    }

}
```

<h4>
    CasServerUtil.java
</h4>
<p>
    更详细，见github源码
</p>

```java
package com.tingfeng.utils;

import com.tingfeng.config.CasConfig;
import org.apache.http.Header;
import org.apache.http.HttpResponse;
import org.apache.http.NameValuePair;
import org.apache.http.client.CookieStore;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.conn.socket.LayeredConnectionSocketFactory;
import org.apache.http.conn.ssl.SSLConnectionSocketFactory;
import org.apache.http.impl.client.BasicCookieStore;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.message.BasicNameValuePair;

import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManager;
import javax.net.ssl.X509TrustManager;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.security.cert.X509Certificate;
import java.util.ArrayList;
import java.util.List;

/**
 * CAS - Server通信服务
 */
public class CasServerUtil {

    public static void main(String[] args) {
        try {
//            String tgt = getTGT(&quot;tingfeng&quot;, &quot;tingfeng&quot;);
//            System.out.println(&quot;TGT：&quot; + tgt);
//
//            String service = &quot;http://app1.com:8181/fire/users.html&quot;;
//            String st = getST(tgt, service);
//            System.out.println(&quot;ST：&quot; + st);
//
//            System.out.println(service + &quot;?ticket=&quot; + st);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * 获取TGT
     */
    public static String getTGT(String username, String password) {
        try{
            CookieStore httpCookieStore = new BasicCookieStore();
            CloseableHttpClient client = HttpClients.createDefault();

            HttpPost httpPost = new HttpPost(CasConfig.GET_TOKEN_URL);
            List&lt;NameValuePair&gt; params = new ArrayList&lt;NameValuePair&gt;();
            params.add(new BasicNameValuePair(&quot;username&quot;, username));
            params.add(new BasicNameValuePair(&quot;password&quot;, password));
            httpPost.setEntity(new UrlEncodedFormEntity(params));
            HttpResponse response = client.execute(httpPost);

            Header headerLocation = response.getFirstHeader(&quot;Location&quot;);
            String location = headerLocation == null ? null : headerLocation.getValue();

            System.out.println(&quot;Location：&quot; + location);

            if (location != null) {
                return location.substring(location.lastIndexOf(&quot;/&quot;) + 1);
            }
        }catch (Exception e){
            e.printStackTrace();
        }
        return null;
    }

    /**
     * 获取ST
     */
    public static String getST(String TGT, String service){
        try {
            CloseableHttpClient client = HttpClients.createDefault();

            HttpPost httpPost = new HttpPost(CasConfig.GET_TOKEN_URL + &quot;/&quot; + TGT);
            List&lt;NameValuePair&gt; params = new ArrayList&lt;NameValuePair&gt;();
            params.add(new BasicNameValuePair(&quot;service&quot;, service));
            httpPost.setEntity(new UrlEncodedFormEntity(params));
            HttpResponse response = client.execute(httpPost);

            String st = readResponse(response);
            return st == null ? null : (st == &quot;&quot; ? null : st);
        }catch (Exception e){
            e.printStackTrace();
        }
        return null;
    }

    /**
     * 读取 response body 内容为字符串
     *
     * @param response
     * @return
     * @throws IOException
     */
    private static String readResponse(HttpResponse response) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(response.getEntity().getContent()));
        String result = new String();
        String line;
        while ((line = in.readLine()) != null) {
            result += line;
        }
        return result;
    }

}
```

<h3>
    3、cas-app 和 cas-client 配置
</h3>
<p>
    cas-app与cas-client配置与之前写的文章大致相同，
</p>
<p>
    cas-app 主要负责前端页面
</p>
<p>
    cas-client 主要提供接口api。
</p>
<p>
    主要改动了一下login.html登录页面。
</p>

```html
&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;en&quot;&gt;
&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;title&gt;App1 登录界面&lt;/title&gt;
&lt;/head&gt;

&lt;script src=&quot;https://cdn.bootcss.com/jquery/3.3.1/jquery.min.js&quot;&gt;&lt;/script&gt;
&lt;script src=&quot;assets/js/common.js&quot;&gt;&lt;/script&gt;
&lt;script&gt;
$(document).ready(function() {
    var service = GetQueryString(&quot;service&quot;);
    // 如果为空，表示直接进入登录页面
    if (service == null) {
        service = &quot;http://app1.com:8181/fire/index.html&quot;;
    }
    console.info(&quot;service：&quot; + service);
    $(&quot;#service&quot;).val(service); // 受访受限url的地址
    // 新进行判断用户是否登录过
    $.ajax({
        method: &quot;GET&quot;,
        url: &quot;http://sso.server.com:9000/sso/user/check&quot;,
        data: {
            &#39;service&#39;: service
        },
        xhrFields: {
            withCredentials: true
        },
        crossDomain: true,
        dataType: &quot;jsonp&quot;,
        jsonp: &quot;callback&quot;,
        // cache: false,
        success: function(result) {
            console.info(&quot;请求成功&quot;);
            console.info(result);
            if (result.status == 1) {
                // 设置 302 重定向跳转
                window.location.href = result.data;
            } else {
                // 显示登录页面
                $(&quot;#loginDiv&quot;).show(&quot;slow&quot;);
            }
        },
        error: function(data) {
            console.info(&quot;请求失败&quot;);
            $(&quot;#loginDiv&quot;).show(&quot;slow&quot;);
        }
    });
});
&lt;/script&gt;
&lt;body&gt;

&lt;h2&gt;App1 用户登录&lt;/h2&gt;

&lt;div id=&quot;loginDiv&quot; style=&quot;display: none&quot;&gt;
    &lt;form action=&quot;http://sso.server.com:9000/sso/user/login&quot; method=&quot;post&quot;&gt;
        &lt;table&gt;
            &lt;tr&gt;
                &lt;td&gt;用户名:&lt;/td&gt;
                &lt;td&gt;&lt;input id=&quot;username&quot; name=&quot;username&quot; type=&quot;text&quot; &gt;&lt;/td&gt;
            &lt;/tr&gt;
            &lt;tr&gt;
                &lt;td&gt;密 码:&lt;/td&gt;
                &lt;td&gt;&lt;input id=&quot;password&quot; name=&quot;password&quot; type=&quot;password&quot;&gt;&lt;/td&gt;
            &lt;/tr&gt;
            &lt;tr&gt;
                &lt;td&gt;
                    &lt;input type=&quot;hidden&quot; name=&quot;service&quot; id=&quot;service&quot; value=&quot;&quot;&gt;
                    &lt;input type=&quot;submit&quot; value=&quot;登录&quot;&gt;
                &lt;/td&gt;
                &lt;td&gt;&lt;input type=&quot;reset&quot;&gt;&lt;/td&gt;
            &lt;/tr&gt;
        &lt;/table&gt;
    &lt;/form&gt;
&lt;/div&gt;

&lt;/body&gt;
&lt;/html&gt;
```

<h2>
    三、测试效果
</h2>
<p>
    访问，跳转自定义登录页面。check首先进行验证。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484611209328.png" alt="WX20180423-162406@2x.png"/>
</p>
<p>
    登录成功，302进行st验证。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484667103415.png" alt="WX20180423-162607@2x.png"/>
</p>
<p>
    验证成功，生成sessionid
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484734106312.png" alt="WX20180423-162648@2x.png"/>
</p>
<p>
    并且生成sso-server域名下的cookie缓存
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484772718274.png" alt="WX20180423-170428@2x.png"/>
</p>
<p>
    观察redis中是否有存储TGT值
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484849446234.png" alt="WX20180423-170511@2x.png"/>
</p>
<p>
    app2登录时，发送jsonp请求，自动携带sso-server域下的cooke，完整校验和重定向操作。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/18/201804231524484907178461.png" alt="WX20180423-164324@2x.png"/>
</p>
<h4>
    特别说明
</h4>
<p>
    比较推荐在生产环境，将存储Redis的规则进行修改，比如根据用户请求的浏览器信息、ip地址、uuid、账号信息等，进行md5加密，生成短密码值当作key，而不是我这里直接使用的username作为key。<br/>
</p>
<p>
    从cookie中获取之后再进行解密完成流程即可。
</p>
<h4>
    我的源码
</h4>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h4>
    视频效果演示
</h4>
<p>
    视频地址：<a href="https://v.qq.com/x/page/w0614c07580.html" target="_blank" textvalue="https://v.qq.com/x/page/w0614c07580.html">https://v.qq.com/x/page/w0614c07580.html</a>
</p>
<p>
    <br/>
</p>