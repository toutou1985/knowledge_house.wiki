1. 复制某文件到剪切版  
`$ pbcopy < ~/.ssh/id_rsa.pub`

2. 将剪贴板的内容粘贴到某个文件里面  
`$ pbpaste > hello.txt`

3. 用ssh命令行连远程服务器  
指定秘密键：  
`ssh -i  ~/karechat-keypair.pem admin@52.68.50.139`
