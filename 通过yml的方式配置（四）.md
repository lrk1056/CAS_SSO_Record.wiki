<p>
    cas5.2版本是基于springboot的，一般情况下，我们是使用的 application.properties 配置文件，但是有一天，有人说我希望使用application.yml 的文件，不喜欢用properties这种方式，其实也是可以实现的，我采取的策略是，先放置一个空的application.properties文件在工程目录中，然后正常配置application.yml文件。
</p>
<p>
    观察war包内容发现，其实Cas官方也是用的同样的方法，只不过cas是默认使用application.properties，把application.yml文件设置为了空内容
</p>
<h3>
    一、配置cas
</h3>
<p>
    主要是通过让application.properties空文件，替换掉默认war包的配置，然后读取完application.properties后，再读取yml文件，这样就完美的解决了通过yml启动cas了。&nbsp;
</p>
<h4>
    1、配置application.properties
</h4>
<p>
    用一个空的目录，来替换掉war包目录下的默认配置
</p>
<pre class="prism-highlight prism-language-markdown">##
# CAS Server Context Configuration
#</pre>
<h4>
    2、配置application.yml
</h4>
<p>
    推荐大家去直接使用工具将properites相互转化，自己动手写太慢了。&nbsp;
</p>
<p>
    properties转化为yml的网站：<a href="https://www.bejson.com/devtools/properties2yaml/" target="_blank">https://www.bejson.com/devtools/properties2yaml/</a>&nbsp; 或者&nbsp;<a href="http://www.toyaml.com" target="_blank">http://www.toyaml.com</a>
</p>

```
##
# CAS Cloud Bus Configuration
#
spring:
  cloud:
    bus:
      enabled: false
##
# CAS AspectJ 配置
#
  aop:
    proxy-target-class: true
    auto: true
  http:
    encoding:
      charset: UTF-8
      force: true
      enabled: true
##
# CAS Thymeleaf View 配置
#
  thymeleaf:
    mode: HTML
    cache: true
    encoding: UTF-8
##
# CAS Server Context 配置
#
server:
  connection-timeout: 20000
  context-path: /cas
  tomcat:
    basedir: build/tomcat
    remote-ip-header: X-FORWARDED-FOR
    uri-encoding: UTF-8
    protocol-header: X-Forwarded-Proto
    protocol-header-https-value: https
    port-header: X-Forwarded-Port
    max-threads: 10
    max-http-post-size: 2097152
    accesslog:
      pattern: &#39;%t %a \%r\ %s (%D ms)&#39;
      suffix: .log
      enabled: true
  port: 8443
  max-http-header-size: 2097152
##
# CAS Web Application Session 配置
#
  session:
    tracking-modes: COOKIE
    cookie:
      http-only: true
    timeout: 300
  context-parameters:
    isLog4jAutoInitializationDisabled: true
  compression:
    mime-types: application/javascript,application/json,application/xml,text/html,text/xml,text/plain
    enabled: true
  error:
    include-stacktrace: ALWAYS
##
# 证书配置
#
  ssl:
    key-password: changeit
    key-store: file:/etc/cas/thekeystore
    key-store-password: changeit
  use-forward-headers: true
security:
  basic:
    path: /cas/status/**
    authorize-mode: role
    enabled: false
endpoints:
  restart:
    enabled: false
  sensitive: true
  shutdown:
    enabled: false
  enabled: false
##
# CAS 身份验证凭证
#
cas:
  authn:
    accept:
      users: tingfeng::tingfeng
management:
  security:
    sessions: if_required
    roles: ACTUATOR,ADMIN
    enabled: true
  context-path: /status
  add-application-context-header: false
```

<h3>
    二、启动服务测试
</h3>
<pre>#直接启动，不debug了
build.cmd run</pre>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/4/201804161523878445160379.png" alt="WX20180416-192448@2x.png"/>
</p>
<p>
    登录成功页面
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/4/201804161523865760201398.png" style=""/>
</p>
<h3 style="white-space: normal;">
    三、源码下载
</h3>
<p style="white-space: normal;">
    源码地址：<a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3>
    四、常见问题
</h3>
<h4>
    yml文件报错
</h4>
<p>
    报错的原因是%是特殊符号，表示是命令，需要加上单引号，表示是字符串&nbsp;
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/4/201804161523883643160471.png" alt="20180416205449_54447.png"/>
</p>
<p>
    加上单引号后，就不抱错了。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/4/201804161523883654189851.png" alt="20180205164524057.png"/>
</p>