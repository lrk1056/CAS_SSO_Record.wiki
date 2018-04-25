<p>
    由于工作上的需求以及个人的兴趣，最近在研究CAS单点登录，为了记录学习的一些过程，以便后面翻阅也一同给大家分享一下。
</p>
<h4>
    我的环境
</h4>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            CAS-server：5.2.2
        </p>
    </li>
    <li>
        <p>
            Maven：3.5.2
        </p>
    </li>
    <li>
        <p>
            JDK：1.8
        </p>
    </li>
    <li>
        <p>
            cas-server域名：cas.server.com
        </p>
    </li>
    <li>
        <p>
            tomcat服务器：我用的SpringBoot插件
        </p>
    </li>
    <li>
        <p>
            操作系统：MacOS
        </p>
    </li>
</ul>
<h3>
    一、什么是CAS？什么是单点登录？
</h3>
<p>
    CAS是一个单点登录框架，开始是由耶鲁大学的一个组织开发，后来归到apereo去管。&nbsp;
</p>
<p>
    同时CAS也是开源，遵循着apache 2.0协议，代码目前是在github上管理。
</p>
<p>
    单点登录：Single Sign On，简称SSO，SSO使得在多个应用系统中，用户只需要登录一次就可以访问所有相互信任的应用系统。
</p>
<p>
    通俗理解为一个应用登录了，其他被授权的应用不用再登录。应用例子为：淘宝登录了天猫不用再登录。
</p>
<h3>
    二、应用场景
</h3>
<ul class=" list-paddingleft-2">
    <li>
        <p>
            分布式多系统用户集中管理
        </p>
    </li>
    <li>
        <p>
            用户权限集中管理
        </p>
    </li>
    <li>
        <p>
            多因素认证（如微信pc端登录手机确认）
        </p>
    </li>
</ul>
<p>
    如公司有多个系统，分别OA系统、CRM系统、财务管理系统、设备管理系统等，总不能访问每个系统都要登录一遍吧，用户会疯掉的，应该我们认证一遍，其他系统即可访问。
</p>
<h3>
    三、下载与构建
</h3>
<p>
    Cas支持Gradle和Maven两种方式部署，使用SpringBoot构建
</p>
<h4>
    下载
</h4>
<p>
    Maven地址：<a href="https://github.com/apereo/cas-overlay-template" target="_blank">https://github.com/apereo/cas-overlay-template</a>
</p>
<p>
    Gradle地址：<a href="https://github.com/apereo/cas-gradle-overlay-template" target="_blank">https://github.com/apereo/cas-gradle-overlay-template</a>
</p>
<h4>
    构建
</h4>
<p>
    将下载Overlay解压，默认配置就可以直接构筑能用的<code>war</code> 包，在Mac中使用<code> build.sh package</code>（这个 war 包可以直接放在配置好<code>https</code>的 <code>Tomcat 8+版本</code>中运行，下一篇文章介绍。）
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523862578197774.png" alt="WX20180416-150130@2x.png"/>
</p>
<h3>
    四、配置Hosts文件
</h3>
<p>
    配置本地hosts文件
</p>
<pre class="prism-highlight prism-language-bash">127.0.0.1    cas.server.com</pre>
<h3>
    五、证书生成
</h3>
<p>
    创建一个cas目录，cd进入cas目录之后执行如下命令。
</p>
<p>
    <strong>注意要点</strong>
</p>
<ul class=" list-paddingleft-2" style="list-style-type: disc;">
    <li>
        <p>
            名字和姓氏输入项：访问的域名地址
        </p>
    </li>
    <li>
        <p>
            alias：别名可以随便写，一般要有意义，后续操作别名要一致，我这里保持和域名统一了
        </p>
    </li>
</ul>
<h4>
    1、使用java自带keytool创建本地密钥库
</h4>
<p>
    密码：<code>changeit</code>
</p>
<p>
    别名：<code>cas.server.com</code>
</p>
<p>
    语法：<code>keytool -genkey -alias cas.server.com -keyalg RSA -keystore casServer.keystore</code>
