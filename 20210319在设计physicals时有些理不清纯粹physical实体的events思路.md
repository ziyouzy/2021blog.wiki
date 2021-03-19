Physical是一个接口，物理节点门都会将他实现，如：

    DI_USRIO808，DO_USRIO808，以及以后的WSD，ZNDB，UPS等等

其实把他想想成net.Conn就好理解了，之前我是这么处理net.Conn的：

    reSpoon := make([]byte, 4096)
    for {
        select{
        case <-p.stop:
            return
        default:
            resLen, err := p.sources.Read(reSpoon)
	    if (err != nil)&&(err !=io.EOF) {
                p.Errors <-NewError(USRIO808CLIENT_READCONNERR,p.UniqueId,"",
                fmt.Sprintf("调用net.Conn.Read()时发生错误，错误内容:%s",err))
                continue
            }	

            if err == io.EOF {
                p.hbRaws <- struct{}{}
                continue
            }

            p.hbRaws <- struct{}{}
            fmt.Println("reSpoon[:resLen]:",reSpoon[:resLen])
            p.prefliterRaws <- reSpoon[:resLen]
        }
    }

和net.Conn最大的区别不是一个是我的自定义类型，另一个是内置类型，而是net.Conn是被“传入至此”的，而不是像Physical一样“在此创建”的  
但是者并不影响他们理应遵循的使用方式：  
说白了，其实就是net.Conn遇到了问题也只会返回一个error类型，我自己所设计的event无法适配进入net.Conn结构  
换个角度说，client_usrio808里面用到了net.Conn对象，可以比作net.Conn是client_usrio808的下一层，而这个net.Conn对象并没有实现Errors&Events响应模式  
所以我自己**一旦也设计到了这一层(对象)，比如Physiacl，也同样不应该让他拥有Errors&Events响应模式**  
这样以来整体显得更加优雅！  