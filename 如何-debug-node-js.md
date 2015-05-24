一直以为nodejs没办法打包，查了官方文档才知道原来也是能debug的。文档[在此](https://nodejs.org/api/debugger.html#debugger_watchers)

## 调试器

V8通过简单的tcp端口实现调试。node通过构建客户端来进行调试。怎么是使用呢？就是在实用`node`命令的时候增加`debug`参数：

    node debug test.js
    < debugger listening on port 5858
    connecting... ok
    break in test.js:1
      1 var x = 5;
      2 var foo = function() {
      3     debugger;
    debug>
