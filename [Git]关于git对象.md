## 概述  
* Git中有4种基本的对象类型，组成了Git更高级的数据结构。  
* 在 .git/objects目录中存储了所有的对象，用以下命令可以查看：  
`$find .git/objects/  -type f`  
* 所有的对象是用一个40个字符（40-digit）的对象名来索引的(键值对)。  
  这个对象名是通过对对象内容做sha1哈希计算得来的。
* 每个对象都包括：类型，大小，内容三部分。  

## 分类  
1. blob:用来存储文件数据，通常是一个文件。    
2. tree:每个tree代表了一个目录信息，包含了对此目录下的blobs的引用。  
3. commit:没个commit记录了一次提交的所有元数据。  
   每次提交只指向一个tree，用来标记项目某一个特定时间点的状态。   
   元数据包括：如指向的tree，父commit，作者、提交者、提交日期、提交日志等。   
4. tag:用于给某个上述类型的对象指配一个便于开发者记忆的名字, 通常用于某次commit。  

## 为了便于理解Git基本对象用到的命令  
1. git cat-file 哈希值:用来查看Git基本对象。  
   常用选项：   
   -t:查看类型。  
   -p:查看内容。  
   -s:查看大小。 
2. git hash-object  文件名:查看文件的哈希值。  

3. git show 哈希值：查看某个哈希值（SHA1值）对应的对象的内容。    


## 参考URL
[Git对象类型（Object types）](http://www.cnblogs.com/liyropt/archive/2012/12/11/2812194.html)  
[GIT对象模型](http://gitbook.liuhui998.com/1_2.html)  