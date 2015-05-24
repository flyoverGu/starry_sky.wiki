一直以为nodejs没办法打包，查了官方文档才知道原来也是能debug的。文档[在此](https://nodejs.org/api/debugger.html#debugger_watchers)

## 调试器

V8通过简单的tcp端口实现调试。node通过构建客户端来进行调试。怎么是使用呢？就是在实用`node`命令的时候增加`debug`参数：

    > node debug test.js
    < debugger listening on port 5858
    connecting... ok
    break in test.js:1
      1 var x = 5;
      2 var foo = function() {
      3     debugger;
    debug>

node的调试器没有提供全部node命令，但是简单的命令像：下一步和进入函数等还是有的。通过在源码中声明`debugger`，进行打断点。
看我写的一个例子：

    1 var x = 5;
    2 var foo = function() {
    3     debugger;
    4     console.log('in foo');
    5     console.log(x);
    6 }
    7 x ++;
    8 console.log('out foo');
    9 foo();

我看断点设置在第三行，然后执行`node debug test.js`

    node debug test.js
    < debugger listening on port 5858
connecting... ok
break in test.js:1
  1 var x = 5;
  2 var foo = function() {
  3     debugger;
