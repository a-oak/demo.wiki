知识库
=============









<!-- toc -->

* [文档书写](#文档书写)
* [包管理](#包管理)
* [单元测试](#单元测试)
* [常用API模块](#常用api模块)
* [已使用的第三方模块](#已使用的第三方模块)
* [有可能使用的第三方模块](#有可能使用的第三方模块)
* [前端](#前端)
* [后端](#后端)
  * [express](#express)
  * [request](#request)
* [自动化构建](#grunt自动化构建)
* [安全](#安全)
* [一些书籍](#一些书籍)

<!-- toc stop -->


# 文档书写
1. Markdown： http://www.appinn.com/markdown/
2. toc工具： https://www.npmjs.com/package/marked-toc

# 包管理
1. package.json 版本号规则： https://docs.npmjs.com/misc/semver#Ranges
2. peerDependencies : https://docs.npmjs.com/files/package.json#peerdependencies

# 代码质量
## 单元测试
1. 入门介绍：http://www.html-js.com/article/1875
2. mocha: http://mochajs.org/
3. mocha入门：https://cnodejs.org/topic/516526766d38277306c7d277

## 覆盖测试
1. blanket覆盖测试： http://blanketjs.org/

## 编码规范
1. google : https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml
2. jQuery : https://contribute.jquery.org/style-guide/js/
3. 我们使用的：node-style-guide : https://github.com/felixge/node-style-guide
 -【TODO】 部分已有的项目需要维护修改代码，以便符合规范。（慢慢来）
 - https://github.com/felixge/node-style-guide/blob/master/.jshintrc 。
 - https://github.com/jscs-dev/node-jscs/blob/master/presets/node-style-guide.json (这个太严格，不用)

## 文档
1. jsdoc: http://usejsdoc.org/

# 常用API模块
http://nodeapi.ucdok.com/#/api/
1. path
2. fs
3. crypto
4. process
5. util
6. querystring
7. url
8. module.paths

# 已使用的第三方模块
1. moment
2. ms
3. async
4. request
5. minimist
6. node-uuid
7. nodemailer
8. deepcopy
9. deep-equal

# 有可能使用的第三方模块
1. domain
2. hooker: https://github.com/cowboy/javascript-hooker
3. mkdirp: https://github.com/substack/node-mkdirp
4. bluebird
5. underscore


# 前端
1. js跨域：https://jvaneyck.wordpress.com/2014/01/07/cross-domain-requests-in-javascript/
2. jsonp：http://www.cnblogs.com/dowinning/archive/2012/04/19/json-jsonp-jquery.html
3. angularjs：https://docs.angularjs.org/tutorial/step_00
  - concepts : https://docs.angularjs.org/guide/concepts 
  - DI : https://github.com/angular/angular.js/wiki/Understanding-Dependency-Injection
  - 关于DI，后面的设计模式章节，有详细资料。

# 后端

## express
1. 路由映射规则：http://www.open-open.com/lib/view/open1409929982338.html

## request
1. https://github.com/request/request

## mongoose
1. get start: http://mongoosejs.com/docs/index.html
2. schemas: http://mongoosejs.com/docs/guide.html,
  http://mongoosejs.com/docs/schematypes.html
  The permitted SchemaTypes are
  - String
  - Number
  - Date
  - Buffer
  - Boolean
  - Mixed
  - ObjectId
  - Array
3. 

# grunt自动化构建
1. 入门介绍： http://www.gruntjs.net/getting-started
2. 插件书写： http://modernweb.com/2014/05/29/building-your-first-grunt-plugin/
3. 脚手架书写：http://williamwalker.me/blog/levelling-up-with-grunt-project-scaffolding-with-grunt-init.html
4. 脚手架生成工具：https://www.npmjs.com/package/grunt-init-plugin
5. mocha插件的例子：https://github.com/pghalliday/grunt-mocha-test/blob/master/tasks/mocha-test.js ， https://github.com/pghalliday/grunt-mocha-test/blob/master/tasks/lib/MochaWrapper.js

## 使用到的插件
1. mochaTest : https://github.com/pghalliday/grunt-mocha-test
2. jshint : https://github.com/gruntjs/grunt-contrib-jshint, http://jshint.com/docs/options/
3. watch : https://github.com/gruntjs/grunt-contrib-watch
4. copy : https://www.npmjs.com/package/grunt-contrib-copy
5. clean : https://www.npmjs.com/package/grunt-contrib-clean
6. blanket : https://github.com/alex-seville/grunt-blanket
7. jscs: http://jscs.info/overview
8. jsdoc: https://github.com/krampstudio/grunt-jsdoc

# 安全
1. json跨域劫持：http://drops.wooyun.org/papers/42
2. 证书入门：http://kb.cnblogs.com/page/194742/
3. https和SSL：http://www.techug.com/https-ssl-tls
4. .perm .crt .key转换：http://stackoverflow.com/questions/13732826/convert-pem-to-crt-and-key
5. node.js的https：http://blog.fens.me/nodejs-https-server/

## 设计模式
1. 控制反转与依赖注入：http://zhangjunhd.blog.51cto.com/113473/126530
2. 依赖注入：（由 容器/装配器 负责 服务之间的依赖，通过配置文件，运行期耦合）
  - 中文：http://www.cnblogs.com/xingyukun/archive/2007/10/20/931331.html
  - 英文：http://www.martinfowler.com/articles/injection.html

# 一些书籍
node,express,mongodb 合集 链接：http://share.weiyun.com/2dce839b4b216c08d80f8086e1c5dafa （密码：f4zq）
