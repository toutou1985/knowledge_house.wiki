# git clone:克隆远程仓库到本地
格式：git clone repository [dictionary]  
example:  
`git clone https://github.com/toutou1985/knowledge_house.wiki.git`  
这个命令会把远程仓库克隆到本地一个名叫knowledge_house.wiki的目录中。  
**如果想克隆到别的名字的目录中，在命令最后加目录名。**    
比如：  
`git clone https://github.com/toutou1985/knowledge_house.wiki.git` knowledge_house_local  

# git add

# git commit

# git push

# git rm

# git mv

# git diff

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
**所谓不是管理对象的文件，就是：未被追踪的文件（未被add的文件）**  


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

