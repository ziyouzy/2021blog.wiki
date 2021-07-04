ChangeNotifier与Provider似乎都可以用来实现状态共享的，文章中还提到了InheritedWidget对对比着聊聊他们  

首先可以明确的是ChangeNotifier是flutter内置的原生组件，属于包flutter/material.dart  
而Provider是第三方程序员基于原生组件InheritedWidget实现的用于实现状态共享的第三方package  

这篇介绍InheritedWidget的文章很不错：

    https://book.flutterchina.club/chapter7/inherited_widget.html