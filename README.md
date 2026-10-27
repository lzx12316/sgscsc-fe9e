# 水果蔬菜商城

> 🎓 **计算机毕业设计 · 水果蔬菜商城**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/10.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>水果蔬菜商城</h1>
<h2>项目概述</h2>
<p>本项目名为“水果蔬菜商城”，是一个基于 Java Spring Boot 框架与 Vue.js 前端技术构建的综合性电商平台管理系统。鉴于当前版本仅包含后台管理端（vue-integrated 模式），核心目标是为平台管理员及商家提供高效、稳定的商品管理与订单处理环境。系统主要涵盖果蔬商品分类管理、品牌维护、用户与商家信息管理、订单全流程监控、在线客服沟通以及通知公告发布等关键业务模块。适用人群主要为电商运营人员、店铺管理者及系统维护人员。技术架构采用前后端分离设计，后端依托 Spring Boot 生态体系，结合 MyBatis-Plus 实现数据持久层操作，使用 Druid 作为数据库连接池以保障高并发下的性能稳定性，旨在通过模块化设计提升系统的可维护性与扩展性。</p>
<h2>技术架构</h2>
<p>本项目采用经典的前后端分离架构，虽前台页面暂未纳入本次交付范围，但后端服务已完全就绪，支持 RESTful API 交互。</p>
<p><strong>后端技术栈：</strong></p>
<ul>
<li><strong>核心框架</strong>：基于 Spring Boot 快速构建微服务基础，集成 <code>spring-web</code>、<code>spring-webmvc</code> 处理 HTTP 请求，利用 <code>spring-tx</code> 和 <code>spring-aop</code> 实现事务管理与面向切面编程，确保业务逻辑的原子性与安全性。</li>
<li><strong>持久层框架</strong>：选用 MyBatis-Plus 作为 ORM 框架，简化 CRUD 操作，提高开发效率；底层依赖 <code>spring-jdbc</code> 进行数据库交互。</li>
<li><strong>数据库连接池</strong>：采用 Alibaba Druid 连接池，具备强大的监控功能和高效的资源管理能力，能有效应对商城场景下的频繁数据库访问。</li>
<li><strong>测试框架</strong>：集成 JUnit 进行单元测试，保障代码质量。</li>
</ul>
<p><strong>前端技术栈：</strong></p>
<ul>
<li>基于 Vue.js 框架构建后台管理界面，采用组件化开发模式，通过路由配置 <code>/news</code>, <code>/orders/:status</code>, <code>/yonghu</code> 等路径实现单页应用（SPA）导航，确保用户体验流畅。</li>
</ul>
<p><strong>数据库设计要点：</strong></p>
<ul>
<li>数据模型围绕电商核心实体展开，包括商品（remaishangpin）、分类（shangpinleibie）、品牌（pinpai）、用户（yonghu）、商家（shangjia）、订单（orders）、评论（discussremaishangpin）、论坛帖子（forum/news）及配置信息（config）。各表之间通过外键或业务 ID 关联，形成完整的数据闭环。</li>
</ul>
<h2>功能模块</h2>
<p>根据后台路由配置及控制器列表，系统功能模块划分为以下核心部分：</p>
<h3>1. 商品管理体系</h3>
<ul>
<li><strong>热销商品管理 (<code>/remaishangpin</code>)</strong>：负责上架、下架、编辑热销果蔬商品的基本信息、价格及库存。</li>
<li><strong>商品分类管理 (<code>/shangpinleibie</code>)</strong>：定义和维护商品的层级分类结构，如叶菜类、根茎类等。</li>
<li><strong>品牌管理 (<code>/pinpai</code>)</strong>：录入和管理合作品牌或自有品牌信息，用于商品归属标识。</li>
</ul>
<h3>2. 交易与订单中心</h3>
<ul>
<li><strong>订单管理 (<code>/orders/:status</code>)</strong>：实时监控订单状态（待支付、已发货、已完成等），支持订单详情查看、状态流转及异常处理。</li>
<li><strong>购物车服务 (<code>CartController</code>)</strong>：后端接口支持购物车数据的增删改查，为前台选购提供数据支撑。</li>
<li><strong>收货地址管理 (<code>AddressController</code>)</strong>：维护用户的收货地址信息，确保配送准确性。</li>
</ul>
<h3>3. 内容与互动社区</h3>
<ul>
<li><strong>通知公告 (<code>/news</code>, <code>/newstype</code>)</strong>：发布平台公告、促销信息及新闻文章，并支持新闻类型分类管理。</li>
<li><strong>系统简介 (<code>/systemintro</code>)</strong>：配置平台介绍文案，展示在后台首页或相关说明页面。</li>
<li><strong>商品评论管理 (<code>/discussremaishangpin</code>)</strong>：审核和管理用户对热销商品的评论内容，维护社区氛围。</li>
<li><strong>论坛管理 (<code>/forum</code>)</strong>：维护论坛板块及帖子内容，促进用户交流。</li>
</ul>
<h3>4. 用户与服务管理</h3>
<ul>
<li><strong>用户管理 (<code>/yonghu</code>)</strong>：查看、编辑、禁用普通注册用户信息。</li>
<li><strong>商家管理 (<code>/shangjia</code>)</strong>：管理平台入驻商家的资质与信息，支持多商家运营模式。</li>
<li><strong>在线客服 (<code>/chat</code>)</strong>：提供即时通讯功能接口，处理用户咨询与售后问题。</li>
<li><strong>系统配置 (<code>/config</code>)</strong>：动态修改系统参数，如网站名称、Logo、联系方式等全局设置。</li>
</ul>
<h3>5. 基础支撑服务</h3>
<ul>
<li><strong>文件上传 (<code>FileController</code>)</strong>：支持图片、文档等静态资源的上传与管理。</li>
<li><strong>通用接口 (<code>CommonController</code>)</strong>：提供字典查询、验证码生成等公共基础服务。</li>
</ul>
<h2>用户角色与权限</h2>
<p>根据截图所示的登录入口（admin）及菜单结构，本阶段主要聚焦于<strong>超级管理员</strong>角色的权限体系。由于未提供普通用户或商家的独立登录界面截图，且明确标注“是否有前台: 否”，故仅描述后台可见的角色权限。</p>
<p><strong>超级管理员 (Admin)</strong>
拥有系统的最高权限，可访问所有后台路由及功能模块。具体权限如下：</p>
<table>
<thead>
<tr>
<th align="left">功能模块</th>
<th align="left">对应路由/控制器</th>
<th align="left">权限描述</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>首页概览</strong></td>
<td align="left"><code>/index</code> (隐含)</td>
<td align="left">查看系统运行状态、关键数据统计图表。</td>
</tr>
<tr>
<td align="left"><strong>商品管理</strong></td>
<td align="left"><code>/remaishangpin</code>, <code>/shangpinleibie</code>, <code>/pinpai</code></td>
<td align="left">新增、修改、删除、查询热销商品、分类及品牌信息。</td>
</tr>
<tr>
<td align="left"><strong>订单管理</strong></td>
<td align="left"><code>/orders/:status</code></td>
<td align="left">查看所有状态订单，执行发货、退款、关闭订单等操作。</td>
</tr>
<tr>
<td align="left"><strong>用户管理</strong></td>
<td align="left"><code>/yonghu</code></td>
<td align="left">查询注册用户列表，重置密码，冻结/解冻账号。</td>
</tr>
<tr>
<td align="left"><strong>商家管理</strong></td>
<td align="left"><code>/shangjia</code></td>
<td align="left">审核商家入驻申请，管理商家基本信息及状态。</td>
</tr>
<tr>
<td align="left"><strong>内容管理</strong></td>
<td align="left"><code>/news</code>, <code>/newstype</code>, <code>/systemintro</code></td>
<td align="left">发布/编辑通知公告，管理新闻分类，修改系统简介文本。</td>
</tr>
<tr>
<td align="left"><strong>互动管理</strong></td>
<td align="left"><code>/discussremaishangpin</code>, <code>/forum</code></td>
<td align="left">审核商品评论，删除违规内容；管理论坛帖子。</td>
</tr>
<tr>
<td align="left"><strong>客服管理</strong></td>
<td align="left"><code>/chat</code></td>
<td align="left">查看历史聊天记录，回复用户咨询。</td>
</tr>
<tr>
<td align="left"><strong>系统设置</strong></td>
<td align="left"><code>/config</code></td>
<td align="left">修改站点基本配置，如标题、版权信息等。</td>
</tr>
<tr>
<td align="left"><strong>注册管理</strong></td>
<td align="left"><code>/register/*</code></td>
<td align="left">管理注册流程相关配置或查看注册日志（视具体实现而定）。</td>
</tr>
</tbody></table>
<p><em>注：普通用户和商家角色在前台或独立门户中的具体权限，因当前版本无前台界面且未提供相关截图，根据现有信息无法确定其详细操作边界，此处不予列举。</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>高度集成的后台管控能力</strong>：项目采用 Vue-Integrated 模式，将前端视图直接嵌入后端工程或通过统一网关部署，减少了跨域问题和部署复杂度，特别适合中小型电商团队的快速迭代与维护。</li>
<li><strong>完善的电商业务闭环</strong>：从商品供给（品牌、分类、SKU）到交易履约（订单、地址、购物车），再到售后服务（评论、客服、退货），构建了完整的垂直领域电商管理链条，针对“水果蔬菜”这一高频消费品特性，强化了时效性内容的管理（如通知公告）。</li>
<li><strong>灵活的配置驱动机制</strong>：通过 <code>ConfigController</code> 和 <code>SystemIntro</code> 模块，实现了非技术人员即可在线修改系统关键参数和展示内容，降低了运维门槛。</li>
<li><strong>健壮的技术底座</strong>：选用 Druid 连接池配合 MyBatis-Plus，在保证高性能数据库读写能力的同时，提供了丰富的 SQL 监控手段，便于排查慢查询和优化系统瓶颈。</li>
</ol>
<h2>部署环境</h2>
<p>为确保项目正常运行，需准备以下软件环境：</p>
<ol>
<li><strong>Java 运行环境</strong>：</li>
</ol>
<ul>
<li>JDK 1.8 或更高版本（推荐 JDK 8 或 JDK 11，以兼容 Spring Boot 版本）。</li>
</ul>
<ol start="2">
<li><strong>数据库服务</strong>：</li>
</ol>
<ul>
<li>MySQL 5.7 或 8.0+。</li>
<li>需导入项目配套的 SQL 脚本以初始化表结构和基础数据。</li>
</ul>
<ol start="3">
<li><strong>构建工具</strong>：</li>
</ol>
<ul>
<li>Maven 3.6+：用于后端项目的依赖管理和打包编译。</li>
</ul>
<ol start="4">
<li><strong>前端环境</strong>：</li>
</ol>
<ul>
<li>Node.js v14.x 或 v16.x：用于安装 npm 包及启动 Vue 开发服务器或生产构建。</li>
<li>NPM/Yarn：包管理工具。</li>
</ul>
<ol start="5">
<li><strong>Web 容器</strong>：</li>
</ol>
<ul>
<li>Tomcat 8.5+ 或内置 Spring Boot 嵌入式 Tomcat。</li>
</ul>
<ol start="6">
<li><strong>其他依赖</strong>：</li>
</ol>
<ul>
<li>Git：用于代码版本控制。</li>
<li>IDE：IntelliJ IDEA 或 Eclipse（用于后端开发），VS Code（用于前端开发）。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>后台管理端</h3>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="后台-登录页"></a></p>
<h4>后台-订单管理</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-订单管理"></a></p>
<h4>后台-果蔬商品评论</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台-果蔬商品评论"></a></p>
<h4>后台-商家</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="后台-商家"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台首页"></a></p>
<h4>后台-通知公告</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-通知公告"></a></p>
<h4>后台-系统简介</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-系统简介"></a></p>
<h4>后台-用户</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-用户"></a></p>
<h4>后台-在线客服</h4>
<p><a href="https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="后台-在线客服"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 水果蔬菜商城 |
| 运行截图 | 本文 9 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github](https://geekcode.top/archives/%E6%B0%B4%E6%9E%9C%E8%94%AC%E8%8F%9C%E5%95%86%E5%9F%8E?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
