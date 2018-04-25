<p>
    一路过来学习或者使用CAS 5.x版本已经有段时间，开始有朋友问我如何进行调试找问题或者开发了，那么这一章介绍一下如何采用IDEA、Eclipse进行调试
</p>
<h3>
   实战
</h3>
<p>
    通过官网的overlay构建会发现跟目录有<code>build.cmd</code>/<code>build.sh</code>两个文件，当然啦就是不同系统环境下的执行文件，而通过作者的源码的，就是在<code>sso-server</code>目录下
</p>

```bash
#!/bin/bash

function copy() {
   echo -e &quot;Creating configuration directory under /etc/cas&quot;
   mkdir -p /etc/cas/config

   echo -e &quot;Copying configuration files from etc/cas to /etc/cas&quot;
   cp -rfv etc/cas/* /etc/cas
}

function help() {
   echo &quot;Usage: build.sh [copy|clean|package|run|debug|bootrun|gencert]&quot;
   echo &quot; copy: Copy config from ./etc/cas/config to /etc/cas/config&quot;
   echo &quot; clean: Clean Maven build directory&quot;
   echo &quot; package: Clean and build CAS war, also call copy&quot;
   echo &quot; run: Build and run cas.war via spring boot (java -jar target/cas.war)&quot;
   echo &quot; runalone: Build and run cas.war on its own (target/cas.war)&quot;
   echo &quot; debug: Run CAS.war and listen for Java debugger on port 5000&quot;
   echo &quot; bootrun: Run with maven spring boot plugin, doesn&#39;t work with multiple dependencies&quot;
   echo &quot; gencert: Create keystore with SSL certificate in location where CAS looks by default&quot;
   echo &quot; cli: Run the CAS command line shell and pass commands&quot;
}

function clean() {
   ./mvnw clean &quot;$@&quot;
}

function package() {
   ./mvnw clean package -T 5 &quot;$@&quot;
   copy
}

function bootrun() {
   ./mvnw clean package spring-boot:run -T 5 &quot;$@&quot;
}

function debug() {
   package &amp;&amp; java -Xdebug -Xrunjdwp:transport=dt_socket,address=5000,server=y,suspend=n -jar target/cas.war
}

function run() {
   package &amp;&amp; java -jar target/cas.war
}

function runalone() {
   package &amp;&amp; chmod +x target/cas.war &amp;&amp; target/cas.war
}

function gencert() {
   if [[ ! -d /etc/cas ]] ; then 
      copy
   fi
   which keytool
   if [[ $? -ne 0 ]] ; then
      echo Error: Java JDK \&#39;keytool\&#39; is not installed or is not in the path
      exit 1
   fi
   # override DNAME and CERT_SUBJ_ALT_NAMES before calling or use dummy values
   DNAME=&quot;${DNAME:-CN=cas.example.org,OU=Example,OU=Org,C=US}&quot;
   CERT_SUBJ_ALT_NAMES=&quot;${CERT_SUBJ_ALT_NAMES:-dns:example.org,dns:localhost,ip:127.0.0.1}&quot;
   echo &quot;Generating keystore for CAS with DN ${DNAME}&quot;
   keytool -genkeypair -alias cas -keyalg RSA -keypass changeit -storepass changeit -keystore /etc/cas/thekeystore -dname ${DNAME} -ext SAN=${CERT_SUBJ_ALT_NAMES}
   keytool -exportcert -alias cas -storepass changeit -keystore /etc/cas/thekeystore -file /etc/cas/cas.cer
}

function cli() {
   
   CAS_VERSION=$(./mvnw -q -Dexec.executable=&quot;echo&quot; -Dexec.args=&#39;${cas.version}&#39; --non-recursive org.codehaus.mojo:exec-maven-plugin:1.3.1:exec 2&gt;/dev/null)
   # echo &quot;CAS version: $CAS_VERSION&quot;
   JAR_FILE_NAME=&quot;cas-server-support-shell-${CAS_VERSION}.jar&quot;
   # echo &quot;JAR name: $JAR_FILE_NAME&quot;
   JAR_PATH=&quot;org/apereo/cas/cas-server-support-shell/${CAS_VERSION}/${JAR_FILE_NAME}&quot;
   # echo &quot;JAR path: $JAR_PATH&quot;

   JAR_FILE_LOCAL=&quot;$HOME/.m2/repository/$JAR_PATH&quot;;
   # echo &quot;Local JAR file path: $JAR_FILE_LOCAL&quot;;
   if [ -f &quot;$JAR_FILE_LOCAL&quot; ]; then
      # echo &quot;Using JAR file locally at $JAR_FILE_LOCAL&quot;
      java -jar $JAR_FILE_LOCAL &quot;$@&quot;
      exit 0;
   fi

   DOWNLOAD_DIR=./target
   COMMAND_FILE=&quot;${DOWNLOAD_DIR}/${JAR_FILE_NAME}&quot;
   if [ ! -f &quot;$COMMAND_FILE&quot; ]; then
      mkdir -p $DOWNLOAD_DIR
      ./mvnw org.apache.maven.plugins:maven-dependency-plugin:3.0.2:get -DgroupId=org.apereo.cas -DartifactId=cas-server-support-shell -Dversion=$CAS_VERSION -Dpackaging=jar -DartifactItem.outputDirectory=$DOWNLOAD_DIR -DremoteRepositories=central::default::http://repo1.maven.apache.org/maven2,snapshots::::https://oss.sonatype.org/content/repositories/snapshots -Dtransitive=false
      ./mvnw org.apache.maven.plugins:maven-dependency-plugin:3.0.2:copy -Dmdep.useBaseVersion=true -Dartifact=org.apereo.cas:cas-server-support-shell:$CAS_VERSION:jar -DoutputDirectory=$DOWNLOAD_DIR
   fi
   java -jar $COMMAND_FILE &quot;$@&quot;
   exit 0;

}

if [ $# -eq 0 ]; then
    echo -e &quot;No commands provided. Defaulting to [run]\n&quot;
    run
    exit 0
fi


case &quot;$1&quot; in
&quot;copy&quot;)
    copy 
    ;;
&quot;clean&quot;)
   shift
    clean &quot;$@&quot;
    ;;   
&quot;package&quot;)
   shift
    package &quot;$@&quot;
    ;;
&quot;bootrun&quot;)
   shift
    bootrun &quot;$@&quot;
    ;;
&quot;debug&quot;)
    debug &quot;$@&quot;
    ;;
&quot;run&quot;)
    run &quot;$@&quot;
    ;;
&quot;runalone&quot;)
    runalone &quot;$@&quot;
    ;;
&quot;gencert&quot;)
    gencert &quot;$@&quot;
    ;;
&quot;cli&quot;)
    shift
    cli &quot;$@&quot;
    ;;
*)
    help
    ;;
esac
```

