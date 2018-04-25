<p>
    新版本cas需要tomcat 8以上版本。我这里使用的Tomcat版本：apache-tomcat-8.5.30。
</p>
<h3>
    一、Tomcat下载与安装
</h3>
<p>
    过程略。。。如果运行时出现权限问题，请参考下文链接
</p>
<pre class="prism-highlight prism-language-bash">➜  bin startup.sh
zsh: permission denied: startup.sh</pre>
<p>
    <a href="http://www.ibloger.net/article/2917.html" target="_blank" style="white-space: normal;">Mac下IntelliJ IDEA使用Tomcat报error=13, permission denied</a>
</p>
<h3>
    二、测试运行Cas.War包
</h3>
<p>
    1、将上一篇文章介绍的，build.sh package命令生成的 cas.war 包，拷贝到tomcat的wabapps目录中，如果你不会打包，官网提供下载war包下载地址：<a href="https://oss.sonatype.org/content/repositories/releases/org/apereo/cas/" target="_blank">https://oss.sonatype.org/content/repositories/releases/org/apereo/cas/</a>
</p>
<p>
    2、运行tomcat
</p>
<p>
    3、访问地址 <span style="color: #FF0000;"><strong>http://localhost:8080/cas&nbsp;</strong></span>正确情况下依然可以登录登出的
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/2/201804161523869160173801.png" alt="WX20180416-165456@2x.png"/>
</p>
<p>
    如果没有配置 https 安全域，会出现Non-secure Connection报警
</p>
<h3>
    三、SSL配置
</h3>
<p>
    修改tomcat的配置文件server.xml，找到下面的代码
</p>
<pre class="prism-highlight prism-language-markup">&lt;Connector port=&quot;8080&quot; protocol=&quot;HTTP/1.1&quot;
           connectionTimeout=&quot;20000&quot;
           redirectPort=&quot;8443&quot; /&gt;</pre>
<p>
    在后面增加https配置，keystore就是上一节生成的证书文件。（可以在系统的 /etc/cas/目录内容清空，只留一个证书即可）
</p>
<pre class="prism-highlight prism-language-markup">&lt;Connector port=&quot;8443&quot; protocol=&quot;org.apache.coyote.http11.Http11NioProtocol&quot;
           maxThreads=&quot;150&quot; SSLEnabled=&quot;true&quot;&gt;
    &lt;SSLHostConfig&gt;
        &lt;Certificate certificateKeystoreFile=&quot;/etc/cas/casServer.keystore&quot;
                     certificateKeystoreType=&quot;JKS&quot; certificateKeystorePassword=&quot;changeit&quot; /&gt;
    &lt;/SSLHostConfig&gt;
&lt;/Connector&gt;</pre>
<p>
    配置完成后重启tomcat服务<br/>
</p>
<h3>
    三、测试
</h3>
<p>
    正确情况下<span style="color: #FF0000;"><strong>&nbsp;http://localhost:8080/cas/login&nbsp;</strong></span>和<span style="color: #FF0000;"><strong>&nbsp;https://localhost:8080/cas/login&nbsp;</strong></span>都将正常运行
</p>
<h3>
    四、源码下载
</h3>
<p>
    <a href="https://github.com/X-rapido/CAS_SSO_Record" target="_blank">https://github.com/X-rapido/CAS_SSO_Record</a>
</p>
<h3 style="white-space: normal;">
    五参考文档
</h3>
<p style="white-space: normal;">
    SSL证书生成：<a href="https://github.com/X-rapido/CAS_SSO_Record/blob/master/SSL证书生成.md" target="_blank">https://github.com/X-rapido/CAS_SSO_Record/blob/master/SSL证书生成.md</a>
</p>
