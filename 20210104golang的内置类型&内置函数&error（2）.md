### 继续聊内置函数和error
### 其实内置类型有个共通的特性，那就是golang内置类型和内置函数是不需要引入包直接可用的
# 内置函数和内置类型的区别在于，内置函数不能被type
### 而error则可以，因此似乎可以把error，int，string归类为一类
### 不过他的fmt.Printf("type: %T\n",err)打印结果还是比较特殊的：
    type: *errors.errorString
### 但是他终归不是XXX.x的格式，所以不能把他归类为自定义类型
### 而从他的本体上看：
    type  error interface{
	Error() string
    }
### 和int,string等的不同之处在于他是个接口，他不是内置函数或这内置类型，而是个内置接口

### 接下来是内置函数
append --向数组，slice里添加元素，返回新的数组，slice
delete --删除map里对应key的value值
close --关闭通道
new -- 分配内存，主要用来分配值类型如int，struct，返回指向type的指针
make -- 分配内存，返回type本身（只用于slice，map，chan）
painc -- 抛出异常，与recover连用
recover -- 捕获异常
copy --用于复制和连接slice，返回复制的数目
len -- 来求长度，比如string、array、slice、map、channel ，返回长度