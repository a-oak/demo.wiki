

<!-- toc -->

* [1. 制定任务](#1-制定任务)
* [2. 创建issue](#2-创建issue)
* [3. 创建分支](#3-创建分支)
* [4. 日常开发](#4-日常开发)
* [5. 合并请求](#5-合并请求)
* [6. 分支合并(管理员)](#6-分支合并管理员)
* [7. 关于测试](#7-关于测试)

<!-- toc stop -->



**当前版本库管理员=crackhopper**

# 1. 制定任务

3种类型的任务

* 功能开发(feature-\*)
  需要有新的功能性需求。基于目前的develop的进度进行开发。

* 发布前测试(release-\*)
  develop工作告一段落。基于develop进行测试。

* Bug修复(bugfix-\*)
  在线运营的版本需要调整。或者需要修复bug。

# 2. 创建issue
确定任务后，首先创建issue。在issue里详细描述任务内容。

标题，需要具备一定的描述力。

feature: 列出需要开发的功能列表。

release: 列出需要测试的模块列表。

bugfix: 列出触发bug的详细操作流程。和log以及error信息

# 3. 创建分支
创建issue之后。创建相应的分支。分支由开发者自行创建。

* feature分支：基于develop分支上创建。用来开发新功能。

* release分支：基于develop分支上创建。用来测试发布。

* bugfix分支：基于master分支上创建。用来解决线上存在的bug。


分支命名规则：名称+issue编号。比如：feature-4, bugfix-12

# 4. 日常开发
提交到相应的临时分支上(feature,release,bugfix)。

每次提交前，先在本地pull远端的最新更新。merge好之后提交。

# 5. 合并请求
当分支开发告一段落之后。登录项目后端，创建合并请求。(merge request)。

# 6. 分支合并(管理员)
管理员定期查看merge request。并使用--no-ff的方式，对分支进行合并，并删除原分支。

**合并的准则**
* feature分支：合并到develop分支
* release分支：合并到develop分支和master分支。
* bugfix分支：合并到develop分支和master分支。

# 7. 关于测试
分支merge request之前，要先进行测试再提交merge request。

bugfix, release分支尤其需要测试，尽量保证不引入bug。

分支合并后，也需要在develop和master分支上进行简单测试。具体到时候由我或者朱学长测一下。

测试没问题后，管理员关闭相应的issue。

# 8. 特殊补充和强调

1. 如果一个项目只有一个开发者。那么不必严格按照分支的规划。可以直接在
   develop或master上开发。
2. 如果一个issue由两个人协作，做法如下：
   - 两个人同时开发，那么issue拆分成两个，分别指派，同时分别开始分支。
   - 两个人先后开发，那么一个人开发结束后，指派给另一个人，避免同时开发造成merge conflict。
3. 严禁不和规范的合并分支。如果发现，我会回滚版本库。或者直接丢弃，让
   开发者重新开发。切记切记。
