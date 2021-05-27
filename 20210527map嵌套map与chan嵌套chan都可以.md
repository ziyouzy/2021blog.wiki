**chan：**  

    https://studygolang.com/articles/18854

**map：**  

    https://blog.csdn.net/boyhandsome7/article/details/79734847

总结下之前一直有所顾虑的问题：  
对于make的具体方式：  

map：  
make(map[string]map[int]string)即可，不用考虑是否需要两层分别进行make  
chan：  
make(chan chan []byte)即可，同样不用去考虑是否需要两层分别进行make  
**暂且把他们都想象成一个“容器”，你或许可以把没有进行过make的“容器内容”放入对应的“容器”，但是从“容器”取出它后，使用的时候就会立刻panic了**