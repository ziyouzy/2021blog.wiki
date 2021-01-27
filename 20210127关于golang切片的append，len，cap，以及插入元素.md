首先来看下append函数的例子：  

    func TestSlice(t *testing.T) {
	var numSlice []int  
	fmt.Printf("%v  len:%d  cap:%d  ptr:%p\n", numSlice, len(numSlice), cap(numSlice), numSlice)
        for i := 0; i < 10; i++ {  
            numSlice = append(numSlice, i)  
            fmt.Printf("%v  len:%d  cap:%d  ptr:%p\n", numSlice, len(numSlice), cap(numSlice), numSlice)  
        }  
    }

    === RUN   TestSlice
    []  len:0  cap:0  ptr:0x0
    [0]  len:1  cap:1  ptr:0xc00001a150
    [0 1]  len:2  cap:2  ptr:0xc00001a160
    [0 1 2]  len:3  cap:4  ptr:0xc0000143a0
    [0 1 2 3]  len:4  cap:4  ptr:0xc0000143a0
    [0 1 2 3 4]  len:5  cap:8  ptr:0xc00001c180
    [0 1 2 3 4 5]  len:6  cap:8  ptr:0xc00001c180
    [0 1 2 3 4 5 6]  len:7  cap:8  ptr:0xc00001c180
    [0 1 2 3 4 5 6 7]  len:8  cap:8  ptr:0xc00001c180
    [0 1 2 3 4 5 6 7 8]  len:9  cap:16  ptr:0xc000060180
    [0 1 2 3 4 5 6 7 8 9]  len:10  cap:16  ptr:0xc000060180
    --- PASS: TestSlice (0.00s)
    PASS
    ok      command-line-arguments  0.002s

由此可知：  
首先切片的空值形式是一个独立的存在，除了len和cap都为0之外，pr的值也为0  
**0x0是16进制的0，指针的值真的是实实在在的“0值”**  
此外比较重要的是在于cap为0，当第一次对切片进行append操作时cap由0变为1，这和之后的2变4，4变8，8变16是完全不一样的，**不是乘法关系**，但是也不用太在意这种细枝末节上的逻辑实现  
不过当cap大于1024时，每次增长幅度会缩小为4分之1，同时对于不同的数据类型（int、string），拱廊内置的相关逻辑实现也是不一样的  
感觉有点tcp阻塞控制的影子，但是他没有cap自动减少的内置业务逻辑实现  

**然后说说copy函数**  
通过copy函数可以更加完善的理解“数组是切片的底层”这一设计模式，可以充分避免因为不理解他而造成的问题：  
首先是错误的复制方式：  

    func main() {  
        a := []int{1, 2, 3, 4, 5}  
        b := a  
        fmt.Println(a) //[1 2 3 4 5]  
        fmt.Println(b) //[1 2 3 4 5]  
        b[0] = 1000  
        fmt.Println(a) //[1000 2 3 4 5]  
        fmt.Println(b) //[1000 2 3 4 5]  
    }

这样一来a和b都会指向共同的底层数组从而造成各类问题，正确的方式如下：

    func main() {  
        // copy()复制切片  
        a := []int{1, 2, 3, 4, 5}  
        c := make([]int, 5, 5)  
        copy(c, a)     //使用copy()函数将切片a中的元素复制到切片c  
        fmt.Println(a) //[1 2 3 4 5]  
        fmt.Println(c) //[1 2 3 4 5]  
        c[0] = 1000  
        fmt.Println(a) //[1 2 3 4 5]  
        fmt.Println(c) //[1000 2 3 4 5]  
    }

区别很类似与浅拷贝和深拷贝的区别  

**接下来是另一个重点，切片的插入操作**  
官方给出了官方的操作方式：  
    func main() { 
        s := []int{1,2,3,4,6,7}
        s1 :=append(s[:4])    //(：index)，s1是一个新的独立切片，但是他和s共享一个底层数组
        s2 :=append([]int{},s[4:])    //(index：)//s1是一个新的独立切片，这样写就不会共享底层数组了
        s1 =append(s1,5)//这样操作会覆盖s1与s的底层数组：
        **如果在此打印s：{1，2，3，4，6，7}变为了{1，2，3，4，5，7}但是无所谓，因为不会影响之后的操作**
        s =append(s1,s2)
        **底层数组依然会被进行覆盖操作，如果在此打印s：{1，2，3，4，5，7}变为了{1,2,3,4,5,6,7}**
    }

    
最后是删除的方式：  
    func main() { 
        s := []int{1,2,3,4,6,7}
        s1 :=s[:4](：index)
        s2 :=s[5:](index+1：)


