**事件捕获**
点击一个button，事实上是先点击的document，然后事件传递到button，而且不会在button停下，button如果有子元素，就会继续往下走，最后再一次回传到document。
![](https://images0.cnblogs.com/blog/294743/201312/07132637-3ecf3bb32e3b45968f27d21bf1fe3aa5.png)