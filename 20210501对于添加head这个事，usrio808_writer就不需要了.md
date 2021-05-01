usrio808_writer不需要，但是flutterUI_writer就需要，这是为啥呢？  
这是因为flutterUI_writer对面的flutterUI客户端也是我自己设计的东西，而head本身也完全是我自己所设计的规则  
usrio808_writer对面的就不一样了，不是我所设计的东西，不仅仅不需要head，也不需要首先进行authcode总之，这是个别人所设计的东西  
其实核心问题还是在于，并不是所有river在最后都需要实现authcode与head的完完全全是需要看你对接的另一边是个什么  
**如果是river，那么就必须实现head**(我自己目前所设计的server自身内部的数据发送)  
**而如果是自己所设计的经过了网络传输的某种客户端口，那么就必须是authcode+head(我自己目前所设计的server与我自己目前所设计的client的server端数据发送)**  
**如果是别的做的东西，那么就按照别人的规则来，如usrio808(我自己目前所设计的server与别人所设计的client的server端数据发送)**  