</p>
<pre class="prism-highlight prism-language-bash">➜  cas keytool -genkey -alias cas.server.com -keyalg RSA -keystore casServer.keystore
输入密钥库口令:  
再次输入新口令:
您的名字与姓氏是什么?
  [Unknown]:  cas.server.com
您的组织单位名称是什么?
  [Unknown]:  wusong
您的组织名称是什么?
  [Unknown]:  yanfazu
您所在的城市或区域名称是什么?
  [Unknown]:  beijing
您所在的省/市/自治区名称是什么?
  [Unknown]:  dongcheng
该单位的双字母国家/地区代码是什么?
  [Unknown]:  zh
CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh是否正确?
  [否]:  y
输入 &lt;cas.server.com&gt; 的密钥口令
(如果和密钥库口令相同, 按回车):  
再次输入新口令:
Warning:
JKS 密钥库使用专用格式。建议使用 &quot;keytool -importkeystore -srckeystore casServer.keystore -destkeystore casServer.keystore -deststoretype pkcs12&quot; 迁移到行业标准格式 PKCS12。</pre>
<h4>
    2、把密钥库导出成证书文件
</h4>
<p>
    语法： <code>keytool -export -alias cas.server.com -keystore casServer.keystore -file casServer.crt -storepass changeit</code>
</p>
<pre class="prism-highlight prism-language-bash">➜  cas keytool -export -alias cas.server.com -keystore casServer.keystore -file casServer.crt -storepass changeit
存储在文件 &lt;casServer.crt&gt; 中的证书
Warning:
JKS 密钥库使用专用格式。建议使用 &quot;keytool -importkeystore -srckeystore casServer.keystore -destkeystore casServer.keystore -deststoretype pkcs12&quot; 迁移到行业标准格式 PKCS12。</pre>
<h4>
    3、查看证书
</h4>
<p>
    语法：<code>keytool -printcert -file casServer.crt</code>
</p>
<pre class="prism-highlight prism-language-bash">➜  cas keytool -printcert -file casServer.crt
所有者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
发布者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
序列号: 1e2220da
有效期为 Thu Mar 08 15:46:33 CST 2018 至 Wed Jun 06 15:46:33 CST 2018
证书指纹:
     MD5:  XXXXXXXXXXXXXXXXXX
     SHA1: XXXXXXXXXXXXXXXXXX
     SHA256: XXXXXXXXXXXXXXXXXX
签名算法名称: SHA256withRSA
主体公共密钥算法: 2048 位 RSA 密钥
版本: 3
扩展:
#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: AE C3 88 BB 9B 2B 44 6E   BC B1 EB 57 82 24 62 6A  .....+Dn...W.$bj
0010: CC F6 31 CF                                        ..1.
]
]</pre>
<h4>
    4、将创建过的证书导入到java证书库
</h4>
<p>
    语法： <code>sudo keytool -import -keystore &quot;/Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home/jre/lib/security/cacerts&quot; -file &quot;/Users/liurenkui/Desktop/cas/casServer.crt&quot; -alias cas.server.com</code>
</p>
<p>
    这里建议把进入caserts目录再操作，不然容易出现如下错误，大概是无法识别，另外需要加上root权限。
</p>
<pre class="prism-highlight prism-language-bash">keytool 错误: java.io.FileNotFoundException: /Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home/jre/lib/security/cacerts (No such file or directory)</pre>
<p>
    实例
</p>
<pre class="prism-highlight prism-language-bash">➜  security sudo keytool -import -keystore cacerts -file &quot;/Users/liurenkui/Desktop/cas/casServer.crt&quot; -alias cas.server.com
Password:
输入密钥库口令:  
所有者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
发布者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
序列号: 1e2220da
有效期为 Thu Mar 08 15:46:33 CST 2018 至 Wed Jun 06 15:46:33 CST 2018
证书指纹:
 MD5:  XXXXXXXXXXXXXXXXXX
 SHA1: XXXXXXXXXXXXXXXXXX
 SHA256: XXXXXXXXXXXXXXXXXX
