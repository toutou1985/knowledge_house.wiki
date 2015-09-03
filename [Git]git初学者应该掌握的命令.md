# git clone:克隆远程仓库到本地
格式：git clone repository [dictionary]  
example:  
`git clone https://github.com/toutou1985/knowledge_house.wiki.git`  
这个命令会把远程仓库克隆到本地一个名叫knowledge_house.wiki的目录中。  
**如果想克隆到别的名字的目录中，在命令最后加目录名。**    
比如：  
`git clone https://github.com/toutou1985/knowledge_house.wiki.git` knowledge_house_local  

# git add  
git add有以下作用：  
  * 用它开始跟踪新文件
  * 把已经跟踪的在工作区修改过的文件放到暂存区
  * 合并时把有冲突的文件标记为已经解决状态  
  
example:    
  `$ git add hello.txt`  //把hello.txt加到暂存区中（开始跟踪）    
  `$ git add .`  //把新增加的&有修改的所有文件放到暂存区，但是不包括用rm删除的文件    
  `$ git add -u` //只把有过修改的&删除的文件放到暂存区，但是不包括新增加的    
  `$ git add -A` //是[git add .]和［git add -u］的并集，包括：新增加的&有修改的&删除的  

# git commit

# git push

# git rm

# git mv

# git diff:显示各种差分  
1. 工作区和暂存区的查分：  
   `$ git diff`  

2. 工作区和最近一次提交的差分：  
   `$ git diff HEAD`  

3. 暂存区和最近一次提交的差分：  
   ` git diff --staged|cached`  

4. 上次提交和上上次提交的差分  
   ` git diff HEAD HEAD^`  

5. 任意两次提交的差分  
   ` git diff commit1哈希值 commit2哈希值`  

# git status：显示工作区的状态  
格式：git status [选项]  
选项：
* -u[mode], --untracked-files[=mode]  :显示未追踪目录或者文件夹  
mode有以下值：no,all,normal  
no: 不显示没有追踪的文件  
nornal: 显示未追踪的文件夹和文件（不嵌套显示文件夹下的文件）  
all: 显示未追踪文件夹下的未追踪的文件  

# git checkout

# git clean：删除不是管理对象的文件
格式：git clean [选项] [dictionary]   
选项：
* -n  :只是确认
* -f  :强制删除
* -f  :交互模式  
**所谓不是管理对象的文件，就是：未被追踪的文件（untracked files）**  


# git branch

# git reset

# git show

# git log

# git tag

# git fetch

# git pull

# git push

# git remote

# git config

# git help：显示命令的帮助说明
格式： git help 命令名
  比如：  
  `git help add`
