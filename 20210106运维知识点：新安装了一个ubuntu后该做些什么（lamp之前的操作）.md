### 首先确实已经在之前写过很多次这样的文章了，但是随着业务水平的提成，这件事跟随着变化，迭代更新也是很正常的
### 这和代码被一一次的重构也是同样的原因
    1.设置root密码-sudo passwd root

    2.修改apt-get update源

    3.如是vm虚拟机则添加光盘，安装vm——tools

    4.如每次启动Ubuntu都显示System program problem detected，修改一个文件就可以：
    sudo gedit /etc/default/apport  将enabled=1改为enabled=0保存退出即可
    转载于:https://www.cnblogs.com/guodao/p/9702475.htm

    5.可修改字体：
    最近比较喜欢zai_Olivetti-UnderwoodStudio21Typewriter.ttf

    6.如有特殊需要则配置vm的虚拟网络模式(NAT之类的)，不过似乎NAT模式最靠谱
    7.完成了vm的网络配置后再去设置ubuntu宿主机系统的网络配置(固定ip或dhcp)
### 网络配置的详细说明可看文章:
    20210106浅谈vm的虚拟网络环境



