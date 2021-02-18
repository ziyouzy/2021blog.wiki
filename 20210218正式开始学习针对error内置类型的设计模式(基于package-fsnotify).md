不说废话先上代码：  
https://github.com/fsnotify/inotify.go中定义了与之相关十分重要的两个结构体：

    // Watcher watches a set of files, delivering events to a channel.
    type Watcher struct {
        Events   chan Event
        Errors   chan error
        mu       sync.Mutex // Map access
        fd       int
        poller   *fdPoller
        watches  map[string]*watch // Map of inotify watches (key: path)
        paths    map[int]string    // Map of watched paths (key: watch descriptor)
        done     chan struct{}     // Channel for sending a "quit message" to the reader goroutine
        doneResp chan struct{}     // Channel to respond to Close
    }

    // NewWatcher establishes a new watcher with the underlying OS and begins waiting for events.
    func NewWatcher() (*Watcher, error) {
        // Create inotify fd
        fd, errno := unix.InotifyInit1(unix.IN_CLOEXEC)
        if fd == -1 {
            return nil, errno
        }
        // Create epoll
        poller, err := newFdPoller(fd)
        if err != nil {
            unix.Close(fd)
            return nil, err
        }
        w := &Watcher{
            fd:       fd,
            poller:   poller,
            watches:  make(map[string]*watch),
            paths:    make(map[int]string),
            Events:   make(chan Event),
            Errors:   make(chan error),
            done:     make(chan struct{}),
            doneResp: make(chan struct{}),
        }

        go w.readEvents()
        return w, nil
    }

可以看到Watcher结构类的内部字段包含一个名为Errors的chan Event,在New函数中只进行了初始化工作，除此之外没有别的动作  
**这里发现个新的知识点：将某个数据管道化的命名规范，其实只要后面加个“s”即可，就如Errors**  

接下来再看范例中的使用方式：  

    watcher, err := fsnotify.NewWatcher()
    if err != nil {log.Fatal(err)}
    defer watcher.Close()

    done := make(chan bool)
	
    go func() {
        for {
            select {
            case event, ok := <-watcher.Events:
                if !ok {
                    return
                }
                log.Println("event:", event)
                if event.Op&fsnotify.Write == fsnotify.Write {
                    log.Println("modified file:", event.Name)
                }

            case err, ok := <-watcher.Errors:
                if !ok {
                    return
                }
                log.Println("error:", err)
            }
        }
    }()


    err = watcher.Add("/tmp/foo")
    if err != nil {
        log.Fatal(err)
    }
    <-done

可以看到有很多我的signal设计模式的影子，这样做的目的是在于更加方便统一管理实时生成的error，从而设计某个类似“主线程”的携程统一管理所有的error(s)或者signal(s)  
可以把这个select所在的携程想象成这个“主线程”，又可以看出，如果你自己想设计自己的“主线程”，select结构是他的核心，其他的内置类型或组件并没有用到太多，目前看上去也不是很复杂  
同时还有一点就是，**这个“主线程”绝对不会是main主线程（入口线程/真正的主线程）**，但是他一定是**存在于main中的**，这样整体项目才算是有了合格的设计框架  

watchr结构类最主要的两个内部字段是“Events   chan Event”与“Errors   chan error”，处理他们的时候则是如下的结构：  

    go func() {
        for {
            select {
            case event, ok := <-watcher.Events:
            case err, ok := <-watcher.Errors:
        }
     }

首先解决为什么有两个返回值的疑惑：  
Errors是如下结构：make(chan error)，也就是说，再select的大括号内去case任何一个管道都可以返回两个值，只不过第二个可以省略罢了，这并不需要程序员自己去实现  

其实是这样的，发送者可以通过close 关闭一个信道，接受者可以按如下方式来接收：

    //如果信道被关闭或者指向了nil , 这 OK 就是  false
    case v  ,  ok  := <-c

懂了吧
好的接下来咱们继续聊之后得设计模式，也就是select所在的携程大概会是个什么样子：  

    go func() {
        for {
            select {
            case err, ok := <-Errors
            case signal, ok := <-Signals
        }
     }

需要设计好Error与Siganl的区分工作，这也是现在进行对river-node重构的核心工作
我的Signals逻辑地位上其实等同于fsnotify大佬的Evnets，让我们来看下Events数据结构，看看有什么值得借鉴的地方
他存在于github.com/fsnotify/fsnotify.go中

    type Event struct {
        Name string // Relative path to the file or directory.
        Op   Op     // File operation that triggered the event.
    }

    type Op uint32

    // These are the generalized file operations that can trigger a notification.
    const (
        Create Op = 1 << iota
        Write
        Remove
        Rename
        Chmod
    )

    func (op Op) String() string {
        // Use a buffer for efficient string concatenation
        var buffer bytes.Buffer

        if op&Create == Create {
            buffer.WriteString("|CREATE")
        }
        if op&Remove == Remove {
            buffer.WriteString("|REMOVE")
        }
        if op&Write == Write {
            buffer.WriteString("|WRITE")
        }
        if op&Rename == Rename {
            buffer.WriteString("|RENAME")
        }
        if op&Chmod == Chmod {
            buffer.WriteString("|CHMOD")
        }
        if buffer.Len() == 0 {
            return ""
        }
        return buffer.String()[1:] // Strip leading pipe
    }

你还别说这设计模式还真有点意思，首先是

    Create Op = 1 << iota

这是位掩码表达式，是个独立的知识点，具体情况：

    https://blog.csdn.net/xuduorui/article/details/78653895

先不需要研究位掩码表达式，只需要继续研究Event的数据结构，其实他也已经很抽象了，只不过只有一个int形式的常量确实有些无法描述完整的内容  
**因此除了常量字段Op之外，还有个string名称可以用来用来标识是哪个“东西”发出的这个常量**  

    Name string // Relative path to the file or directory.

对于fsnotify来说，这里返回的是文件变动所在的路径  
**“Relative path”翻译成中文是“相对路径”**
对于我的signal其实也很具有借鉴意义，名称该不该是各个river-node所包含的“UniqueId”呢？很有可能


