## **提示**: 春松客服 on QingCloud 已经下线，本文档仅作为历史文件存档。

阅读本文需要20分钟，你将学会在青云AppCenter部署春松客服实例。

## 主要内容目录

[青云AppCenter](#青云appcenter)

[春松客服 on QingCloud的特色功能](#春松客服上架青云appcenter)

[版本更新记录](#版本更新记录)

[注册青云账号](#注册青云账号)

[基本概念](#基本概念)

[创建春松客服 on QingCloud的一般步骤](#创建春松客服的一般步骤)

[创建VPC网络](#创建vpc网络)

[创建负载均衡器](#创建负载均衡器)

[创建MySQL Plus for QingCloud](#创建mysql-plus-for-qingcloud)

[创建Redis Standalone for QingCloud](#创建redis-standalone-for-qingcloud)

[创建春松客服](#创建春松客服)

[访问春松客服工作台](#访问春松客服工作台)

[监控/报警](#监控报警)

[动态伸缩](#动态伸缩)

[创建备份](#创建备份)

[恢复备份](#恢复备份)

[删除/从回收站恢复](#删除从回收站恢复)

[管理员默认账号](#管理员默认账号)

[面向企业业务人员使用说明书](#面向企业业务人员使用说明书)

[计费方式](#计费方式)

[开源项目地址](#开源项目地址)

[获得支持](#获得支持)

[服务水平协议](https://github.com/chatopera/cosin/wiki/%E6%9C%8D%E5%8A%A1%E6%B0%B4%E5%B9%B3%E5%8D%8F%E8%AE%AE)

# 青云AppCenter

[AppCenter](https://appcenter.qingcloud.com/) 是一个**云计算环境中的应用交付与运营管理平台**，同时包含一整套用来开发云应用及云化已有应用的框架。让应用提供商和开发者可以从资源层管理的复杂性中脱离出来，从而更高效地开发、部署、运维及管理所提供的应用，让用户可以便捷地选择需要的应用来构建和管理自身的业务。

# 春松客服上架青云AppCenter

[春松客服](https://docs.chatopera.com/omni-channel-customer-support-system.html)在QingCloud中，以企业应用的形式存在，任何注册青云账号的企业/个人都可以使用。

特色功能：

1）一键部署：按需求指定规模，一键完成部署。

2）快速获取：购买后10分钟左右就可以得到稳定的服务。

3）备份/恢复：完成数据的备份或从指定备份恢复。

4）动态伸缩：计算和存储节点支持横向扩容或减少实例。

5）秒级计费：可按小时/月/年购买。

6）高可靠性：通过负载均衡器，多实例方便起停维护。

7）监控/报警：HTTP请求响应时间，JVM使用情况，系统负载等指标随时查看，支持绑定为报警规则，增强服务水平。

# 版本更新记录

| 版本 | 发布日期 | 支持功能 | 已知问题 |
| --- | --- | --- | --- |
| 3.9.0 [链接](https://appcenter.qingcloud.com/preview/app-zdh88kz7) | 2018.10.x | 账号管理，CRM模块，WebIM模块，坐席管理，客服配置，系统监控 | 未支持呼叫中心模块（需要硬件与freeswitch服务的配合） |
| 3.10.0 [链接](https://appcenter.qingcloud.com/preview/app-zdh88kz7) | 2018.12.x | 优化坐席端sockets连接，机器人客服支持动态菜单，机器人客服集成支持Chatopera开发者平台，修复网站渠道设计无法保存 | 未支持呼叫中心模块（需要硬件与freeswitch服务的配合） |





# 面向企业IT人员使用说明书 

## 注册青云账号
登陆[https://www.qingcloud.com/](https://www.qingcloud.com/)，注册账号。
使用新注册账号登陆[青云控制台](https://console.qingcloud.com)，企业账号需要认证。

## 部署“春松客服”

**春松客服** 应用在青云AppCenter中浏览[企业管理](https://appcenter.qingcloud.com/search/category/enterprise)查看，[立即部署](https://appcenter.qingcloud.com/apps/app-zdh88kz7/%E6%98%A5%E6%9D%BE%E5%AE%A2%E6%9C%8D)。

<p align="center">
  <b>春松客服 on QingCloud</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47641180-57daaf80-dba0-11e8-83be-6a2d00471dbc.png" width="800">
</p>


### 基本概念

**春松客服** 的运行机制如下：

<p align="center">
  <b>运行机制</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46783676-c1179180-cd5d-11e8-8383-59a6c71034fe.png" width="800">
</p>


| 概念 | 描述 | 
| --- | --- | 
| VPC网络 |  专属私有网络，[详情](https://www.qingcloud.com/products/vpc/) | 
| 公网IP |  弹性的公网IP，[详情](https://www.qingcloud.com/products/eip/)|
| 负载均衡器 | 即Load balancer，将网络请求分发到多个主机上， [详情](https://www.qingcloud.com/products/loadbalancer/)  | 
| Tomcat | 春松客服基于J2EE架构开发，运行春松客服业务功能的计算节点，是通过部署 **春松客服**提供的， [详情](http://tomcat.apache.org/) |
| ElasticSearch |  运行春松客服业务功能的数据检索服务，是通过部署 **春松客服**提供的，[详情](https://www.elastic.co/cn/) | 
| QingCloud MySQL Plus |  青云AppCenter应用，金融级强一致性、主从秒级切换、双引擎支持的 MySQL 集群，[详情](https://docs.qingcloud.com/product/database_cache/app_mysql_plus/) | 
| Redis Standalone on QingCloud | 青云AppCenter应用，Redis 数据库，基于内存的高效键值存储数据库，[详情](https://appcenter.qingcloud.com/apps/app-zydumbxo/Redis%20Standalone%20on%20QingCloud)  | 
| 各种客户端 | 网站，微信，小程序，APP等。春松客服提供Web网页客户端和基于WebSocket的API满足客服接入，同时支持SIP协议的电话接入。| 
| 动态伸缩 | 调整计算/存储节点的规模 | 
| 备份/恢复 |  在不停机情况下快速备份数据。或从指定备份恢复服务 |

### 创建**春松客服**的一般步骤

部署服务的步骤如下：
* 1）创建VPC网络
* 2）创建负载均衡器
* 3）创建MySQL Plus for QingCloud
* 4）创建Redis Standalone for QingCloud
* 5）部署春松客服
* 6）获取服务地址

下面按照以上顺序进行介绍（文档中使用了北京3区为例，也支持其它区域）：

### 创建VPC网络

进入 [VPC网络](https://console.qingcloud.com/pek3/routers/)，并点击*创建VPC网络*。


<p align="center">
  <b>创建VPC网络</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46784731-d098d980-cd61-11e8-8c4d-be2734897383.png" width="800">
</p>


在该VPC网络中，会自动绑定一个公网IP，该公网IP可供VPN链接服务，使用VPN连接到该VPC网络下的主机。

### 创建负载均衡器

进入 [负载均衡器](https://console.qingcloud.com/pek3/loadbalancers/)，并点击*创建负载均衡器*。

<p align="center">
  <b>创建负载均衡器</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46785060-2ae66a00-cd63-11e8-986f-b29321c46b05.png" width="500">
</p>

此时，可以选择该负载均衡器的类型：【1】公网，【2】私有网络。下面分别介绍不同类型负载均衡器的使用方式。

#### 公网
将负载均衡器接通到互联网，企业主管/坐席人员/访客直接访问春松客服地址。

* 创建公网IP

[公网IP](https://www.qingcloud.com/products/eip/)是青云支持服务暴露到互联网，互联网用户直接访问服务的一种方式。春松客服服务需要公网IP来支持互联网用户访问，春松客服的通信协议有http和websockets。在左侧的导航栏【网络与CDN】中，选择【公网IP】，在主面板中点击【申请】，创建公网IP。

<p align="center">
  <b>创建公网IP</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990414-c137d880-d133-11e8-9c02-5e437ac23cd9.png" width="600">
</p>

创建完成后，可以看到公网IP的地址。

<p align="center">
  <b>查看公网IP地址</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990446-e6c4e200-d133-11e8-8198-55fc1a42c628.png" width="400">
</p>

例如，上图公网IP的地址为 *139.198.15.225*。

<p align="center">
  <b>负载均衡器绑定公网IP</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990588-90a46e80-d134-11e8-9f17-fa20b184c960.png" width="500">
</p>

#### 私有网络
默认情况下服务不暴露到互联网，企业人员使用VPN访问服务，**如果需要暴露给互联网访问，可以通过VPC设置端口映射支持**，映射方法在[访问春松客服工作台](#访问春松客服工作台)中做详细介绍。

<p align="center">
  <b>绑定私有网络</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990604-aa45b600-d134-11e8-967e-ca8623ed810b.png" width="500">
</p>

因为每个VPC网络会默认携带一个公网IP，通过VPC端口映射将*春松客服*服务暴露到互联网上。总之，[公网IP](https://www.qingcloud.com/products/eip/)是使服务支持互联网访问的方式，如果只用私有网络必须通过VPN访问，私有网络能加安全和灵活。可以依据需要灵活选择。

最后，点击**提交**。这时，该负载均衡器还在创建中，界面会更新它的状态，大约2分钟后，该状态会更新为“活跃”，此时，点击该负载均衡器，进入详情页面。

#### 创建监听器

创建负载均衡器后，还需要创建监听器，支持请求分发功能，在负载均衡器详情页面，点击“创建监听器”。

<p align="center">
  <b>负载均衡器</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46785891-c1b42600-cd65-11e8-916e-635b4024cc7e.png" width="600">
</p>


监听器包含很多选项，注意以下项目（部分项目需要点击“显示高级选项”）：

| 项目 | 值 |
| --- | --- |
| 名称 | *自定义* |
| 监听协议 | http |
| 端口 | 80 |
| 负载方式 | 轮询 |
| 会话保持 | 启用 |
| 植入Cookie | *空* |

其它选项保持默认，点击**提交**，然后自动进入到该监听器的详情，此时该监听器并没有作用，需要点击“应用修改”完成更新。

<p align="center">
  <b>监听器</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46788015-c8de3280-cd6b-11e8-87a9-9bc214f3cf4a.png" width="600">
</p>


经过上述步骤，创建了一个VPC网络【cosin-app-dev】；一个负载均衡器【LB1】；一个监听器【cskefu】。在部署**春松客服**应用时，将用到这些资源。

### 创建MySQL Plus for QingCloud

**QingCloud MySQL Plus**是青云官方出品的MySQL服务，在**AppCenter**通过*搜索应用名称*或在应用分类中浏览*数据库与中间件*获得应用链接。

<p align="center">
  <b>浏览应用</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46786669-240e2600-cd68-11e8-8636-7d6f8775377d.png" width="800">
</p>


点击“QingCloud MySQL Plus”，进入应用详情页面。

<p align="center">
  <b>MySQL应用</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46786831-a1399b00-cd68-11e8-89a6-ae5f54e95db3.png" width="800">
</p>

点击“立即部署”，进入部署页面。

<p align="center">
  <b>立即部署</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46786902-dd6cfb80-cd68-11e8-9476-4af1649e688f.png" width="600">
</p>


部署页面有很多选项，主要项目如下：

| 项目 | 值 |
| --- | --- |
| 集群名称 | 自定义，比如 *cskefu.mysql* |
| 描述 | 自定义，可以为空 |
| 版本 | 1.4.4-MySQL-5.7.20-18-NeonSAN | 
| 私有网络 | 选择之前创建好的VPC网络 |
| User | 访问MySQL服务的用户名，比如 *admin* |
| Password | 访问MySQL服务的密码吗，比如 *foobar123* |
| 用户协议 | 点击 ✅ | 

其它项目可使用默认，点击“提交”。然后，自动跳转到该集群详情页面。

<p align="center">
  <b>集群详情</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46787298-d4305e80-cd69-11e8-89a1-0fb6031d645f.png" width="800">
</p>

该服务部署过程大约3~10分钟，**QingCloud MySQL Plus**提供了强大的运维管理功能。

### 创建Redis Standalone for QingCloud

**Redis Standalone on QingCloud**是青云官方出品的Redis服务，在**AppCenter**通过*搜索应用名称*或在应用分类中浏览*数据库与中间件*获得应用链接。

<p align="center">
  <b>Redis应用</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46788098-0ba00a80-cd6c-11e8-9cf1-6a6bf5bf2b2e.png" width="600">
</p>


点击“立即部署”，进入部署页面。

<p align="center">
  <b>部署Redis</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46788231-443fe400-cd6c-11e8-8f99-44c7d98e2d7a.png" width="600">
</p>


部署页面有很多选项，主要项目如下：

| 项目 | 值 |
| --- | --- |
| 名称 | 自定义，比如 *cskefu.redis* |
| 私有网络 | 选择之前创建好的VPC网络 |
| 用户协议 | 点击 ✅ | 

其它项目可使用默认，点击“提交”。然后，自动跳转到该应用详情页面。

该服务部署过程大约2~5分钟，**Redis Standalone on QingCloud**提供了强大的运维管理功能。

<p align="center">
  <b>运维管理</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46788461-b6b0c400-cd6c-11e8-912a-dda9c5a4e220.png" width="800">
</p>

通过**AppCenter管理**页面，查看已部署的应用的状态。

<p align="center">
  <b>管理集群</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46788568-f9729c00-cd6c-11e8-9c20-10489de1961f.png" width="800">
</p>


如图，**cskefu.redis**的状态为*创建中*，**cskefu.mysql**的状态为*等待中*，稍侯一会，它们的状态会更新为*活跃*，此时，二者都处于可用状态，就可以部署**春松客服**了。

### 创建春松客服

**春松客服**是Chatopera出品的智能客服服务，在**AppCenter**通过*搜索应用名称*或在应用分类中浏览*企业管理*获得应用链接。


<p align="center">
  <b>春松客服 on QingCloud</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46789055-2e332300-cd6e-11e8-861a-a5a1762d6b4b.png" width="800">
</p>

点击“立即部署”，进入部署页面。
<p align="center">
  <b>立即部署</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47264930-6f87b780-d552-11e8-9814-9c809bf2f100.png" width="600">
</p>

部署页面有很多选项，主要项目如下：

| 项目 | 值 |
| --- | --- |
| 名称 | 自定义，比如*春松客服* |
| 负载均衡器 | 点击【添加负载均衡器（后端端口80）】，并选择负载均衡器【LB1】，监听器【cskefu】，点击“添加” |
| 网络设置 | 选择之前创建好的VPC网络 |
| QingCloud MySQL Plus | 点击 🔍 , 选择 【cskefu.mysql】 |
| Redis Standalone on QingCloud | 点击 🔍 , 选择 【cskefu.redis】 |

点击“提交”，提交后进入应用详情界面，此时，应用状态为“创建中”。

<p align="center">
  <b>集群详情</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47265075-d4dca800-d554-11e8-92b9-ae514d584b26.png" width="800">
</p>

稍侯3~5分钟，状态更新为“*活跃*”，服务状态更新为“*正常*”，代表服务已经部署完成。

<p align="center">
  <b>集群状态</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46789764-dc8b9800-cd6f-11e8-96e0-46845af58c5d.png" width="800">
</p>


此前，在部署参数中，选择了一种简单的模式，ElasticSearch和Tomcat的节点各有一个，如上图，其IP分别为*192.168.0.7*和*192.168.0.6*。稍后介绍访问**春松客服工作台**。

## 访问春松客服工作台

根据负载均衡器的类型(*公网*或*私有网络*)，访问方式有所不同。

### 公网
如果在**创建负载均衡器**时，选择【公网】，那么在该负载均衡器中查看IP地址。

<p align="center">
  <b>负载均衡器IP</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46991142-3822a080-d137-11e8-97a2-fe21bf84db65.png" width="800">
</p>

使用浏览器打开 *http://139.198.15.225* ，就可以看到 **春松客服工作台** 登陆页面，该系统此时只有一个账号，并且是管理员，该管理员账号用户名为 *admin*，密码为 *admin1234*。

如果该负载均衡器绑定为私有网络，按如下方法访问 **春松客服工作台** 。

### 私有网络
* 安装并配置VPN客户端

VPC网络为私有网络，借助青云提供的VPN文档，用户可以安装VPN客户端，访问该VPC下的主机服务（**除绑定公网IP外**）。

[青云VPN帮助与文档](https://docs.qingcloud.com/product/network/vpn.html#guide-vpn)。

* 获得负载均衡器IP地址

在负载均衡器页面，查看IP地址，然后从浏览器打开*http://{{IP}}*，就可以访问**春松客服工作台**。

<p align="center">
  <b>负载均衡器IP</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46992284-e9c3d080-d13b-11e8-9eb6-1f9b86d95491.png" width="800">
</p>


#### 私有网络映射公网访问地址

当负载均衡器为【私有网络】类型时，可以通过将负载均衡器IP映射到VPC网络公网IP上。从左侧导航栏进入【网络与CDN】，选择【VPC网络】。查看VPC网络公网IP。

<p align="center">
  <b>VPC网络公网IP</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46992373-58089300-d13c-11e8-866f-f515a06aa32d.png" width="800">
</p>

点击进入详情页面，选择【管理配置】。

<p align="center">
  <b>管理配置</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46992401-7b334280-d13c-11e8-8e6d-cf4e2b7340a2.png" width="800">
</p>

点击*添加规则*。

<p align="center">
  <b>添加端口转发规则</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46992625-9488be80-d13d-11e8-84e9-17e20087b3f6.png" width="800">
</p>

| 项目 | 值 |
| --- | --- |
| 名称 | 自定义，比如*春松客服* |
| 协议 | TCP |
| 源端口 | 自定义，比如 *80* | 
| 内网IP | 即负载均衡器IP |
| 内网端口 | 80, 固定值 |

提交后，点击【应用修改】，使变更生效，然后从浏览器打开*http://{{负载均衡器公网IP:源端口}}*，就可以访问**春松客服工作台**。
该系统此时只有一个账号，并且是管理员，该管理员账号用户名为 *admin*，密码为 *admin1234*。

### 春松客服坐席工作台
<p align="center">
  <b>春松客服坐席工作台</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46790478-a222fa80-cd71-11e8-8561-566b68afe4a0.png" width="800">
</p>

更为详细的[使用说明](#面向企业业务人员使用说明书)。

## 监控/报警

**春松客服**支持强大的运维管理工具。

<p align="center">
  <b>集群管理菜单</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46789637-83236900-cd6f-11e8-89bd-63382772ea5e.png" width="800">
</p>


比如，HTTP的请求响应时间

<p align="center">
  <b>HTTP响应时间</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46790661-05149180-cd72-11e8-90b3-8dd857bd67b0.png" width="800">
</p>


## 动态伸缩

在集群详情页面，点击“新增节点”，按照需求选择新增*ElasticSearch*或*Tomcat*节点，或在应用基本属性进入菜单，选择*扩容集群*。

**增加Tomcat节点可以增加坐席/访客连接的数量，ElasticSearch能增加联系人，客户，服务小结检索的速度。**

<p align="center">
  <b>扩容集群</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46791849-9127b880-cd74-11e8-8051-e95a118c0491.png" width="500">
</p>

增加一个节点大约需要5分钟。

删除节点时，勾选目标节点，点击“删除”。

<p align="center">
  <b>删除节点</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46791486-d7304c80-cd73-11e8-806e-5e982f48e44c.png" width="800">
</p>

删除一个节点大约需要5分钟。

**【注意】动态伸缩会自动重启服务，造成服务间断，请在业务低峰时间段操作。**

## 备份与恢复

### 创建备份

**为保证数据一致性，以下操作最好是停止集群后操作。**

首先创建春松客服备份：

<p align="center">
  <b>创建春松客服备份</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47265104-4a487880-d555-11e8-8ff8-93967dfd830e.png" width="800">
</p>


然后在**QingCloud MySQL Plus**和**Redis Standalone on QingCloud**的应用中，也创建备份。
**春松客服**, **QingCloud MySQL Plus**和**Redis Standalone on QingCloud**都备份后，得到相应的三个**备份链ID**，这三个ID为一组，代表了服务在同一个时刻的全状态，**IT管理员需要将这组备份链ID记录下来**。

### 恢复备份

首先，决定恢复哪一组备份链ID，然后按照

**QingCloud MySQL Plus** -> **Redis Standalone on QingCloud** -> **春松客服**

的顺序恢复备份。

<p align="center">
  <b>恢复备份</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47265122-a01d2080-d555-11e8-9632-a8a91414bd7e.png" width="800">
</p>

**【注意】恢复备份会自动重启服务，造成服务间断，请在业务低峰时间段操作。**

# 删除/从回收站恢复

如果决定删除春松客服应用集群，需要**依次**删除**QingCloud MySQL Plus**，**Redis Standalone on QingCloud**，**春松客服**和**负载均衡器**。被删除的资源会进入回收站，并且在两个小时后彻底删除。

在删除的过程中，在未删除**负载均衡器**， **VPC**网络和**公网IP**的情况下，**春松客服**服务是可以恢复的，恢复的顺序是**QingCloud MySQL Plus**，**Redis Standalone on QingCloud**和**春松客服**。

<p align="center">
  <b>从回收站恢复</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47012747-9b342780-d177-11e8-9b72-d38499353108.png" width="800">
</p>

# 面向企业业务人员使用说明书

通过AppCenter部署后，可以快速得到服务实例并获得服务地址，使用浏览器访问。

## 管理员默认账号
打开服务地址后，默认是登录界面，管理员账号信息如下：

```
用户名：admin
密码：admin1234
```
**重要**：第一次登录后，从 【*系统* -> *用户和组* -> *用户账号* -> *admin*(编辑)】 修改密码。

<p align="center">
  <b>修改管理员密码</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/47635080-b4cd6a00-db8e-11e8-80ab-54053e82d983.png" width="800">
</p>

## 使用教程

[官网文档](https://docs.chatopera.com/omni-channel-customer-support-system.html)


## 计费方式

*春松客服 on QingCloud*的价格按照【服务费】+【资源费】的方式，服务费是Chatopera团队开发、维护和技术支持的费用，资源费是青云基础设施的费用。

服务费可选择按小时/月/年支付，按年支付最划算。

<p align="center">
  <b>服务费</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990738-5a1b2380-d135-11e8-9bda-de16026cd3c2.png" width="800">
</p>

资源费可以通过青云的[价格计算器](https://www.qingcloud.com/pricing/#/MySQLPlus)预估消费，青云支持多种类型充值，获取发票。

至此，本教程完结。

# 开源项目地址
春松客服是开源的项目，由Chatopera DevOps 团队维护，可以从项目地址获得更多关于定制开发，增值服务的介绍。

[GitHub链接](https://github.com/chatopera/cosin)

# 获得支持

## 工单
如果在使用过程中，遇到任何问题，通过【青云工单】联系我们，在控制台右上角的菜单中选择【创建工单】。

<p align="center">
  <b>创建工单</b><br>
  <img src="https://user-images.githubusercontent.com/3538629/46990946-2f7d9a80-d136-11e8-99b2-826adf49a6d6.png" width="600">
</p>

## 售前咨询/交流

<p align="center">
  <b>春松客服QQ交流群：185659917， <a href="https://jq.qq.com/?_wv=1027&k=5I1cJLP" target="_blank">点击链接加入群聊</a></b><br>
  <img src="https://user-images.githubusercontent.com/3538629/44917177-432d9700-ad6a-11e8-9420-46b0281073e6.png" width="200">
</p>
