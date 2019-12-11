View 

1.设置window样式theme或requestWindowFeature（notitle）需要在Activity.setContentView()之前。因为这里会加载这些信息。其实我们平时requestWindowFeature()设置的值就是在这里通过getLocalFeature()获取的；而android:theme属性也是通过这里的getWindowStyle()获取的。

2.Activity. onContentChanged(),即setContentView()或者addContentView()方法执行完毕时就会调用该方法。