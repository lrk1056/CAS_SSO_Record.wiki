<p>
    之前介绍过在application.properties文件中，修改默认的静态用户名和密码。这节分析下，取消静态登陆方式，该用从数据库链接获取用户进行登录认证。
</p>
<p>
    CAS支持各种数据库，我这里选用MySQL进行实践。
</p>
<h3>
    加密方案
</h3>
<p>
    cas支持jdbc校验方案：
</p>
<ul class=" list-paddingleft-2">
    <li>
        <p>
            根据sql给予用户名进行查询，根据密码字段进行鉴定（<code>select * from table_users where username=?</code>）可判断有效等
        </p>
    </li>
    <li>
        <p>
            通过盐等手段进行编码加密再进行匹配（推荐）
        </p>
    </li>
    <li>
        <p>
            根据sql给予用户名以及密码进行查询（<code>select count(x) from tables_users where username = ? and password=?</code>），不可判断有效期，若数量大于0则成功
        </p>
    </li>
    <li>
        <p>
            根据用户名密码连接数据库，原理是通过jdbc，若连接成功则成功
        </p>
    </li>
</ul>
<p>
    常用单向加密算法：MD5、SHA、HMAC
</p>
<p>
    一般的加密策略的三种：
</p>
<ul class=" list-paddingleft-2">
    <li>
        <p>
            单项加密算法(密码)
        </p>
    </li>
    <li>
        <p>
            单向加密算法(密码+动态盐+私有盐)*加密次数（推荐）
        </p>
    </li>
    <li>
        <p>
            不加密（不推荐）
        </p>
    </li>
</ul>
<h3>
    一、数据库脚本
</h3>
<p>
    创建表
</p>
<pre class="prism-highlight prism-language-sql">create table sys_user (
 `id` int(11) not null auto_increment,
 `username` varchar(30) not null,
 `password` varchar(64) not null,
 `email`    varchar(50),
 `address`  varchar(100),
 `age`      int,
 `expired` int,     // 是否过期
 `disabled` int,    // 是否禁用
 `locked` int,      // 是否锁定
  primary key (`id`)
) engine=innodb auto_increment=1 default charset=utf8;</pre>
<p>
    未加密数据
