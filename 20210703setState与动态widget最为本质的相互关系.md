如下范例(点击后计数器自增)

    onPressed:()=>setState(()=> ++_counter,),

也就是说setState()一般情况下都是在onPressed或onChange内部被调用和使用，或者说“用到”的。  
当执行完++_counter这一事件后，包裹_counter的动态widget就会立刻整体刷新