<p>
    其中有一段代码，不难发现是采用<code style="white-space: normal;">java -jar</code>的方式启用了一个远程调试<code style="white-space: normal;">5000</code>端口，当然了这个端口也是可以改的
</p>
<pre class="prism-highlight prism-language-bash">function debug() {
   package &amp;&amp; java -Xdebug -Xrunjdwp:transport=dt_socket,address=5000,server=y,suspend=n -jar target/cas.war
}</pre>
<h3>
   启用调试
</h3>
<pre name="code">build.cmd debug</pre>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/8/201804181524038833264962.png" alt="WX20180418-160630@2x.png"/>
</p>
<h3>
    启用监听
</h3>
<p>
    我这里使用Idea进行演示，参考文章：<a href="http://www.ibloger.net/article/2913.html" target="_blank">IntelliJ IDEA 远程 Debug 调试 Java代码</a>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/8/201804181524039220104831.png" alt="WX20180418-160812@2x.png"/>
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/8/201804181524039231144932.png" alt="WX20180418-161131@2x.png"/>
</p>
<p>
    配置好后，启动debug，如果看到如下您已成功了一半
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/8/201804181524039312214564.png" alt="WX20180418-161432@2x.png"/>
</p>
<h3>
    调试代码
</h3>
<p>
    我挑了<code>QueryDatabaseAuthenticationHandler</code>进行调试，具体调试哪个代码按自己的实际情况。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/8/201804181524039370194248.png" alt="WX20180418-161044@2x.png"/>
</p>
<p>
    该操作在查询数据库认证的时候触发debug，那么我在提交用户名密码之后的，会跳到这里来进行阻塞
</p>
<p>
    <br/>
</p>