</p>
<pre class="prism-highlight prism-language-sql">insert into sys_user values (&#39;6&#39;, &#39;tingfeng&#39;, &#39;tingfeng&#39;, &#39;admin@foxmail.com&#39;, &#39;郑州东区&#39;, 24, 0, 0, 0);</pre>
<p>
    明文MD5数据
</p>
<pre class="prism-highlight prism-language-sql">/*123*/
insert into sys_user values (&#39;1&#39;, &#39;admin&#39;, &#39;202cb962ac59075b964b07152d234b70&#39;, &#39;admin@foxmail.com&#39;, &#39;广州天河&#39;, 24, 0, 0, 0);
/*12345678*/
insert into sys_user values (&#39;2&#39;, &#39;zhangsan&#39;, &#39;25d55ad283aa400af464c76d713c07ad&#39;, &#39;zhangsan@foxmail.com&#39;, &#39;广州越秀&#39;, 26, 0, 0, 0);
/*1234*/
/*禁用账户*/
insert into sys_user values(&#39;3&#39;, &#39;zhaosi&#39;,&#39;81dc9bdb52d04dc20036dbd8313ed055&#39;, &#39;zhaosi@foxmail.com&#39;, &#39;广州海珠&#39;, 25, 0 , 1, 0);
/*12345*/
/*过期账户*/
insert into sys_user values(&#39;4&#39;, &#39;wangwu&#39;,&#39;827ccb0eea8a706c4c34a16891f84e7b&#39;, &#39;wangwu@foxmail.com&#39;, &#39;广州番禺&#39;, 27, 1 , 0, 0);
/*123*/
/*锁定账户*/
insert into sys_user values(&#39;5&#39;, &#39;boss&#39;,&#39;202cb962ac59075b964b07152d234b70&#39;, &#39;boss@foxmail.com&#39;, &#39;深圳&#39;, 30, 0 , 0, 1);</pre>
<h3>
    二、pom.xml 配置
</h3>
<p>
    我们需要在原来的pom.xml基础上，添加数据库驱动，以及 jdbc的支持
</p>
<pre class="prism-highlight prism-language-markup">&lt;!-- 数据库驱动 --&gt;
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
<p>
    若不想找驱动可以直接写下面的依赖即可，其中包括 HSQLDB、Oracle、MYSQL、PostgreSQL、MariaDB、Microsoft SQL Server
</p>
<pre class="prism-highlight prism-language-markup">&lt;!-- 若不想找驱动可以直接写下面的依赖即可，其中包括 HSQLDB、Oracle、MYSQL、PostgreSQL、MariaDB、Microsoft SQL Server --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-jdbc-drivers&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h3>
    三、application.properties 配置
</h3>
<p>
    1、禁用默认静态用户名和密码
</p>
<p>
    2、增加如下配置
</p>
<pre class="prism-highlight prism-language-markdown">##
# CAS Authentication Credentials
#
# cas.authn.accept.users=tingfeng::tingfeng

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
cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm=MD5</pre>
<p>
    除了上面常用的配置外，还有很多各种各样的参数配置，比如健康查询，线程池，加密策略等
</p>
<p>
    详情参考官方文档：<a href="https://apereo.github.io/cas/5.2.x/installation/Database-Authentication.html" target="_blank">https://apereo.github.io/cas/5.2.x/installation/Database-Authentication.html</a>
</p>
<p>
    以上配置，如驱动，查询数据库等等需要根据不同的场景进行调整
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            若密码无加密，调整<code>passwordEncoder.type=NONE</code>
        </p>
    </li>
    <li>
        <p>
            若密码加密策略为SHA，调整<code>passwordEncoder.encodingAlgorithm=SHA</code>
        </p>
    </li>
    <li>
        <p>
            若算法为自定义，实现<code>org.springframework.security.crypto.password.PasswordEncoder</code>接口，并且把类名配置在<code>passwordEncoder.type</code>
        </p>
    </li>
</ul>
<p>
    <strong>自定义算法示例图</strong>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804171523938430156106.png" alt="531691-20170927113557965-789340256.png"/>
</p>
<p>
    详情内容参考链接：<a href="http://www.ibloger.net/article/3123.html" target="_blank">http://www.ibloger.net/article/3123.html</a>
</p>
<h3>
    四、测试访问
</h3>
<h4>
    登录帐号
</h4>
<p>
    1、静态账号无效
</p>
<p>
    2、admin账号，123密码登录成功
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804171523935232859701.gif" alt="Untitled.gif"/>
</p>
<p>
    3、zhaosi 用户被禁用，不能登录
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804171523938987716242.png" alt="WX20180417-122115@2x.png"/>
</p>
<p>
    4、wangwu 用户过期，提示修改密码
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804171523938973917504.png" alt="WX20180417-122131@2x.png"/>
</p>
<p>
    5、boss 用户锁定
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804181524022706931201.png" alt="WX20180418-112130@2x.png"/>
</p>
<h3>
    五、Encode Database Authentication 编码加密
</h3>
<p>
    对密码进行盐值处理再加密，增加了反查难度，如上面的例子，对密码只是简单的加密，不同的帐号有可能相同的值，能判断出密码是一致，但通过此方案，大大增加了难度，所以安全系数也高了许多，推荐策略
</p>
<blockquote>
    <p>
        A JDBC querying handler that will pull back the password and the private salt value for a user and validate the encoded password using the public salt value. Assumes everything is inside the same database table. Supports settings for number of iterations as well as private salt.
    </p>
    <p>
        This password encoding method combines the private Salt and the public salt which it prepends to the password before hashing. If multiple iterations are used, the bytecode hash of the first iteration is rehashed without the salt values. The final hash is converted to hex before comparing it to the database value.
    </p>
    <p>
        一个JDBC查询处理程序，它将撤回用户的密码和私有salt值，并使用公共盐值验证编码密码。 假设一切都在同一个数据库表内。 支持迭代次数以及私有盐的设置。
    </p>
    <p>
        这种密码编码方法结合了私有的Salt和它在散列之前预先输入密码的公共盐。 如果使用多次迭代，则第一次迭代的字节码散列在没有盐值的情况下重新排列。 在将其与数据库值进行比较之前，最终的哈希转换为十六进制。
    </p>
</blockquote>
<h4>
    1、数据库新增表
</h4>
<pre class="prism-highlight prism-language-sql">/*
 * 账号加盐表
 */
create table sys_user_encode (
  `id` int(11) not null auto_increment,
  `username` varchar(30) not null,
  `password` varchar(64) not null,
  `email`    varchar(50),
  `address`  varchar(100),
  `age`      int,
  `expired` int,
  `disabled` int,
  primary key (`id`)
) engine=innodb auto_increment=1 default charset=utf8;</pre>
<p>
    数据
</p>
<pre class="prism-highlight prism-language-sql">// 明文密码 123
insert into sys_user_encode values (&#39;1&#39;, &#39;admin_en&#39;, &#39;bfb194d5bd84a5fc77c1d303aefd36c3&#39;, &#39;huang.wenbin@foxmail.com&#39;, &#39;江门蓬江&#39;, 24, 0, 0);
// 明文密码 12345678
insert into sys_user_encode values (&#39;2&#39;, &#39;zhangsan_en&#39;, &#39;68ae075edf004353a0403ee681e45056&#39;,  &#39;zhangsan@foxmail.com&#39;, &#39;深圳宝安&#39;, 21, 0, 0);
// 明文密码 1234
insert into sys_user_encode values (&#39;3&#39;, &#39;zhaosi_en&#39;, &#39;d66108d0409f68af538301b637f13a18&#39;,  &#39;zhaosi@foxmail.com&#39;, &#39;清远清新&#39;, 20, 0, 1);
// 明文密码 1234
insert into sys_user_encode values (&#39;4&#39;, &#39;wangwu_en&#39;, &#39;44b907d6fee23a552348eabf5fcf1ac7&#39;,  &#39;wangwu@foxmail.com&#39;, &#39;佛山顺德&#39;, 19, 1, 0);</pre>
<h4>
    2、application.properties 修改
</h4>
<p>
    在上面的基础上，再添加如下代码，可以共存
</p>
<pre class="prism-highlight prism-language-markdown">##
# Encode Database Authentication 开始
#
cas.authn.jdbc.encode[0].sql=select * from sys_user_encode where username=?
cas.authn.jdbc.encode[0].passwordFieldName=password
cas.authn.jdbc.encode[0].expiredFieldName=expired
cas.authn.jdbc.encode[0].disabledFieldName=disabled
cas.authn.jdbc.encode[0].driverClass=com.mysql.jdbc.Driver
cas.authn.jdbc.encode[0].dialect=org.hibernate.dialect.MySQLDialect
cas.authn.jdbc.encode[0].url=jdbc:mysql://127.0.0.1:3306/cas_sso_record?useUnicode=true&amp;characterEncoding=UTF-8&amp;autoReconnect=true&amp;useSSL=false
cas.authn.jdbc.encode[0].user=casuser
cas.authn.jdbc.encode[0].password=casuser

#加密迭代次数
cas.authn.jdbc.encode[0].numberOfIterations=2
#该列名的值可替代上面的值，但对密码加密时必须取该值进行处理
cas.authn.jdbc.encode[0].numberOfIterationsFieldName=
#盐值固定列
cas.authn.jdbc.encode[0].saltFieldName=username
#静态盐值
cas.authn.jdbc.encode[0].staticSalt=.
#对处理盐值后的算法
cas.authn.jdbc.encode[0].algorithmName=MD5</pre>
<h4>
    3、测试
</h4>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/5/201804171523948748639500.gif" alt="Untitled.gif"/>
</p>
<h3>
    六、我的源码
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3>
    七、参考文档
</h3>
<p>
    <a href="http://www.cnblogs.com/flying607/p/7600947.html">http://www.cnblogs.com/flying607/p/7600947.html</a>
</p>
<p>
    <a href="https://blog.csdn.net/u010475041/article/details/77943965" target="_blank">https://blog.csdn.net/u010475041/article/details/77943965</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/installation/Database-Authentication.html">https://apereo.github.io/cas/5.2.x/installation/Database-Authentication.html</a>
</p>
<p>
    <br/>
</p>