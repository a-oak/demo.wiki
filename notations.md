开发相关的总结
============



<!-- toc -->

* [webpack](#webpack)
* [babel](#babel)

<!-- toc stop -->


# webpack
1. entry可以配置多入口。需要用对象来配置。会生成多个入口。
2. 下面这个插件会提取公共库代码，非常有必要。

 ```js
  new webpack.optimize.CommonsChunkPlugin('common', 'common.js'),
```

3. 不识别的后缀在`resolve.extensions`选项里面添加。

4. 引用不到的第三方库，在`resolve.modulesDirectories`选项添加。可以把
   代码的根目录加到里面去。

   ***注意！！***虽然`resolve.root`也可以让你方便的引用目录下的文件()。
   但是这个东西和webpack的Hot Module Replacement功能冲突。这个问题我找
   了好久才定位到这里，估计是个bug。总之，不要使用`resolve.root`。

5. entry中的这种选项

   ```js
webpack-dev-server/client?http://localhost:8080
```

   实质上代表的就是webpack-dev-server这个模块下client子模块。问号及其
   后面的在脚本中用如下的变量引用`__resourceQuery`。这个问题一开始也困
   扰我好久，看不懂这个entry是什么鬼。其实就是一个被自动挂载启动的模块，
   参数通过?传递。

6. 模块加载的时候，尽量使用AMD的风格，异步加载。这样子，webpack会对代
   码进行code splitting。

 ```js
require(['module'],function(module){})
```
   如果全部按照Node的require写法，那么代码将全部一次性加载，这样不好，有
   性能问题。（另一个方法是用CommonJS的`require.ensure`，但不如直接用AMD
   的写法）。注意，这两种require的方式，都是webpack自动支持的。

7. 所谓的chunkFile就是一个js分成几部分来加载。

8. 和react配合的有，react-hot-loader

9. 和express配合的有，webpack hot midware

10. hot reload的时候，output里面的publicPath很重要。必须要设定对了。

# babel
1. 设定多个文件编译的时候，利用grunt的expand功能。

 ```json
  files: [{
    expand: true,
    cwd: 'app',
    src: ['**/*.es6.js'],
    dest: 'app',
    ext: '.js'
}]
```
