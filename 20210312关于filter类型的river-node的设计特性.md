如现在准备将crc改为crcfilter，之前的思路是不是错了，更适合的模式应该是：  
不再区分READONLY与NEWCHAN，而是基于无法通过的必须进入Errors管道这一原则  
filter的核心逻辑在于问题数据与Error之间的转化，一旦识别出问题，那么问题的数据只能是原始数据与Error二选一，而不能在接下来的数据流动逻辑中两者并生存  
**同时，不该存在News_NotPass管道**
	