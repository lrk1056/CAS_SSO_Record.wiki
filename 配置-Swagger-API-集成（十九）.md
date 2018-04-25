<p>
    CAS利用Swagger自动生成API文档。生成的文档支持所有CAS端点和REST API。
</p>
<p>
    CAS与Swagger的集成非常的简单，只需要一步就能完成。
</p>
<h3>
    pom.xml配置依赖
</h3>
<pre class="prism-highlight prism-language-markup">&lt;dependency&gt;
  &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
  &lt;artifactId&gt;cas-server-documentation-swagger&lt;/artifactId&gt;
  &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h3>
    测试
</h3>
<p>
    以下Swagger端点可用于分析和测试API：
</p>
<table>
    <thead>
        <tr class="firstRow">
            <th>
                描述
            </th>
            <th>
                网址
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                Swagger API规范
            </td>
            <td>
                <code>https://sso.example.org/cas/v2/api-docs</code>
            </td>
        </tr>
        <tr>
            <td>
                Swagger UI
            </td>
            <td>
                <code>https://sso.example.org/cas/swagger-ui.html</code>
            </td>
        </tr>
    </tbody>
</table>
<p>
    访问：https://cas.server.com:8443/cas/v2/api-docs
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524466839607191.png" alt="WX20180423-144022@2x.png"/>
</p>
<p>
    访问：https://cas.server.com:8443/cas/swagger-ui.html
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524466866671678.png" alt="WX20180423-144131@2x.png"/>
</p>
<h3>
    这么简单的配置，我为什么要单独的写一篇文章介绍呢？
</h3>
<p>
    第一个原因是，直观的感受到cas为我们开放的具体接口都在那个位置<br/>
</p>
<p>
    第二个原因是，因为我在实际开发中，遇到过这么一个问题。
</p>
<p>
    在cas-server项目中，控制台打印了一些错误信息，我根据这个日志输出的Java类或者方法，在Idea工具中始终搜索不到，在依赖包中也没有找到相关线索。
</p>
<p>
    这很郁闷。为什么能打印，就是找不到相关类在哪儿？
</p>
<p>
    于是根据swagger-api提供的线索，找到相关java类，然后导入依赖就能解决了。
</p>
<h4>
    比如：debug查找createTicketGrantingTicket方法在那个jar包中。
</h4>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524468058979107.png" alt="WX20180423-150658@2x.png"/>
</p>
<p>
    第一步：根据tags值&nbsp;ticket-granting-ticket-resource 转换成 ticketGrantingTicketResource
</p>
<p>
    第二步：在下载的5.2.x解压的包中搜索。
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524468194211451.png" alt="WX20180423-151233@2x.png"/>
</p>
<p>
    第三步：找到该java文件在那个目录下
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524468224515440.png" alt="WX20180423-151211@2x.png"/>
</p>
<p>
    第四步：导入同文件名一样的cas依赖包
</p>
<pre class="prism-highlight prism-language-markup">&lt;dependency&gt;
    &lt;groupId&gt;org.apereo.cas&lt;/groupId&gt;
    &lt;artifactId&gt;cas-server-support-rest&lt;/artifactId&gt;
    &lt;version&gt;${cas.version}&lt;/version&gt;
&lt;/dependency&gt;</pre>
<p>
    第五步：在Idea工具中，就能查找到相关位置进行debug调试了
</p>
<p>
    <img src="https://github.com/X-rapido/CAS_SSO_Record/blob/master/assets/images/19/201804231524468297399507.png" alt="WX20180423-151414@2x.png"/>
</p>
<h3>
    参考链接
</h3>
<p>
    <a href="http://https://swagger.io/" target="_blank">https://swagger.io/</a>
</p>
<p>
    <a href="http://www.ibloger.net/article/3017.html" target="_blank" textvalue="SpringBoot如何优雅的使用Swagger">SpringBoot如何优雅的使用Swagger</a>
</p>
<p>
    <a href="https://apereo.github.io/cas/5.2.x/integration/Swagger-Integration.html" target="_blank">https://apereo.github.io/cas/5.2.x/integration/Swagger-Integration.html</a><br/>
</p>
<p>
    <br/>
</p>