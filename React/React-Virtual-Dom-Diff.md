# React VDom Diff算法思路
   

 两棵树转换的最小编辑距离本来的时间复杂度是O(n^3)，React通过三个方法降到O(n)  

   1. 逐级同层比较
   2. 不同类型的节点直接替换
   3. 添加key用作唯一标识



### 应用

- 设置有效的key
- 多通过css类控制显示隐藏，而不是dom节点的添加删除
- 尽量避免大规模的碎片更新



#### 参考链接

- [虚拟DOM Diff算法解析](http://www.infoq.com/cn/articles/react-dom-diff)
- [React List Diff](http://www.ayqy.net/blog/react-list-diff/)
- [更新机制实现原理](https://github.com/purplebamboo/blog/issues/3)