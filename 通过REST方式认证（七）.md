<p>
    玩过了JDBC方式认证CAS用户，那么接下来是一是Rest方式进行用户认证。
</p>
<h4>
    什么是Rest认证？&nbsp;
</h4>
<p>
    通过数据接口对用户进行认证
</p>
<h4>
    cas又是怎么做的？&nbsp;
</h4>
<p>
    通过请求接口，返回固定格式，进行对密码匹配，判断用户是否合法&nbsp;
</p>
<h4>
    什么场景下用rest认证？
</h4>
<p>
    用户数据存在远端、不允许cas直接访问数据库、cas不希望你知道帐号数据的表结构
</p>
<h3>
    一、准备工作
</h3>
<p>
    数据库沿用上一篇jdbc文章中的sql脚本
</p>
<table>
    <tbody>
        <tr class="firstRow">
            <td>
                项目名
            </td>
            <td>
                访问地址
            </td>
            <td>
                说明
            </td>
        </tr>
        <tr>
            <td>
                cas-overlay-template-master<sub>（springboot+meven）</sub>
            </td>
            <td>
                https://cas.server.com:8443/cas
            </td>
            <td>
                Cas服务器
            </td>
        </tr>
        <tr>
            <td>
                cas_db<sub>（springboot+Gradle）</sub>
            </td>
            <td>
                https://localhost:8080/cas_db
            </td>
            <td>
                Cas客户端，提供用户登录授权验证api接口
            </td>
        </tr>
    </tbody>
</table>
<h3>
    二、Cas 服务配置
</h3>
<h4>
    1、pom.xml 配置
</h4>
<p>
    由于Rest方式并不需要直接通过JDBC链接数据库，所以在上一节文章中介绍的JDBC和mysql驱动依赖项就可以删掉了，保留一个就可以了
</p>
<pre class="prism-highlight prism-language-markup">&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-rest-authentication&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h4>
    2、application.properties配置<br/>
</h4>
<p>
    同样的，把上一篇文章介绍的jdbc配置可以删掉了，配置如下即可
</p>

```
##
# CAS Authentication Credentials
#
# cas.authn.accept.users=tingfeng::tingfeng
        
##
# REST 认证开始, 请求远程调用接口
#
cas.authn.rest.uri=http://localhost:8080/cas_db/user/login
cas.authn.rest.passwordEncoder.type=DEFAULT
cas.authn.rest.passwordEncoder.characterEncoding=UTF-8
cas.authn.rest.passwordEncoder.encodingAlgorithm=MD5
```

<h4>
    3、流程介绍
</h4>
<p>
    当用户点击登录后，cas会发送<span style="color: #FF0000;"><strong>post请求</strong></span>到&nbsp;<code>http://localhost:8080/cas_db/login&nbsp;</code>并且把用户信息以”<code>用户名:密码</code>”进行<code>Base64</code>编码放在<code>authorization</code><strong><span style="color: #FF0000;">请求头</span></strong>中
</p>
<p>
    若输入用户名密码为：<code>admin/123</code>；那么请求头包括：<code>authorization=Basic Base64(admin+MD5(123))</code>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/7/201804181524019874176160.png" alt="WX20180417-175848@2x.png"/>
</p>
<p>
    那么发送后客户端必须响应一下数据，cas明确规定如下：
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            cas 服务端会通过<span style="color: #FF0000;">post请求</span>，并且把用户信息以<span style="color: #FF0000;">”用户名:密码”进行Base64编码放在authorization请求头</span>中
        </p>
    </li>
    <li>
        <p>
            200状态码：并且格式为<code>{“@class”:”org.apereo.cas.authentication.principal.SimplePrincipal”,”id”:”casuser”,”attributes”:{}}</code>是成功的；
        </p>
    </li>
    <li>
        <p>
            403状态码：用户不可用；
        </p>
    </li>
    <li>
        <p>
            404状态码：账号不存在；
        </p>
    </li>
    <li>
        <p>
            423状态码：账户被锁定；
        </p>
    </li>
    <li>
        <p>
            428状态码：过期；
        </p>
    </li>
    <li>
        <p>
            其他登录失败
        </p>
    </li>
</ul>
<h3>
    三、cas_db客户端介绍
</h3>
<p>
    使用SpringBoot+Gradle+MyBatis构建
</p>
<h4>
    SysUser.java
</h4>

```java
package com.tingfeng.domain;

import com.fasterxml.jackson.annotation.JsonIgnore;
import com.fasterxml.jackson.annotation.JsonProperty;

import javax.validation.constraints.NotNull;
import java.util.HashMap;
import java.util.Map;


/**
 * 机能概要:用于传递给CAS服务器验证数据
 */
public class SysUser {

    @JsonProperty(&quot;id&quot;)
    private String id;

    @NotNull
    private String username;

    @JsonProperty(&quot;@class&quot;)
    //需要返回实现org.apereo.cas.authentication.principal.Principal的类名接口
    private String clazz = &quot;org.apereo.cas.authentication.principal.SimplePrincipal&quot;;

    @JsonProperty(&quot;attributes&quot;)
    private Map&lt;String, Object&gt; attributes = new HashMap&lt;&gt;();

    @JsonIgnore
    private String password;

    @JsonIgnore
    //用户是否不可用
    private boolean disabled = false;

    @JsonIgnore
    //用户是否过期
    private boolean expired = false;

    @JsonIgnore
    //是否锁定
    private boolean locked = false;

    /** 省略getter和setter 自行补充**/
}
```

