目前存在着三种“事件实体”  

    error
    error(warp)
    event
    msgOfclient

有的已经在代码中实现，有的暂时没有  
有一件十分重要的事需要记住，那就是有些“事”是给程序员自己看的，有些“事”是给客户端用户看的  
这并不会区分这个“事”究竟是event还是error  
**但是唯一系统会看的只有一种“事”那就是error(warp)**  

这就是planforfail，notsuccess在我个人代码中的体现