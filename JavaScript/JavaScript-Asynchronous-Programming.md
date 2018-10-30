# JavaScript异步编程

> 异步是处理现在与将来之间的联系

### 常用方式
--------

#### Callback

--------
#### Promise

> Promise的发展从早期百家争鸣到`jQuery.Deferred`到`Promise/A+`再到`ES6的标准化`，它的出现使异步编程流程化，可视化，解决了地狱回调的嵌套问题。核心理念是一个代表未来的占位，这个位置上的任务初始化状态为`pending`，将来的回调只能使其变化一次，`resolved`或者`rejected`，亦或是一直pending不变。



核心方法
  
  + prototype
    - then
    - catch
    - finally
  + static
    - resolve
    - reject
    - all
    - race


缺点

  - 无法取消
  - 无法双向通信(对比Generator)


polyfill

  - [Stefan Penner大神的es6-promise](https://github.com/stefanpenner/es6-promise#readme)
  - [简易版之我的轮子](https://github.com/janeluck/AwesomeNote/wiki/Building-Promise-From-Scratch)



  
--------







#### Generator
  - thunk
  - co

--------
### async/await
  








### 参考链接

- [facebook-regenerator](https://github.com/facebook/regenerator)
- [JavaScript忍者秘籍](https://book.douban.com/subject/30143702/)
- [你不知道的JavaScript(中卷)](https://book.douban.com/subject/26854244/)

