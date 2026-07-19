# [解决:git push error: failed to push some refs to](https://www.cnblogs.com/whel0923/p/10782246.html)

出现错误的原因是github中的README.md文件不在本地代码目录中。

也就是说我们需要先将远程代码库中的任何文件先pull到本地代码库中，才能push新的代码到github代码库中。

使用如下命令：**git pull --rebase origin master**

然后再进行上传: **git push -u origin master**

# gitee码云push报错：git@gitee.com: Permission denied (publickey). fatal: Could not read from remote

第一次用gitee和git，一直在报错，改了一整天的错误，终于好了。
到最后一步push的时候报错了，最终用以下方法解决。

$ ssh-keygen -t rsa -C “XXXXXXX@XXX.com”
后面改成你的gitee注册或绑定的邮箱。
会有要你输入文件位置和两次密码，不用输入，直接回车回车回车就行。

$ ssh-agent -s

把ssh密钥添加到码云
打开C盘–>用户–>你的用户名–>找到.ssh文件夹。找到id_rsa.pub（日过有多个用最新的那个），用记事本打开，复制整个文本粘贴到gitee（点头像，进入gitee设置面板，SSH设置，将复制的文本粘贴到公钥，标题会自动生成，然后点击添加，根据提示输入密码就可以了。）

4. $ ssh -T git@gitee.com


5. 然后再push就OK啦！解决！

