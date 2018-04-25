<blockquote>
    <p>
        在单点登录系统中，少不了修改密码、忘记密码、重置密码、找回密码的功能，哪怕这个过程不是sso来胜任，肯定有一个模块甚至一个系统来做这个密码管理功能，但刚刚好cas自带了这个密码管理功能，非常简单也很好理解
    </p>
</blockquote>
<p>
    先说一下我们日常的一些重置密码做法：
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            输入用户名/邮箱/手机号（其实就是确定到一个用户）
        </p>
    </li>
    <li>
        <p>
            发送邮件/验证码进行验证
        </p>
    </li>
    <li>
        <p>
            邮箱验证（打开链接）/手机验证（输入验证码）
        </p>
    </li>
    <li>
        <p>
            加强验证回答问题（可选）
        </p>
    </li>
    <li>
        <p>
            输入新密码，重置
        </p>
    </li>
</ul>
<p>
    但像qq那样，找回密码功能无非是多了一个审核功能，其实一般来说，邮箱/短信验证加上回答问题已经满足日常的需求了
</p>
<p>
    这张不啰嗦那么多，直接来实战~
</p>
<h3>
    密码管理特性
</h3>
<p>
    cas目前已经支持很多常用的特性，那么密码管理也是支持得不错的
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            邮件发送验证
        </p>
    </li>
    <li>
        <p>
            短信发送验证
        </p>
    </li>
    <li>
        <p>
            问题回答验证
        </p>
    </li>
    <li>
        <p>
            忘记密码/重置密码UI
        </p>
    </li>
</ul>
<p>
    那么我们挑<span style="color: #00B0F0;"><strong>邮件发送验证</strong></span>，<strong><span style="color: #00B0F0;">问题回答验证</span></strong>来进行简单的罗列一下，好给大家一个简单的介绍，当然了，这些界面是cas提供的，我们在上线的时候的一般需要自定义一套，有文章姐简单介绍了一下自定义主题：<a href="http://www.ibloger.net/article/3125.html" target="_blank">Cas 5.2.x版本使用 —— 自定义登录界面 / 自定义主题风格（十二）</a>
</p>
<h3>
    实战
</h3>
<h4 style="white-space: normal;">
    1、配置说明
</h4>
<p style="white-space: normal;">
    上面的流程已经明确出一些东西，其中包括：
</p>
<ul class=" list-paddingleft-2" style="width: 1150.4375px; white-space: normal;">
    <li>
        <p>
            根据用户名寻找邮箱/手机号
        </p>
    </li>
    <li>
        <p>
            问题数据查找
        </p>
    </li>
    <li>
        <p>
            邮箱/手机发送配置
        </p>
    </li>
    <li>
        <p>
            密码重置策略配置（修改密码接口，加密策略）
        </p>
    </li>
</ul>
<h4>
    2、pom.xml 配置依赖
</h4>
<pre class="prism-highlight prism-language-markup">&lt;!-- 添加邮箱的支持 --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-pm-jdbc&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;

&lt;!-- 数据库驱动 --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;mysql&lt;/groupId&gt;
    &lt;artifactId&gt;mysql-connector-java&lt;/artifactId&gt;
    &lt;version&gt;6.0.6&lt;/version&gt;
&lt;/dependency&gt;

&lt;!--jdbc认证需要添加的，这个是cas的依赖包--&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-jdbc&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h4>
    3、创建邮箱服务
</h4>
<p>
    以qq邮箱为例，开启SMTP服务 &nbsp;<a href="https://mail.qq.com/" target="_blank">https://mail.qq.com/</a>&nbsp;，创建授权码&nbsp;
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/20180424120609_19354.png" alt="这里写图片描述"/>
</p>
<p>
    生成授权码，这个授权码是我们配置poi的服务器密码，而不是我们登录的qq的密码。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/20180424120610_81158.png" alt="这里写图片描述"/>
</p>
<h4>
    4、application.properties 配置
</h4>
<p>
    如果是QQ<br/>
</p>

```
#发送邮件
spring.mail.host=smtp.qq.com
spring.mail.port=465
#邮箱用户名(qq账户)
spring.mail.username=xxxxxx@qq.com
#邮箱授权码(qq授权码)
spring.mail.password=xxxxxx
spring.mail.testConnection=false
spring.mail.properties.mail.smtp.auth=true
#必须ssl
spring.mail.properties.mail.smtp.ssl.enable=true
```

