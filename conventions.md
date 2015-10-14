

<!-- toc -->

* [1 新人必读](#1-新人必读)
  * [1.1 代码规范](#11-代码规范)
  * [1.2 DRY准则](#12-dry准则)
* [2 分支规范](#2-分支规范)
  * [2.1 常设分支](#21-常设分支)
  * [2.2 辅助性分支](#22-辅助性分支)
  * [2.3 提交规范](#23-提交规范)
* [3 关于wiki](#3-关于wiki)

<!-- toc stop -->



# 1 新人必读

## 1.1 代码规范

    // 1. 缩进是两个空格
    
    // 2. 使用分号
    
    // 3. 大括号在行尾
    if (true) {
      console.log('winning');
    }
    
    // 4. 调用链的规范
    //    a. 每行一次调用
    //    b. 注意回调函数的写法
    User
      .findOne({ name: 'foo' })
      .populate('bar')
      .exec(function(err, user) {
        return true;
      });
    
    // 5. 变量名
    //    首字母小写，之后不同单词用大写区分
    var adminUser = db.query('SELECT * FROM users ...');
    
    // 6. 类名
    //    类名首字母大写 （注意区分 类 和 函数）
    function BankAccount() {
    }
    
    // 7. 常量
    //    常量均大写
    var SECOND = 1 * 1000;
    function File() {
    }
    File.FULL_PERMISSIONS = 0777;
    
    // 8. Object / Array 声明
    //    短的写在一行，长的每行用逗号结尾
    var a = ['hello', 'world'];
    var b = {
      good: 'code',
      'is generally': 'pretty',
    };
    
    // 9. 使用 === 操作符 
    //    注* === 即会判断类型，又会判断结果。
    var a = 0;
    if (a !== '') {
      console.log('winning');
    }
    
    // 10. 不要扩展内置对象
    
    // 11. 对条件变量的命名
    //     直观，描述性命名
    var isValidPassword = password.length >= 4 && /^(?=.*d).{4,}$/.test(password);
    if (isValidPassword) {
      console.log('winning');
    }
    
    // 12. 尽早返回
    //     避免if嵌套过深
    function isPercentage(val) {
      if (val < 0) {
        return false;
      }
    
      if (val > 100) {
        return false;
      }
    
      return true;
    }
    
    // 13. 不要嵌套闭包
    //     避免callback hell
    
    // 14. 使用斜线注释

## 1.2 DRY准则

**什么是DRY?**

[点这里看链接](http://zh.wikipedia.org/wiki/%E4%B8%80%E6%AC%A1%E4%B8%94%E4%BB%85%E4%B8%80%E6%AC%A1)

**如何做到DRY?**

-   行数多的函数，按照功能拆分成小函数

-   小函数的设计准则
    -   功能明确
    
    -   功能独立
    
    -   函数接口易懂易用

**注意**

准则不是绝对的。如果在性能问题、或时间紧迫的情况下，可以稍微违背DRY原
则。但一般情况请遵守准则，方便开发和维护。

**新人的要求**

1.  从历史版本中checkout一个版本
2.  完成一个完善的功能
3.  由熟练的开发者审阅代码，保证代码一定程度上的DRY准则。

# 2 分支规范

主要参考文章：
<http://www.ruanyifeng.com/blog/2012/07/git.html>

## 2.1 常设分支

1.  master
    
    这个分支用来发布。
    
    要求：
    
    1.  功能完善到一个阶段
    
    2.  每次develop功能告一段落时，merge develop分支，打tag

2.  develop
    
    这个是开发版本的分支。用来合并feature-\*分支（关于feature分支见下一节）
    
    要求：
    
    1.  新的功能开发好(在feature分支上)，merge到该分支。
    
    2.  这个分支要保持最新的进度。

    3.  新的功能规划，从这个分支创建feature分支。

    4.  日常开发在对应的feature分支上开发

**注意：以后远端版本库只长期保留这两个分支。**

**注意：在master分支merge的时候一定只用--no-ff参数开关，避免merge是fastforward**

## 2.2 辅助性分支

1.  bugfix-\*
    
    这个分支从master上创建。
    
    用于解决紧急的bug问题。
    
    解决之后要从develop, master分别合并该分支。
    
    使用结束后，删除该分支

2.  release-\*
    
    这个分支从develop分支创建
    
    在发布到master前，先发布到这个分支，并在这个分支上内测。
    
    确认没问题则发布。
    
    有问题则更改问题，同时合并到master和develop分支。
    
    使用结束后，删除该分支

3.  feature-\*
    
    这个分支用来规划功能性开发。每个此类分支代表完整的一套功能。
    
    参与功能开发的开发者从相应的分支checkout，在自己的本地开发。
    
    开发结束时，merge到develop分支。同时删除该分支。

## 2.3 提交规范

1. 概要中要简单描述完成的功能。不要写与提交无关的事情。如果开发的功能
   太小无法描述，请写足够多的代码再提交，不要增加无意义的提交。

2. 如果一次性提交的功能比较多，要写成列表形式。

3. 禁止向版本库提交一下内容：
   如果发现，则远端分支直接删除，开发者重新建分支开发。
   - log文件
   - 二进制测试文件

4. 每次提交，需要在提交的最后，引用相关的issue。完成一个issue的时候，
   提交规范如下：
   > closes #1 完成xx功能
   > fixes #2 修复xxx问题

5. issue完成，测试成功后，发起pull request。

6. 在pull request中也引用相应的issue。

# 3 关于wiki

wiki的书写，由crackhopper负责。

