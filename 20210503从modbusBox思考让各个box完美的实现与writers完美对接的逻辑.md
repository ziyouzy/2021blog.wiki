目前来说mosbusBox可以不借助ee逻辑  
而对于eventBox与errorBox，后者还算好说，可是前者呢，还是要进行更深入的尝试才行  

chan rn.Event和chan rn.Error虽然在main层不能包含与其对应的相关逻辑  
但是需要在main层创建他们两个的实体，然后作为参数表成员传递给server层(如函数TcpManual(port string, Events chan rn.Event, Errors error))  
在这之后server会把EE的指针自动传递给更下层了，也就是river与river-node层  