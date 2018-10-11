# 青云AppCenter

[AppCenter](https://appcenter.qingcloud.com/) 是一个**云计算环境中的应用交付与运营管理平台**，同时包含一整套用来开发云应用及云化已有应用的框架。让应用提供商和开发者可以从资源层管理的复杂性中脱离出来，从而更高效地开发、部署、运维及管理所提供的应用，让用户可以便捷地选择需要的应用来构建和管理自身的业务。

# 春松客服上架青云AppCenter

春松客服在QingCloud中，以企业应用的形式存在，任何注册青云账号的企业/个人都可以使用，该应用以下简称**春松客服 on QingCloud**。

文档目录

[面向企业IT人员使用说明书]()
[]()
[]()
[]()


# 面向企业IT人员使用说明书 

## 注册青云账号
登陆[https://www.qingcloud.com/](https://www.qingcloud.com/)，注册账号。
使用新注册账号登陆[青云控制台](https://console.qingcloud.com)，企业账号需要认证。

## 部署“春松客服”

**春松客服 on QingCloud** 应用在青云AppCenter中浏览[企业管理](https://console.qingcloud.com/pek3/apps/browse/)查看。

<img src="https://user-images.githubusercontent.com/3538629/46782869-852efd00-cd5a-11e8-98a0-540ea42ca177.png" width="800" />


### 基本概念

**春松客服 on QingCloud** 的运行机制如下：
![image](https://user-images.githubusercontent.com/3538629/46783676-c1179180-cd5d-11e8-8383-59a6c71034fe.png)


| 概念 | 描述 | 详细介绍 |
| --- | --- | --- | 
| VPC网络 | 专属私有网络 | [链接](https://www.qingcloud.com/products/vpc/) | 
| 公网IP | 弹性的公网IP| [链接](https://www.qingcloud.com/products/eip/) | 
| 负载均衡器 | 将网络请求分发到多个主机上 | [链接](https://www.qingcloud.com/products/loadbalancer/) | 
| Tomcat | 春松客服基于J2EE架构开发，运行春松客服业务功能的计算节点，是通过部署 **春松客服 on QingCloud**提供的 | [链接](http://tomcat.apache.org/) | 
| ElasticSearch | 运行春松客服业务功能的数据检索服务，是通过部署 **春松客服 on QingCloud**提供的 | [链接](https://www.elastic.co/cn/) |
| QingCloud MySQL Plus | 青云AppCenter应用，金融级强一致性、主从秒级切换、双引擎支持的 MySQL 集群 | [链接](https://docs.qingcloud.com/product/database_cache/app_mysql_plus/) |
| Redis Standalone on QingCloud | 青云AppCenter应用，Redis 数据库，基于内存的高效键值存储数据库 | [链接](https://appcenter.qingcloud.com/apps/app-zydumbxo/Redis%20Standalone%20on%20QingCloud) |
| 各种客户端 | 网站，微信，小程序，APP等。春松客服提供Web网页客户端和基于WebSocket的API满足客服接入，同时支持SIP协议的电话接入。| x |

### 创建VPC网络

### 创建负载均衡器

### 创建MySQL Plus for QingCloud

### 创建Redis Standalone for QingCloud

### 创建春松客服

## 使用VPN访问服务

## 计算节点动态伸缩

## 存储节点高可靠性

## 备份与恢复

### 计算节点

### 存储节点

# 面向企业业务人员使用说明书

通过AppCenter部署后，可以快速得到服务实例并获得服务地址，使用浏览器访问。

## 管理员默认账号
打开服务地址后，默认是登录界面，管理员账号信息如下：

```
用户名：admin
密码：admin1234
```
**重要**：第一次登录后，从 【*系统* -> *用户和组* -> *用户账号* -> *admin*(编辑)】 修改密码。

## 使用教程

[官网文档](https://docs.chatopera.com/omni-channel-customer-support-system.html)

# 开源项目地址
春松客服是开源的项目，由Chatopera DevOps 团队维护，可以从项目地址获得更多关于定制开发，增值服务的介绍。

[GitHub链接](https://github.com/chatopera/cosin)