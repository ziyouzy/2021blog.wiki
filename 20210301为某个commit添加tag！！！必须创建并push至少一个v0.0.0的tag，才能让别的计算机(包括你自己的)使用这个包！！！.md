https://blog.csdn.net/th_num/article/details/84289630?utm_term=github%E6%B7%BB%E5%8A%A0tag&utm_medium=distribute.pc_aggpage_search_result.none-task-blog-2~all~sobaiduweb~default-0-84289630&spm=3001.4430

1.获取commit：
git log --pretty=format:"%h %s" --graph

2 . 给指定的commit打Tag：  
git tag -a v3.1.0 9caa751 -m “v3.1.0-android版本”  
git tag -a v3.2.0 9caa752 -m “v3.2.0-android版本”  

3 . 提交tags：git push origin --tags# 将本地所有Tag一次性提交到git服务器
***
共享tag
我们在执行git push的时候，tag是不会上传到服务器的，比如现在的github，创建tag后git push，在github网页上是看不到tag的，为了共享这些tag，你必须这样：
git push origin --tags

**递交(push)tag其实就是共享tag**

### ！！！必须创建并push至少一个v0.0.0的tag，才能让别的计算机(包括你自己的)使用这个包！！！

