# git clone:克隆远程仓库到本地
格式：git clone repository [dictionary]  
example:  
`git clone https://github.com/toutou1985/knowledge_house.wiki.git`  
这个命令会把远程仓库克隆到本地一个名叫knowledge_house.wiki的目录中。  
**如果想克隆到别的名字的目录中，在命令最后加目录名。**    
比如：
>   git clone https://github.com/toutou1985/knowledge_house.wiki.git knowledge_house_local   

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

git add的取消命令:  
`$ git rm --cached file_name`  
`$ git rm -r --cached directory_name`  

[git add参考URL](http://qiita.com/YusukeHigaki/items/06e38eec96387d408780)  

# git commit：把暂存区的内容提交到git仓库  

# git push：将本地分支推送到远程分支  
**用法举例**  
1. 将本地分支推送到远程分支：指定分支名  
   `$ git push origin 本地分支名[:远程分支名]`  
   //远程分支名可以省略，如果不存在就新建。  
2. 删除远程分支  
   `$ git push origin --delete 远程分支名`  
   or  
   `$ git push origin :远程分支名`  
   //省略本地分支名，则表示删除指定的远程分支。因为等同于推送一个空的本地分支到远程分支。  

**关联本地和远程分支：**git branch --set-upstream my_branch origin/my_branch

# git rm：从暂存区里和工作区里删除文件  
  格式：git rm [选项] 文件名  
  
  常用的选项有:   
  -f  //即使暂存区有变化也强制删除        
  --cached //只是从暂存区删除，不从工作区删除     
  -r //递归删除目录里面的内容   
  -n //不执行删除，只是确认(相当于预演...)   
  
  **用法举例**
  1. 不用任何选项，从暂存区和工作区删除文件：  
  `$ git rm hello.txt`    
  这个操作的恢复操作可见checkout的说明  

  2. 只是从暂存区里面删除  
  `$ git rm --cached hello.txt`  

  3. 用-r选项递归删除文件夹下的内容  
  假设存在一下文件夹结构：  
  he/  
    hello.txt  
    hello2.txt  
    he2/  
       hello3.txt   
  执行以下命令，会嵌套删除he文件夹下的文件  
  `$ git rm -r he`  
  用以下命令可以恢复：  
  `$ git checkout HEAD .`      


# git mv:移动文件／重命名      
  example:    
  `git mv hello.txt hello_bk.txt`  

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

# git checkout:切换分支／恢复文件    
**切换分支的用法举例**  
1. 在本地由一个分支切换到另一个分支：  
   `$ git checkout 分支名`  
2. 新建并切换到新分支：  
   `$ git checkout -b 分支名`  
3. 将远程分支拉到本地并跟踪：  
   `$ git checkout --track origin/远程分支名`  
   or  
   `$ git checkout -b 本地分支名  origin/远程分支名`   
4. 指定commit号新建并切换到一个分支:  
   `$ git checkout -b branch_name commitID`      

**恢复文件的用法举例**    
1. 从暂存区恢复（可以简单的理解为重新下载的意思）  
   例如用rm命令把hello.txt删掉了：  
   `$ rm hello.txt`  
   这个时候想恢复，用以下命令：  
   `$ git checkout -- hello.txt`    

2. 从git管理区（git仓库）恢复  
   例如用git rm命令把hello.txt删掉了：  
   `$ git rm hello.txt`  
   这个时候想恢复的话，可以用以下一个命令:  
   `$ git checkout HEAD hello.txt`  
   也可以用以下两个命令：  
   ` git reset HEAD hello.txt`  
   ` git checkout [--] hello.txt`    

# git clean：删除不是管理对象的文件
格式：git clean [选项] [dictionary]   
选项：
* -n  :只是确认
* -f  :强制删除
* -f  :交互模式  
**所谓不是管理对象的文件，就是：未被追踪的文件（untracked files）**  


# git branch:新建，追踪分支等操作。
**用法距离**  
1. 追踪远程分支  
   利用git push命令将本地分支推送到远程:  
   `$ git push origin 本地分支名:远程分支名`  
   此时直接执行git push的话是不可用的。  
   **需要执行以下命令来让本地分支跟踪远程分支**：  
   `$ git --set-upstream-to=origin/远程分支名  本地分支名`
   以上命令输出为:
   > Branch master_8 set up to track remote branch master_8 from origin.   

# git reset：将暂存回退  
1. 将文件add之后进入暂存区之后的回退取消操作；  
   `$ git reset HEAD 文件名`  //取消某个文件的add操作  
   `$ git reset HEAD`  //取消所有暂存文件的回退操作  

2. git reset --hard|soft|mixed|merge|keep commit值或HEAD：  
   将当前分支重设（reset）到指定的commit或者HEAD(HEAD是**默认**，即最新的一次提交)   
   * --soft:暂存区和工作区中的内容不作任何改变，仅仅把HEAD指向commit。
     这个模式的效果是，执行完毕之后，自从commit以来的所有改变都会显示在git status的"changes to be committed".  

   * --hard:重设暂存区和工作区中的内容，并把HEAD指向commit。  
     自从commit以来的修改都被丢弃。    

   * --mixed:仅仅重置暂存区，不重置工作区。**这个模式是默认模式。**  

### git reset应用场景举例
1. 回滚最近几次commit，并把这几次commit放到叫做topic的branch上去。  
   `$ git branch topic`  
   `$ git reset --hard HEAD^^`  
   `$ git checkout topic`  

2. 永久删除最后几个commit  
   `$ git reset --hard HEAD~3`

3. 回滚最后一次commit  
   `$ git reset --soft HEAD^`  
   `$ git commit -a -c ORIG_HEAD`  
   //commit命令中的-c commit或-C commit 意思是那意境提交的commit对象中的信息（作者，提交者，注释，时间戳等）提交.  
   **ORIG_HEAD指向git reset --soft执行之前的HEAD;pull和merge操作时，指向执行前的HEAD**  

4. 回滚git add操作
   `$ git add a.txt b.txt`  
   `$ git reset`  

5. 回滚merge和pull操作  
   `$ git pull`  
   pull的时候重现了冲突    
   `$ git reset --hard`    
   `$ git pull . topic`  
   没有产生冲突  
   `$git reset --hard ORIG_HEAD`  

6. 在被污染的工作区中回滚merge或者pull  
   `$git pull`    
   没有发生冲突  
   `git reset --merge ORIG_HEAD`     
   //重设暂存区但是不清除工作区  

7. reset单独一个文件  
   `$ git reset -- a.txt`  


[git reset: 参考URL](http://blog.csdn.net/hudashi/article/details/7664464)

# git revert：撤销某次操作  
格式: `git revert commit号`  
作用：撤销某次操作,而且这次操作之前和之后的commit和history都会保留, 并把这次撤销操作作为最新的一次提交    
 
# git merge  

[git merge参考](http://qiita.com/LOUIS_rui/items/8e66f6f8f1a536830081)  

# git cherry-pick


# git show

# git log:查看提交历史纪录相关的信息 
1. 查看提交历史纪录：    
   格式： git log [-p] [-n] [--graph] [--since=日期|--after=日期] [--until=日期|--before=日期] [--author=] [--committer=]  
   example:    
   `$ git log`  
   `$ git log -p`  
   `$ git log -2`  
   `$ git log -2 -p`  

2. 查看特定某个文件的提交纪录    
   格式：git log -p 文件名  
   `$ git log -p hello.txt` 

3. 查看提交区间的提交纪录--双点  
   格式： git log 分支1..分支2  
   功能：选出在分支2但是不在分支1中的提交  
   example:  
   `$ git log master..dev`

4. 查看提交区间的提交纪录--三点   
   格式： git log [--left-right] 分支1...分支2   
   功能： 选出被两个分支中的一个包含但又不被两者同时包含的提交  
   example:    
   `$ git log --left-right master...dev` 

5. 多点   
    


# git tag

# git fetch

# git pull

# git push：把本地的更改推送到远程  
示例:   
`$git push -u origin honban_server_3.0_tel_certify_20151023:honban_server_3.0_tel_certify_20151023`   
把本地的名为honban_server_3.0_tel_certify_20151023的分支推送到远程。   
-u 选项表示自动追踪（pull push的时候不用指定分支，直接用git pull和git push就行） 

# git remote

# git config

# git help：显示命令的帮助说明
格式： git help 命令名
  比如：  
  `git help add`