<p>
    如果是阿里云
</p>

```
#密码管理开始
cas.authn.pm.enabled=true
#发送邮件
spring.mail.host=smtp.aliyun.com
spring.mail.port=465
#邮箱用户名(阿里邮箱)
spring.mail.username=xxxxxx@aliyun.com
#邮箱密码(阿里密码)
spring.mail.password=xxxxxx..
spring.mail.testConnection=false
spring.mail.properties.mail.smtp.auth=true
```

<p>
    根据自身的邮箱环境进行配置即可。
</p>
<p>
    <span style="color: #00B0F0;"><strong>完整email相关配置</strong></span>
</p>

```java
##
# CAS Authentication Credentials
#
#cas.authn.accept.users=tingfeng::tingfeng

##
# Query Database Authentication 数据库查询校验用户名开始
#
# 查询账号密码sql，必须包含密码字段
cas.authn.jdbc.query[0].sql=select * from sys_user where username=?
cas.authn.jdbc.query[0].fieldPassword=password
cas.authn.jdbc.query[0].fieldExpired=expired
cas.authn.jdbc.query[0].fieldDisabled=disabled
cas.authn.jdbc.query[0].dialect=org.hibernate.dialect.MySQLDialect
cas.authn.jdbc.query[0].driverClass=com.mysql.jdbc.Driver
cas.authn.jdbc.query[0].url=jdbc:mysql://127.0.0.1:3306/cas_sso_record?useUnicode=true&amp;characterEncoding=UTF-8&amp;autoReconnect=true&amp;useSSL=false
cas.authn.jdbc.query[0].user=casuser
cas.authn.jdbc.query[0].password=casuser

#默认加密策略，通过encodingAlgorithm来指定算法，默认NONE不加密
cas.authn.jdbc.query[0].passwordEncoder.type=DEFAULT
cas.authn.jdbc.query[0].passwordEncoder.characterEncoding=UTF-8
cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm=MD5

#
##密码管理开始
cas.authn.pm.enabled=true

#
##发送邮件
#spring.mail.host=smtp.mxhichina.com
#spring.mail.port=465
#邮箱用户名(公司邮箱)
#spring.mail.username=xxxxxx@wusongtech.com
#邮箱密码
#spring.mail.password=xxxxxx
#spring.mail.testConnection=false
#spring.mail.properties.mail.smtp.auth=true

#发送邮件
spring.mail.host=smtp.qq.com
spring.mail.port=465
spring.mail.username=1056856191@qq.com
#邮箱授权码(qq授权码)
spring.mail.password=xxxxxx
spring.mail.testConnection=false
spring.mail.properties.mail.smtp.auth=true

#必须ssl
spring.mail.properties.mail.smtp.ssl.enable=true

cas.authn.pm.reset.from=${spring.mail.username}
#发送邮件标题
cas.authn.pm.reset.subject=CAS-Server 重置密码
#邮件内容，必须要有%s，因为会生成一个连接并且带了token，否则无法打开链接，当然这个链接也和cas.server.prefix有关系
cas.authn.pm.reset.text=打开以下链接重置您的密码 (来自CAS-Server): %s
#token失效分钟数
cas.authn.pm.reset.expirationMinutes=10
cas.authn.pm.reset.emailAttribute=mail

#新密码必须匹配表达式
cas.authn.pm.policyPattern=\\w{6,24}

#邮箱查找
#根据用户名查找邮箱
cas.authn.pm.jdbc.sqlFindEmail=SELECT email FROM sys_user WHERE username = ?
#修改密码
cas.authn.pm.jdbc.sqlChangePassword=update sys_user set password=? where username=?
cas.authn.pm.jdbc.url=${cas.authn.jdbc.query[0].url}
cas.authn.pm.jdbc.user=${cas.authn.jdbc.query[0].user}
cas.authn.pm.jdbc.password=${cas.authn.jdbc.query[0].password}
cas.authn.pm.jdbc.dialect=${cas.authn.jdbc.query[0].dialect}
cas.authn.pm.jdbc.driverClass=${cas.authn.jdbc.query[0].driverClass}
#密码修改加密规则，这个必须要和原始密码加密规则一致
cas.authn.pm.jdbc.passwordEncoder.type=${cas.authn.jdbc.query[0].passwordEncoder.type}
cas.authn.pm.jdbc.passwordEncoder.characterEncoding=${cas.authn.jdbc.query[0].passwordEncoder.characterEncoding}
cas.authn.pm.jdbc.passwordEncoder.encodingAlgorithm=${cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm}
cas.authn.pm.jdbc.passwordEncoder.secret=${cas.authn.jdbc.query[0].passwordEncoder.secret}
#默认是false，不会提交update语句
cas.authn.pm.jdbc.autocommit=true

#是否开启问题回答
cas.authn.pm.reset.securityQuestionsEnabled=true
#根据用户名查找问题
cas.authn.pm.jdbc.sqlSecurityQuestions=select question, answer from sys_user_question where username=?
```

