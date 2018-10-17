# 清除浮动

### 浮动的由来

`float`属性设置的缘由是实现“文字环绕图片”的效果，因此浮动的本质是由两个点支撑，`浮动元素`和其参考的`行框盒子`。

### 浮动的破坏性

父容器塌陷，并对后续元素造成尽可能多的环绕影响


### 浮动的克星`clear`

clear使元素本身盒子的边不与**前面的**浮动元素相邻


### 拯救父容器的坍陷，清除浮动的最佳实践

- 父容器触发`BFC`
  
  ```
  <style>
    .parent {
        overflow: hidden
    }
  </style>  
    
  <div class="parent">
    <img src = "xxx" style="float: left;" />
    <p>xxx</p>
  </div>  

  ```


- 父容器使用伪类after的clear
  
  ```
  <style>
    .parent::after {
        clear: both;
        content: '';
        display: block;
    }
  </style>  
    
  <div class="parent">
    <img src = "xxx" style="float: left;" />
    <p>xxx</p>
  </div>  

  ```