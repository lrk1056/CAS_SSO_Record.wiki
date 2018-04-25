<p>
    默认情况下，cas是将票据信息存储到内存中，我们可以将票据存储到redis服务器中，cas采用的spring data redis 来控制redis
</p>
<p>
    将票据存储到redis需要两个步骤：
</p>
<ol class=" list-paddingleft-2" style="list-style-type: decimal;">
    <li>
        <p>
            配置cas关于redis的依赖,
        </p>
    </li>
    <li>
        <p>
            配置application.properties，添加redis的配置信息。
        </p>
    </li>
</ol>
<p>
    有关redis的安装配置，请参考底部教程参考链接。
</p>
<h3>
    pom.xml 配置
</h3>
<pre class="prism-highlight prism-language-markup">&lt;!--redis支持，将票据存在redis，默认是内存中--&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-redis-ticket-registry&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h3>
    application.properties 部分配置
</h3>

```java
##
# CAS Authentication Credentials
#
cas.authn.accept.users=tingfeng::tingfeng

#取消x-frame-options为deny限制，允许外部项目使用iframe嵌入cas-server登录页面
cas.httpWebRequest.header.xframe=false

##
# 开启json服务注册
#
cas.serviceRegistry.initFromJson=true

##
# 登出后允许跳转到指定页面
#
cas.logout.followServiceRedirects=true
        
# ST、PT 票据（生命周期）
cas.ticket.st.timeToKillInSeconds=20
cas.ticket.pt.timeToKillInSeconds=20

# 表示不对TGC进行加密，默认是true，TGC其实就是TGT经过JWT加密后的值而已（浏览器debug可见）
#cas.tgc.crypto.enabled=false

##
# redis配置，将ticket票据存在redis中，默认在内存里
#
cas.ticket.registry.redis.host=127.0.0.1
cas.ticket.registry.redis.database=1
cas.ticket.registry.redis.port=6379
# cas.ticket.registry.redis.password=tingfengg
cas.ticket.registry.redis.timeout=2000
cas.ticket.registry.redis.useSsl=false
#不设置redis线程池
cas.ticket.registry.redis.usePool=false
```

<p>
    如果需要redis密码访问，查看redis.config中密码的设置
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/16/201804211524294126170727.png" alt="WX20180421-150044@2x.png"/>
</p>
<h3>
    测试
</h3>
<p>
    我们先通过网站登录，然后手动清空缓存
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/16/201804211524293849121385.png" alt="WX20180421-144910@2x.png"/>
</p>
<p>
    默认生成的TGC是加密的，如果不需要加密，配置增加参数：<code>cas.tgc.crypto.enabled=false</code>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/16/201804211524294228169200.png" alt="WX20180421-144317@2x.png"/>
</p>
<p>
    查看redis数据。key的格式为：<code>CAS_TIVKET: TGT值</code>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/16/201804211524294246392691.png" alt="WX20180421-144429@2x.png"/>
</p>
<h3>
    参考文章
</h3>
<p>
    windows下redis的安装使用教程 ：<a href="http://www.ibloger.net/article/1120.html" target="_blank" textvalue="http://www.ibloger.net/article/1120.html">http://www.ibloger.net/article/1120.html</a>
</p>
<p>
    MacOS 系统安装 Redis：<a href="http://www.ibloger.net/article/3132.html" target="_blank">http://www.ibloger.net/article/3132.html</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Redis-Ticket-Registry.html" target="_blank">https://apereo.github.io/cas/5.2.x/installation/Redis-Ticket-Registry.html</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#redis-ticket-regisry" target="_blank">https://apereo.github.io/cas/5.2.x/installation/Configuration-Properties.html#redis-ticket-regisry</a>
</p>
<p>
    <br/>
</p>