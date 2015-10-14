

<!-- toc -->

* [项目结构介绍](#项目结构介绍)
* [需求规划](#需求规划)
* [架构规划](#架构规划)
* [附加内容补充](#附加内容补充)

<!-- toc stop -->


# 项目结构介绍
基础的项目（所有人必须掌握，主要由我来设计开发，单元测试也会安排做下去）
- ligle-util
- ligle-engine
- ligle-db
- ligle-model
- ligle-midware

扩展的项目（熟悉基础工作的，可以参与研发addon和model）
- ligle-plugin-globals
- ligle-model-member
- ligle-addon-captcha
- ligle-addon-permission

书写模板项目（编写addon的模板）
- ligle-addon-template 

# 需求规划
**里程碑0.4** (deadline 暂定 11月1日)
未分配的任务，等讨论分配一下
1. 基于用户模块的完善（model开发）
   1. 点赞
   2. 评论
   3. 收藏
2. 全面单元测试。
3. 自动化grunt。最好把CI也做了。
4. 命令行工具。通过询问自动生成初始化项目。
5. 数据库工具。blob工具。测试数据脚本书写。备份工具。迁移工具。
6. 平台部署测试。
7. https的支持+OAuth认证。
8. mongoose研究。最好能替换掉ligle-db。ligle-model的相关依赖也得修改。
9. 基于用户模块的开发（model开发）
   1. 登陆锁定
   2. 好友
   3. 消息系统
   4. 积分系统

**里程碑0.5** 
1. 支付系统
2. 聊天系统
3. 前端系统化设计、集成

# 架构规划
1. 把member的前端和路由都做成模块。（支持建立独立RESTful服务器）
2. 重构plugin结构，使用信号来触发。
3. 把1&2总结，整个网站慢慢变成全组件式。

# 附加内容补充
单元测试相关网站：
http://www.html-js.com/article/1875
http://mochajs.org/

browserless测试需要的工具：
http://phantomjs.org/
