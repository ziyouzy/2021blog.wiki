### 在phpMyAdmin目录下libraries目录中config.default.php文件并打开
### 找到此选项$cfg['AllowArbitraryServer'] = false;
### 将false改为true 补充： 如果登录的是本地服务器，那么登录的时候可以把服务器一栏留空。
### 但是如果你操作的是服务器则很可能需要使用vi文本编辑软件，必须进行字段的搜索操作，请看如下文章：
    http://c.biancheng.net/view/636.html