签名算法名称: SHA256withRSA
主体公共密钥算法: 2048 位 RSA 密钥
版本: 3
扩展:
#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: AE C3 88 BB 9B 2B 44 6E   BC B1 EB 57 82 24 62 6A  .....+Dn...W.$bj
0010: CC F6 31 CF                                        ..1.
]
]
是否信任此证书? [否]:  y
证书已添加到密钥库中
➜  security</pre>
<h4>
    5. 查看JDK证书内容
</h4>
<p>
    语法：<code>keytool -list -v -keystore cacerts -alias cas.server.com</code>
</p>
<p>
    导入成功之后，jdk证书文件会有对应的如下内容
</p>
<pre class="prism-highlight prism-language-bash">➜  security keytool -list -v -keystore cacerts -alias cas.server.com
输入密钥库口令:  
别名: cas.server.com
创建日期: 2018-3-8
条目类型: trustedCertEntry
所有者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
发布者: CN=cas.server.com, OU=wusong, O=yanfazu, L=beijing, ST=dongcheng, C=zh
序列号: 1e2220da
有效期为 Thu Mar 08 15:46:33 CST 2018 至 Wed Jun 06 15:46:33 CST 2018
证书指纹:
 MD5:  XXXXXXXXXXXXXXXXXX
 SHA1: XXXXXXXXXXXXXXXXXX
 SHA256: XXXXXXXXXXXXXXXXXX
签名算法名称: SHA256withRSA
主体公共密钥算法: 2048 位 RSA 密钥
版本: 3
扩展:
#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: AE C3 88 BB 9B 2B 44 6E   BC B1 EB 57 82 24 62 6A  .....+Dn...W.$bj
0010: CC F6 31 CF                                        ..1.
]
]
➜  security</pre>
<h4>
    6. 根据 alias 别名删除 JDK 证书
</h4>
<p>
    语法：<code>sudo keytool -delete -alias cas.server.com -keystore cacerts</code>
</p>
<pre class="prism-highlight prism-language-bash">➜  security sudo keytool -delete -alias cas.server.com -keystore cacerts
Password:
输入密钥库口令:</pre>
<h3>
    五、使用Idea工具打开overlay，修改配置
</h3>
<h4>
    1、pom.xml文件
</h4>
<p>
    有可能你的pom.xml文件中有两处报错（如下图）。因为网络原因需要的插件不能下载下来，<strong>我的处理办法是直接删除了</strong>，我本地有maven环境，所以无妨。另外也可以选择将pom.xml文件中的仓库，修改为阿里的镜像仓库，速度应该会好很多。
</p>
<p>
    执行<code>chmod +x *.sh&nbsp;</code>或者执行<code>chmod 777 *.sh</code>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523866186289013.png" style=""/>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523866186733478.png" style=""/>
</p>
<h4>
    2、cas.properties文件
</h4>
<p>
    1、将上面创建的证书文件&nbsp;casServer.crt、casServer.keystore&nbsp;拷贝到cas目录中
</p>
<p>
    2、证书配置到cas.properties文件中，内容如下
</p>
<pre class="prism-highlight prism-language-bash">cas.server.name: https://cas.example.com:8443
cas.server.prefix: https://cas.example.com:8443/cas

cas.adminPagesSecurity.ip=127\.0\.0\.1

logging.config: file:/etc/cas/config/log4j2.xml
# cas.serviceRegistry.config.location: classpath:/services

server.ssl.keyStore=file:/etc/cas/casServer.keystore
server.ssl.keyStorePassword=changeit
server.ssl.keyPassword=changeit
server.ssl.key-alias=cas.server.com</pre>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                配置
            </th>
            <th>
                说明
            </th>
        </tr>
    </thead>
    <tbody style="box-sizing: border-box; border: 0px;">
        <tr>
            <td>
                server.context-path=/
            </td>
            <td>
                表示的是直接通过ip就可以访问到项目，不需要加项目名称
            </td>
        </tr>
        <tr>
            <td>
                server.port=9000
            </td>
            <td>
                springboot项目的访问端口号
            </td>
        </tr>
        <tr>
            <td>
                server.ssl.enabled=true
            </td>
            <td>
                开启证书，https
            </td>
        </tr>
        <tr>
            <td>
                server.ssl.key-store=classpath:tomcat.keystore
            </td>
            <td>
                证书目录，放在classpath目录了
            </td>
        </tr>
        <tr>
            <td>
                server.ssl.key-store-password=yellowcong
            </td>
            <td>
                证书的密码
            </td>
        </tr>
        <tr>
            <td>
                server.ssl.keyAlias=tomcat
            </td>
            <td>
                证书的别名，需要命令查看
            </td>
        </tr>
        <tr>
            <td>
                cas.authn.accept.users=yellowcong::yellowcong
            </td>
            <td>
                静态登录的用户名和密码
            </td>
        </tr>
    </tbody>
