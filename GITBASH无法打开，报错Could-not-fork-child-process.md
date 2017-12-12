右键快捷打开Git Bash here失败，提示： 
Error: Could not fork child process: Resource temporarily unavailable (-1). 
DLL rebasing may be required; see ‘rebaseall / rebase –help’.

解决方法： 
1. 安装路径下C:\Program Files\Git\bin\sh.exe能启动git客户端。 
2. 打开cmd,输入regedit打开注册表。找到目录中[HKEY_CLASSES_ROOT＼Directory＼Background＼shell \ git_shell \ command],值为C:\Program Files\Git\git-bash.exe。替换成C:\Program Files\Git\bin\sh.exe。

使用regedit打开注册表




闪退：
1. Copy the dll to another directory 
2.Rebase the copy using the commands above 
3.Replace the original dll with the copy.
具体是进入Git安装目录
如C:\Program Files\Git\usr\bin
将 msys-2.0.dll拷贝到上一级目录，
然后在原来的usr\bin目录下执行下面命令
rebase -b 0x76000000 ..\msys-2.0.dll
rebase -b 0x30000000 ..\msys-2.0.dll
然后再拷贝回去替换这个DLL文件。