<h4 style="white-space: normal;">
    SysUserMapper.java
</h4>

```java
package com.tingfeng.mapper;

import com.tingfeng.domain.SysUser;
import org.apache.ibatis.annotations.Select;

public interface SysUserMapper {

    @Select(&quot;select * from sys_user where username=#{username}&quot;)
    SysUser getSysUser(String username);

}
```

<h4 style="white-space: normal;">
    SysUserController.java
</h4>

```java
package com.tingfeng.controller;

import com.tingfeng.domain.SysUser;
import com.tingfeng.mapper.SysUserMapper;
import org.apache.log4j.LogManager;
import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.util.Base64Utils;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;

import java.io.UnsupportedEncodingException;


@RestController
@RequestMapping(&quot;/user&quot;)
public class SysUserController {
    private Logger logger = LogManager.getLogger(SysUserController.class);

    @Autowired
    private SysUserMapper sysUserMapper;

    @PostMapping(&quot;/login&quot;)
    public Object login(@RequestHeader HttpHeaders httpHeaders) {
        logger.info(&quot;Rest api login.&quot;);
        logger.debug(&quot;request headers: &quot; + httpHeaders);
        SysUser user = null;
        try {
            UserTemp userTemp = obtainUserFormHeader(httpHeaders);

            //当没有 传递 参数的情况
            if(userTemp == null){
                return new ResponseEntity&lt;SysUser&gt;(HttpStatus.NOT_FOUND);
            }

            //尝试查找用户库是否存在
            user = sysUserMapper.getSysUser(userTemp.username);
            if (user != null) {
                if (!user.getPassword().equals(userTemp.password)) {
                    //密码不匹配
                    return new ResponseEntity(HttpStatus.BAD_REQUEST);
                }
                if (user.isDisabled()) {
                    //禁用 403
                    return new ResponseEntity(HttpStatus.FORBIDDEN);
                }
                if (user.isLocked()) {
                    //锁定 423
                    return new ResponseEntity(HttpStatus.LOCKED);
                }
                if (user.isExpired()) {
                    //过期 428
                    return new ResponseEntity(HttpStatus.PRECONDITION_REQUIRED);
                }
            } else {
                //不存在 404
                return new ResponseEntity(HttpStatus.NOT_FOUND);
            }
        } catch (UnsupportedEncodingException e) {
            logger.error(&quot;&quot;, e);
            new ResponseEntity(HttpStatus.BAD_REQUEST);
        }
        logger.info(&quot;[{&quot; + user.getUsername() + &quot;}] login is ok&quot;);
        //成功返回json
        return user;
    }


    /**
     * 根据请求头获取用户名及密码
     *
     * @param httpHeaders
     * @return
     * @throws UnsupportedEncodingException
     */
    private UserTemp obtainUserFormHeader(HttpHeaders httpHeaders) throws UnsupportedEncodingException {
        /**
         *
         * This allows the CAS server to reach to a remote REST endpoint via a POST for verification of credentials.
         * Credentials are passed via an Authorization header whose value is Basic XYZ where XYZ is a Base64 encoded version of the credentials.
         */
        //根据官方文档，当请求过来时，会通过把用户信息放在请求头authorization中，并且通过Basic认证方式加密
        String authorization = httpHeaders.getFirst(&quot;authorization&quot;);//将得到 Basic Base64(用户名:密码)
        if(StringUtils.isEmpty(authorization)){
            return null;
        }
        String baseCredentials = authorization.split(&quot; &quot;)[1];
        String usernamePassword = new String(Base64Utils.decodeFromString(baseCredentials), &quot;UTF-8&quot;);//用户名:密码
        logger.debug(&quot;login user: &quot; + usernamePassword);
        String credentials[] = usernamePassword.split(&quot;:&quot;);
        return new UserTemp(credentials[0], credentials[1]);
    }


    /**
     * 解析请求过来的用户
     */
    private class UserTemp {
        private String username;
        private String password;

        public UserTemp(String username, String password) {
            this.username = username;
            this.password = password;
        }
    }

}
```

<h3>
    四、测试
</h3>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/7/201804181524023427193291.gif" alt="Untitled.gif"/>
</p>
<h3>
    五、源码下载
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank" textvalue="https://github.com/X-rapido/CAS_SSO_Record">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3>
    六、参看文档
</h3>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Rest-Authentication.html" target="_blank" textvalue="https://apereo.github.io/cas/5.2.x/installation/Rest-Authentication.html">https://apereo.github.io/cas/5.2.x/installation/Rest-Authentication.html</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#rest-authentication" target="_blank" textvalue="https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#rest-authentication" style="white-space: normal;">https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#rest-authentication</a>
</p>
<p>
    <a href="https://blog.csdn.net/u010475041/article/details/77972605" target="_blank" textvalue="https://blog.csdn.net/u010475041/article/details/77972605">https://blog.csdn.net/u010475041/article/details/77972605</a>
</p>