</table>
<h4>
    3、log4j2.xml 日志文件<br/>
</h4>
<p>
    1、在cas-overlay-template-master项目中，创建一个logs目录，用于存放日志文件，默认cas在项目根目录下生成日志，日志多了不方便管理，修改log4j2.xml文件，将日志目录做调整
</p>
<p>
    2、比如将<code>fileName=&quot;${sys:cas.log.dir}/cas.log&quot;</code> 修改为<code>&nbsp;fileName=&quot;${sys:cas.log.dir}/logs/cas.log&quot;</code>
</p>
<h4>
    4、权限<br/>
</h4>
<p>
    MacOS系统中权限一般很重要，为了方便，我将&nbsp;cas-overlay-template-master 和 /ets/cas 两个目录设置成了当前用户完全控制，这样就不用频繁使用sudo命令了。
</p>
<p>
    cas在启动和构建时，会自动将项目的 etc/cas 文件夹拷贝到系统的 etc/cas 中，这也是需要权限的。
</p>
<h4>
    5、目录结构
</h4>
<p>
    最后的目录结构如图
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523865545481689.png" alt="WX20180416-155710@2x.png"/>
</p>
<h3>
    六、运行测试
</h3>
<p>
    Idea工具中，Terminal窗口中，输入运行<code> build.sh run</code> 命令启动Cas
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523865855993591.png" alt="WX20180416-160228@2x.png"/>
</p>
<p>
    运行窗口会打印CAS、STOP等字样，这表示cas在运行检查机制，查看一些签名，jdbc链接等策略，没有的话自动生成，这是正常情况。如果这些我们都配置了，那么也就不会自动生成量
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523866148188763.png" alt="WX20180416-160644@2x.png"/>
</p>
<p>
    <strong><span style="color: #C00000;">访问地址：https://cas.server.com:8443/cas<br/></span></strong>
</p>
<p>
    <strong><span style="color: #C00000;">默认账号：`casuser`默认密码：`Mellon`&nbsp;</span></strong>
</p>
<p>
    目前的配置仅有这一个用户
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523865760684654.png" style="white-space: normal;"/>
</p>
<p>
    登录成功页面
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523865760201398.png" style=""/>
</p>
<p>
    登出页面
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/1/201804161523865760693567.png" style="white-space: normal;"/>
</p>
<h3>
    七、常见问题
</h3>
<p>
    jar包导入问题，这个问题可能是由于国内网络的问题导致的，所以解决的方案有两种：&nbsp;
</p>
<p>
    1、可以使用阿里云镜像仓库&nbsp;
</p>
<p>
    2、可以在cas的管网下载需要好的jar或war包后，导入到本地的maven仓库中。
</p>
<h3>
    八、我的源码
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3>
    九、参考文档
</h3>
<p>
    <a href="https://apereo.github.io/cas/development/installation/Maven-Overlay-Installation.html" target="_blank">https://apereo.github.io/cas/development/installation/Maven-Overlay-Installation.html</a>
</p>
<p>
    SSL证书生成：<a href="https://github.com/X-rapido/CAS_SSO_Record/blob/master/SSL证书生成.md" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/blob/master/SSL证书生成.md</a>
</p>
<p>
    build.sh 文件介绍：<a href="https://github.com/X-rapido/CAS_SSO_Record/blob/master/build.sh%20文件介绍.md" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/blob/master/build.sh%20文件介绍.md</a>
</p>