<p>
    注意，最后面两句，如果不需要问题回答（查询问题表），把&nbsp;securityQuestionsEnabled 设置为false即可。
</p>
<p>
    由于已经发布的代码默认提交是false，导致不能修改密码成功请添加以下配置&nbsp;
</p>
<p>
    <code> cas.authn.pm.jdbc.autocommit=true</code>
</p>
<p>
    另外可能会怀疑为什么会有那些问题，因为在加入了以下数据
</p>
<pre class="prism-highlight prism-language-sql">INSERT INTO SYS_USER_QUESTION VALUES (&#39;admin&#39;, &#39;使用过的密码是？&#39;,  &#39;123&#39;);
INSERT INTO SYS_USER_QUESTION VALUES (&#39;admin&#39;, &#39;你的年龄是？&#39;,  &#39;24&#39;);
INSERT INTO SYS_USER_QUESTION VALUES (&#39;zhangsan&#39;, &#39;我的名字是？&#39;,  &#39;zhangsan&#39;);
INSERT INTO SYS_USER_QUESTION VALUES (&#39;zhangsan&#39;, &#39;我在哪里工作？&#39;,  &#39;guangzhou&#39;);</pre>
<h3>
    测试流程
</h3>
<p>
    点击重置密码
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543676124715.png" alt="WX20180424-105251@2x.png"/>
</p>
<p>
    输入账号
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543707182937.png" alt="WX20180424-105323@2x.png"/>
</p>
<p>
    发送成功
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543730449380.png" alt="WX20180424-101802@2x.png"/>
</p>
<p>
    接收重置密码链接
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543758109871.png" alt="WX20180424-105818@2x.png"/>
</p>
<p>
    浏览器访问链接，要求回答问题，如果将回答问题设置为false，就会直接进入重置页面，省略如下验证操作
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543800584253.png" alt="WX20180424-112658@2x.png"/>
</p>
<p>
    验证成功进入重置
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543887738459.png" alt="WX20180424-105912@2x.png"/>
</p>
<p>
    重置密码成功
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524543916119223.png" alt="WX20180424-110003@2x.png"/>
</p>
<p>
    如果是发送到了QQ邮箱，如下图效果
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524544081614072.png" alt="WX20180424-120107@2x.png"/>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/20/201804241524544090139578.png" alt="WX20180424-120139@2x.png"/>
</p>
<h3>
    视频演示
</h3>
<p>
    视频演示，关闭了问题验证。
</p>
<p>
    <a href="https://v.qq.com/x/page/e06362scktw.html" target="_blank">https://v.qq.com/x/page/e06362scktw.html</a>
</p>
<h3 style="white-space: normal;">
    我的源码
</h3>
<p style="white-space: normal;">
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3>
    参考文章
</h3>
<p>
    <a href="https://apereo.github.io/cas/5.1.x/installation/Configuration-Properties.html#password-management" target="_blank">https://apereo.github.io/cas/5.1.x/installation/Configuration-Properties.html#password-management</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.1.x/installation/Password-Policy-Enforcement.html" target="_blank" textvalue="https://apereo.github.io/cas/5.1.x/installation/Password-Policy-Enforcement.html">https://apereo.github.io/cas/5.1.x/installation/Password-Policy-Enforcement.html</a>
</p>
<p>
    <a href="https://blog.csdn.net/u010475041/article/details/78249293" target="_blank" textvalue="https://blog.csdn.net/u010475041/article/details/78249293">https://blog.csdn.net/u010475041/article/details/78249293</a>
</p>
<p>
    <br/>
</p>