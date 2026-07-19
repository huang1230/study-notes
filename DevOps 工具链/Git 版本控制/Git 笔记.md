# 版本控制

​	一个完整大型项目的构建与开发，都是需要一个团队合作完成的，每个人分工不同。同时，每个人负责的岗位也会被其他人替代，在项目开发人员更新迭代的同时，为了确保整个项目中以往开发人员遗留的代码所使用的第三方库，框架与刚上岗的开发人员所写的代码用到的第三方库、框架能够在整个团队中得到同步，避免新代码所使用的版本不同而导致整个项目存在代码版本不同的隐患差异，便出现了对整个项目的软件进行统一版本控制的设计思想。

版本控制指的是在一个项目开发中，用于从项目构建到项目开发为止的整个项目维护过程中的一种标准维护作法。

它是一种软件工程设计技巧，能够借此在软件开发过程中，确保由不同人所编辑的同一代码文件都得到同步。

项目的版本控制其实是使用一种工具，来记录与追踪项目整个开发过程中所使用到的软件，库等的版本信息，并进行**统一管理**。无论是个人的文件或代码管理，还是企业中的团队协作开发，版本控制工具都是必不可少的利器。

## 发展历程

在早期，最原始的版本控制系统是纯手工控制，修改文件或者保存文件副本，是使用 U盘或其他方式 来保存开发人员所写的代码文件，并导出拷贝到其他开发人员的计算机中。

>  比如修改一个文件从 version1 到 version2 ，如果只改动一次还好，我们知道修改了什么，但是当 version2 修改到  version3 甚至 version4 的时候，这种方式安全隐患很大，且不易于项目维护。
>
>  ​	由于版本改动较大，我们想知道相对于上一个版本到底做了什么修改的话比较困难，回滚版本的时候也很容易出错，便出现了由软件工具系统来进行统一管理

现如今，通过在整个项目的中央服务器中使用第三方专门的软件工具来设立一个版本控制系统，能有效记录所有代码文件的版本，追踪代码文件的变化，同时很容易就回滚到之前某个版本的状态。



### 版本控制软件的发展

版本控制系统所使用到的软件工具也会其发展的历程：

最开始，使用的是 `CVS (Concurrent Versions System)` 软件工具。

`CVS`:

>  `CVS ` 是最早的开源且免费的**集中式**版本控制系统。部分收费。

`SVN`:

不过由于`CVS`自身设计的问题，会造成提交文件不完整，版本库莫名其妙损坏的情况。

同样是开源而且免费的`SVN`修正了`CVS`的一-些稳定性问题

> 目前用得最多的**集中式**版本库控制系统。

`GIT`:

傻瓜内容跟踪器。

> 一款免费、开源的**分布式**版本控制系统，用于敏捷、高效地处理任何小、大型项目



历程如图：

![](git-media/版本控制系统的发展历史.webp)

版本控制工具的主要作用 是：

- 备份文件：在服务器中保存代码，方便随时恢复
- 记录历史：追溯任意代码文件中的任意一行在什么时间被什么人修改过
- 回到过去：让版本库中的任意一个代码文件恢复到之前的任意一个历史版本
- 多端共享：多个终端共享同一份代码
- 团队协作：方便团队协作开发，尽可能减少代码不一致的冲突情况

#### 集中式

版本库是集中放置在中央服务器的，开发过程中，需要先从中央服务器取得最新的版本，修改代码后再将代码文件推送给中央服务器。例如 ： `SVN`

集中式特点在于必须要有中央服务器，且使用过程中必须联网才能完成版本控制操作。一旦中央服务器挂掉或者数据丢失，则会影响整个开发工作。

所有的版本数据都存在服务器上，用户的本地只有自己以前所同步的版本，如果不连网的话，用户就看不到历史版本，也无法切换版本验证问题，或在不同分支工作。而且，所有数据都保存在单一的服务器上，有很大的风险这个服务器会损坏，这样就会丢失所有的数据，当然可以定期备份。代表产品：SVN、CVS、VSS。

![图片](https://mmbiz.qpic.cn/mmbiz_png/uJDAUKrGC7Ksu8UlITwMlbX3kMGtZ9p00V4uLaibxtZI9RLpq7tkSdlWiaF92AVeZ0ib9DicqBkS2poo5u8sEU2mCQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

过程如图：

![](git-media/集中式.webp)

#### 分布式

分布式版本控制抛开了中央服务器的概念，每台主机都是一个完整的版本库，使用过程可以不联网。

使用过程中，多人协作可以通过相互推送自己修改的代码给对方【通常不这么干】。因为双方不一定在局域网内且未必能正常接收。为了方便操作，分布式版本控制系统通常也有一台充当“中央服务器” 的电脑，但这个服务器的作用仅仅是为了方便 “交换”  大家各自修改的代码文件。

所有版本信息仓库全部同步到本地的每个用户，这样就可以在本地查看所有版本历史，可以离线在本地提交，只需在连网时push到相应的服务器或其他用户那里。由于每个用户那里保存的都是所有的版本数据，只要有一个用户的设备没有问题就可以恢复所有的数据，但这增加了本地存储空间的占用。

不会因为服务器损坏或者网络问题，造成不能工作的情况！

![图片](https://mmbiz.qpic.cn/mmbiz_png/uJDAUKrGC7Ksu8UlITwMlbX3kMGtZ9p0ev8Q7qXjsTfeSwFexdA4tGjFAiaVEKQzAHdGcINXILKflI2cfk9BiawQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

过程如图：

![](git-media/分布式.webp)

#### 主要区别

分布式相对于集中式的最大区别就在于：

- **开发者可以提交到本地，每个开发者机器上都是一个完整的数据库。**

`SVN` : 版本集中管理，所有的代码都在中央服务器上。

`Git`: 去中心化，每台服务器上都有一个完整的数据库。

区别如图：

![](git-media/集中式 VS 分布式.webp)



# SVN

SVN的使用需要配合 TortoiseSVN 软件工具来实现SVN远程版本控制的工作流程。

TortoiseSVN下载地址：https://tortoisesvn.net/downloads.html

安装TortoiseSVN。在选择安装路径页面时要记得勾选“command line client tools”，默认不是勾选的。这里不勾选的话在IDEA里使用SVN会有问题。

汉化包下载地址：[https://osdn.net/projects/tortoisesvn/storage/1.12.2/Language%20Packs/LanguagePack_1.12.2.28653-win32-zh_CN.msi/](https://osdn.net/projects/tortoisesvn/storage/1.12.2/Language Packs/LanguagePack_1.12.2.28653-win32-zh_CN.msi/)

安装完成之后，在目录鼠标右键会有相应的 SVN选项。

- SVN Checkout ：代表要一个 SVN 服务地址，将其地址下的资源导入本地中。
  - 如图：![](git-media/SVN检出.png)

在导出的本地文件资源中，再次鼠标右键，会出现以下选项：

- SVN Update：表示更新当前SVN资源下载的代码文件版本。
- SVN Commit：表示我更新了此SVN资源中的代码文件，要将更新后的代码文件提交到主服务器中覆盖。Commit一次 版本号 加一次。

版本冲突：

所谓的版本冲突指的是SVN主服务器上的 资源与当前本地的资源文件内容不一致，导致文件内容冲突的情况。

一般发生在，本地下载了SVN资源，在本地更新了内容的同时，主服务器那边也被其他人更新了内容，且两边更新的内容不一致，这时候在本地提交的时候就会产生版本冲突问题。可以通过双击产生冲突的代码文件，进入版本冲突解决面板。

**注意：不管是 SVN 还是 Git 如果主服务器与本地修改的代码内容不是同一行，版本控制会默认进行合并冲突，但是如果双方修改的是同一行的内容，那么就得需要我们开发人员来手动合并冲突。**

如图：![](git-media/1570780856694.png)

同时，冲突未解决之前，会有一些冲突记录文件在当前目录下。

如图：![](git-media/SVN冲突记录.png)

流程如图：![](git-media/SVN流程.png)

## 搭建SVN 服务器

想要在 Linux 系统上搭建一个 SVN 服务器，需要 Linux 系统具备最基本的网络环境。

同时，可以使用 `yum` 命令来下载 SVN 第三方资源包。`yum`是 Linux 系统自带的用来下载第三方资源包的命令工具，相当于 Node.js 的  `npm` 工具。

搭建步骤：

前提：配置好网络环境。

1、下载 `subversion` 第三方资源包【SVN】

```shell
$yum install subversion -y(yes)
```

2、创建一个目录，用于存储 SVN 仓库。

```shell
$mkdir xxx
```

3、初始化 SVN 仓库。

使用 `cd` 命令转到新建的目录中，并使用 `subversion`第三方资源包中自带的 `svnadmin create` 命令来初始化一个目录，此目录中存储的就是 SVN 的具体资源以及其他初始化配置。【类似于 package.json】

```shell
$svnadmin create /xxx/xxx
```

初始化目录如图：![](git-media/SVN服务配置.png)

4、配置

初始化 SVN 仓库之后，为了避免其他人乱访问，需要进行用户管理的配置。

使用 `vi` 或 `vim` 文本编辑器，编辑 `conf/passwd` 文件。

`passwd` 文件：可以进行访问 SVN服务的用户名以及密码。

配置完用户名以及密码之后，需要配置`conf/svnserve.conf` 文件，这是 SVN 服务的配置文件。

其中改写`[general]` 下的配置：

将以下两个变量的 `#` 注释去掉，再进行改写。

- `anon-access = read` >>> `anon-access =  none` : 表示是否允许**匿名用户**访问，且可读可读  >> 不可读

- `auth-access = write` : 表示**非匿名**用户是否可读写。这个不变即可，因为 write 写的权限就包含了 read 读的权限。

去掉以下两个配置变量的 `#` 注释

- `password-db = passwd` ：密码的存储文件

如图：![](git-media/SVN服务的配置.png)

5、启动服务

首先检测，SVN服务是否启动：`ps -ef|grep svn`。没有代表没有启动 SVN 服务。

启动 SVN 服务主要使用 `subversion` 模块自带的命令 `svnserve` 来实现。

```shell
$ svnserve -d -r SVN服务根目录/SVN 服务资源存储文件
```

参数：

- -d ：表示守护模式。一旦服务意外停止，则会自动重启。
- -r ： 表示要开启的 SVN 服务的指定根目录。

配置好之后，由于 Linux 防火墙的原因会拦截 SVN 服务的传输，所以需要配置防火墙。【这里就是直接关闭防火墙】

```shell
$iptables -F  ##清除防火墙规则
$iptables -L  ##查看防火墙列表
```

基本的搭建步骤就完成了。就可以在本地中使用 SVN 的 TortoiseSVN 工具来获取 SVN 服务器上的资源以及推送操作了。

与之前的 操作一样，只不过最大的不同就在于。本地获取版本库的SVN地址填写的是 SVN 服务器的 IP地址。

如图：![](git-media/SVN服务器地址.png)

同时，如果 SVN 服务器上的`passwd` 文件配置了可以访问的用户名/密码，则在 checkout 的时候，需要输入相应可访问的用户名、密码。



# Git

## 简介

​	Git 是一种分布式的项目版本控制管理工具，所采取的概念是 **“去中心化”** ，每个开发人员都有自己的本地代码仓库，同时为同一个远程仓库服务。有了 Git 就可以将某个文件回溯到之前的状态，甚至将整个项目都回退到过去某个时间点的状态。就算乱来一气将项目中的文件删删改改，也照样可以恢复到之前的样子，且额外增加的工作量微乎其微。

​	通过 Git 可以比较本地代码文件的变化细节，查出最后是谁修改了哪个地方的代码，从而找到导致问题出现的原因，也可以查出是谁在哪个时间点报告了功能缺陷等等。

### 来源

Git 是 Linus Torvalds 为了帮助管理 Linux 内核开发而开发的一个开放源码的分布式版本控制系统。

与常用的版本控制工具 CVS, Subversion 等不同，它采用了分布式版本库的方式，不必服务器端软件支持（注：这得分是用什么样的服务端，使用http协议或者git协议等不太一样。并且在push和pull的时候和服务器端还是有交互的），使源代码的发布和交流极其方便。 Git 的速度很快，这对于诸如 Linux kernel 这样的大项目来说自然很重要。 Git 最为出色的是它的合并跟踪（merge tracing）能力。

同生活中的许多伟大事件一样，Git 诞生于一个极富纷争大举创新的年代。Linux 内核开源项目有着为数众广的参与者。绝大多数的 Linux 内核维护工作都花在了提交补丁和保存归档的繁琐事务上（1991－2002年间）。到 2002 年，整个项目组开始启用分布式版本控制系统 BitKeeper 来管理和维护代码。

到了 2005 年，开发 BitKeeper 的商业公司同 Linux 内核开源社区的合作关系结束，他们收回了免费使用 BitKeeper 的权力。这就迫使 Linux 开源社区（特别是 Linux 的缔造者 Linus Torvalds ）不得不吸取教训，只有开发一套属于自己的版本控制系统才不至于重蹈覆辙。他们对新的系统制订了若干目标：

- 速度快
- 简单的设计
- 对非线性开发模式的强力支持（允许上千个并行开发的分支）
- 完全分布式
- 有能力高效管理类似 Linux 内核一样的超大规模项目（速度和数据量）

自诞生于 2005 年以来，Git 日臻成熟完善，在高度易用的同时，仍然保留着初期设定的目标。它的速度飞快，极其适合管理大项目，它还有着令人难以置信的非线性分支管理系统，可以应付各种复杂的项目开发需求。尽管最初 Git 的开发是为了辅助 Linux 内核开发的过程，但是我们已经发现在很多其他自由软件项目中也使用了 Git。

## 环境配置

### 安装

打开 [git官网] https://git-scm.com/，下载git对应操作系统的版本。

若官网下载太慢，可以使用淘宝镜像下载：http://npm.taobao.org/mirrors/git-for-windows/

![图片](https://mmbiz.qpic.cn/mmbiz_png/uJDAUKrGC7Ksu8UlITwMlbX3kMGtZ9p0IXktseBR7lpvVF4bibFwiaibnGxkDm0wYicPIiaZxcUe2KuibAHj83MiaWFSQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

> 最早Git是在Linux上开发的，很长一段时间内，Git只能在Linux/Unix系统上运行。随着Git的使用逐渐普及，一些开发者也慢慢将Git移植到了Windows平台上。目前Git已经发展为可以在 Windows/macOS/Linux/Unix 上运行的跨平台工具。

下载对应的版本即可安装！

安装：无脑下一步即可！安装完毕就可以使用了！

#### 启动Git

安装成功后在开始菜单中会有Git项，菜单下有3个程序：任意文件夹下鼠标右键也可以看到对应的程序：

![图片](https://mmbiz.qpic.cn/mmbiz_png/uJDAUKrGC7Ksu8UlITwMlbX3kMGtZ9p0jaiaAfr2pAfWtFX57kGYqR3SlNxDlAZDkCU6IOB1YAicKxHib5yGbv9zQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

- **Git Bash：**Unix与Linux风格的命令行，使用最多，推荐最多

- **Git CMD：**Windows风格的命令行

- **Git GUI**：图形界面的Git，不建议初学者使用，尽量先熟悉常用命令

以命令行操作为例，使用 Bash 命令行来操作 Git。

Git 工具主要采用 `git` 命令来指引操作。

### Git 配置

安装完 Git 之后，需要进行一次初始化的配置，Git 使用 **`git config`** 命令来完成。此命令的作用是配置 Git 的相关环境参数。

#### 初始化配置

##### 设置用户名/邮箱

登录的用户名是你想要克隆、下载到HTTPS / SSH 地址上所属的某个代码托管平台。

```shell
$git config --global user.name "xxx" #用户名
```

```shell
$git config --global user.email "xxx@xx.com" #邮箱
```

当安装Git后首先要做的事情是设置你的用户名称和e-mail地址。这两条配置很重要，每次 Git 提交时都会引用这两条信息，说明是谁提交了更新，所以会随更新内容一起永久纳入历史记录。

> 如果你传递了 `--global` 选项，Git 将总是会使用该信息来处理你在系统中所做的一切操作。
> 如果你希望在一个特定的项目中使用不同的名称或 e-mail 地址，你可以在该项目中运行该命令而不要 `--global` 选项。
>
> > 总之--global为全局配置，若舍弃 --global 则表示当前项目的 `.git` 目录作为独立配置。 

##### 删除用户配置信息

```shell
$git config --global --unset user.name	#用户名
$git config --global --unset user.email	#邮箱
```



#### Git 相关配置权限文件

Git 提供了 `git config`  指令来配置或读取相应的工作环境变量，而正是这些环境变量决定了 Git 在各个环节的具体工作方式和行为。

这些变量可以存放在以下三个不同的地方：

- > **`\etc\gitconfig`**  ：系统中对所有用户都普遍适用的配置。

  - 对应 **`--system`  系统级**。
  - 若使用 `git config`  指令时添加 `--system` 选项，读写的就是这个文件。  

- > **`C:\Users\Administrator\.gitconfig`**  ：用户目录下的配置文件，只适用于当前系统用户的 git 项目。

  - 对应 **`--global`  全局**
  - 若使用 `git config`  指令时添加 `--global` 选项，读写的就是这个文件。

![图片](git-media\Git 相关配置.png)

- > **`.git/config`**  ：当前项目的 `.git`  目录下的配置文件。仅仅只对**当前项目有效**。

这三个配置文件对应了 GIt 中所展示的三种级别的权限 ` system  >> global  >> .git`  。

注意：**每一个级别的配置都会覆盖上层的相同配置。**

![](git-media/Git 配置权限级别.png)

#### 查看配置

##### 全部配置

```shell
$git config -l|[--list]
```

![图片](https://mmbiz.qpic.cn/mmbiz_png/uJDAUKrGC7Ksu8UlITwMlbX3kMGtZ9p0GJANibs86DwYqoADdgZySGibmafR8p1XBq6ZG3t0J2wSg9icrIVVQo6dQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

##### 不同级别的配置

- 查看当前项目的 config 配置：

```shell
$git config --local --list
```

- 查看系统级 config 配置：

```shell
$git config --system --list
```

- 查看当前用户的全局 config 配置：

```shell
$git config --global  --list
```

#### 配别名

Git 并不会在你输入部分命令时自动推断出你想要的命令。如果不想每次都输入完整的 Git 命令，可以通过 `git config` 来轻松为每一个命令设置一个别名。

```shell
$git config --global alias.[别名] '<git 命令>'
```

注意：**配别名的 `git` 命令不能带有 `git` ，且需以 `'' / "" ` 单双引号包裹。**

也可以使用 `vim` 来编辑指定目录的 `.gitconfig` 代表不同级别的权限：

- `etc/config` ：--system
- `C:\\User\Administrator\\.gitconfig` ： --global
- `.git/config` ：当前项目级

```shell
vim .git/config

#用户信息配置
[user]
	username = xxx
	email = xxx
	
#核心配置
[core]
	repositoryformatversion = 0
	filemode = false
	bare = false
	logallrefupdates = true
	symlinks = false
	ignorecase = true

#git 命令别名配置
[alias]
	logAll = log --oneline --decorate --graph --all
```

示例：

```shell
#源完整命令：git log --oneline --decorate --graph --all

#设置别名
$git config --global alias.log-d-all 'log --oneline --decorate --graph --all'
```

### 常见 Linux 基本指令

| 指令                   | 描述                                                         |
| ---------------------- | ------------------------------------------------------------ |
| cd                     | 改变目录                                                     |
| pwd                    | 显示当前所在的目录路径                                       |
| ls / ll                | 都是列出当前目录中的所有文件，只不过ll(两个ll)列出的内容更为详细 |
| touch xx               | 在当前目录下新建一个 xx 文件                                 |
| rm xx                  | 删除 xx  文件                                                |
| mkdir xx               | 新建 xx 文件夹。                                             |
| rm -r xx               | 删除 xx 文件夹                                               |
| rm -rf /               | 切勿在Linux中尝试！删除电脑中全部文件！                      |
| mv  xx  src yy         | 移动文件 xx 到 src 目录下的 yy。必须保证 xx 文件和目标文件夹 src 在同一目录下。 |
| mv 源文件 重命名文件   | 重命名                                                       |
| cat xx                 | 查看 xx 文件的内容                                           |
| reset                  | 重新初始化终端/清屏。                                        |
| clear                  | 清屏                                                         |
| history                | 查看执行过的命令历史记录                                     |
| help                   | 帮助                                                         |
| exit                   | 退出                                                         |
| #                      | 注释                                                         |
| vim xx                 | 编辑 xx 文件<br />i ：插入模式，文件的编辑操作<br />esc 之后 : 键：执行相关命令<br />     q! 强制退出<br />     wq 保存写入并退出<br />     set nu 设置行号 |
| echo 'xxx'             | 向控制台输出 `xxx`                                           |
| echo 'xxx' >  info.txt | 向 info.txt 文件写入 `xxx`  文本内容                         |
| echo 'xxx' >> info.txt | 向 info.txt 文件支架 `xxx` 文本内容                          |
| find 目录名            | 将对应的目录及子目录输出到控制台                             |
| find 目录名 -type f    | 将对应目录下的文件输出到控制台                               |
| \|                     | 管道符。表示将前一个命令的输出值传递给后一个命令进行处理     |

### 搭建 Git 服务器

想要搭建 Git 服务器，需要Linux 最基本的网络环境。

同时，可以使用 `yum` 命令来下载 SVN 第三方资源包。`yum`是 Linux 系统自带的用来下载第三方资源包的命令工具，相当于 Node.js 的  `npm` 工具。

搭建步骤：

前提：配置好网络环境。

1、下载`git` 第三方资源包

```shell
$ yum install git -y
```

2、创建 Git 资源的存储目录

先创建一个 目录用来存储 Git 资源。

```shell
$ mkdir xxx
$ cd /xxx/
```

3、初始化 Git 仓库

切换到存储 Git资源的目录，在此目录中初始化 Git 的基本配置信息。

```shell
$ git init --bare xxx.git
```

4、配置用户。

Git 服务与 SVN 服务不同，Git 服务规定可访问的用户只能是当前的系统用户、所以要先添加一个系统用户，为其设置好密码。

添加系统用户：

```shell
$ useradd  <name>
```

用户组命名默认为当前添加的用户名。例如 : blue : blue 

设置密码：

```shell
$ passwd <name>
```

由于添加的是系统用户，如果不对此用户增加权限，那么此用户就可以登录并查看到当前系统的所有文件，为了避免用户权限乱套，需要对 此用户进行权限限制，禁止此用户登录到服务器中。

5、修改 Git 目录所有者

在创建最初，Git 目录是的所属者是 root 用户，需要将 Git 目录的所属者修改为 当前新建的用户。表示此 Git 目录是 此用户所属文件。

修改目录所属用户。

```shell
$chown -R 用户名:用户组 xxx.git
```

参数：

- -R ：递归。表示递归 xxx.git 中的所有文件归属到指定用户身上。 
- xxx.git ： 初始化 Git 仓库时创建的配置文件。

6、正式导入 Git 资源到本地。

配置好以上步骤之后，使用 Git 安装时 自带的 `Git Bash Here` 工具，输入以下格式的指令即可获取指定服务器地址下的 Git 资源。

如：

```shell
$git clone 用户名@服务器IP地址:/目录/xxx.git 本地存储目录
```

如图：![](git-media/Git 服务提交.png)

一切 Git 的应用如常。

## 底层概念

Git 的组成概念主要是由三个区域和三个对象来完成，这是 Git 的工作原理与组成机制。

### 三大分区

Git 是分布式的，具备有**远程仓库**与**本地仓库**两个概念，但 Git 本质上就是一个数据库，本质的作用就是存储代码。

而在开发人员的**本地仓库 **系统中，根据数据管理流程可大致分为三个分区：

#### 工作区 Working Directory

​	其实就是肉眼可见，可直接编辑的一个项目文件夹，即==**开发人员当前正在开发的项目工作空间**==就是工作区。

​	Git 系统不会管工作区中任何文件内容的修改，而只是监控暂存区。

> 工作区更像是一个 `沙盒` 空间，即你在工作区中不管如何修改，Git 都不会将其作为项目版本的更新迭代，除非你手动添加到暂存区中。

#### 暂存区 Stage/Index

​	==**暂存区是 Git 系统内部帮助开发人员管理项目中临时修改的文件的区域**==，**用于临时存放你的改动，事实上它只是一个文件，保存即将提交到文件列表的信息**。外部不可见，属于 Git 系统版本库内部的一个工作区。

​	在内部，它会==**存放上一次开发人员 `git add` 添加之后的数据**==，可以理解为是一个项目==**上一个版本的记录节点**==。

​	在向版本库 `commit` 提交更新时，它会比较暂存区与工作区两者之中包含的文件细节差异，并给出相关更新提示。

> 暂存区是 Git 与 其他版本控制系统 最大的区别所在。

#### 版本库 Commit History

​	其实就是==**项目中的 `.git`  隐藏文件夹**==。也叫**本地仓库区**。

> **安全存放数据的位置，这里面有你提交到所有版本的数据。其中HEAD指向最新放入仓库的版本**。

​	当使用 `git init`  命令初始化一个项目时，就会创建一个项目的版本库，即产生一个 `.git`  隐藏文件夹。

​	在 `.git` 版本库中存了很多东西，其中最重要的就是 **`暂存区 Stage/Index`**，也叫**`索引区`**，以及 Git 为我们自动创建的主分支 master 和对应 HEAD 指针。

​	版本库中==**存放已经 `git commit`  提交的数据**==，在 `push` 的时候，就会把版本库中所记录下的所有暂存区的数据一次性 `push`  到远程 Git 仓库中。

> `在实际开发中，一般开发人员当天编写完代码执行  `add`   添加到暂存区之后，会等到暂存区中的代码体量确定为一个完整版本时，才 ` commit `  提交到版本库中记录作为一个版本节点，最后一次性将版本库中记录的当前版本代码 `push`  到远程仓库中`。

#### 远程仓库 Remote

​	Remote：远程仓库，托管代码的服务器，可以简单的认为是你项目组中的一台电脑用于远程数据交换

#### Git 项目分区结构

![](git-media/Git 项目分区目录结构.png)

- Directory：使用Git管理的一个目录，也就是一个仓库，包含我们的工作空间和Git的管理空间。
- WorkSpace：需要通过Git进行版本控制的目录和文件，这些目录和文件组成了工作空间。
- .git：存放Git管理信息的目录，初始化仓库的时候自动创建。
- Index/Stage：暂存区，或者叫待提交更新区，在提交进入repo之前，我们可以把所有的更新放在暂存区。
- Local Repo：本地仓库，一个存放在本地的版本库；HEAD会只是当前的开发分支（branch）。
- Stash：隐藏，是一个工作状态保存栈，用于保存/恢复WorkSpace中的临时状态。

#### 数据传递流程/转换关系

由此以上三个概念，可以得出 Git 本地仓库到远程仓库的具体工作流程：

![](git-media/Git 三大分区.webp)

三大分区的转换关系如下：

![](git-media/三大分区的转换关系.png)

##### git diff 分区对比

Git 提供了 **`git diff`**  指令用于查看三大分区之间保存的文件内容不同的对比分析。

> diff >> different 不同的

###### 工作区 vs 暂存区

```shell
$git diff
```

###### 工作区 vs 版本库

```shell
$gir diff head
```

###### 暂存区 vs 版本库

```shell
$git diff --cached
```

执行如下：

![](git-media/git diff 分区对比分析.png)

> --- : 表示减少了某个文件
>
> +++ : 表示新增了某个文件

#### Git 的工作流程

按照 `工作区 >> 暂存区 >> 版本库` 的流程可将 Git 的工作流程划分为如下阶段：

1、在工作目录添加、修改文件

2、将需要进行版本管理的文件放入暂存区域

3、将暂存区域的文件提交到 Git 本地仓库

因此，Git 管理的文件有 3 种状态：**已修改（Modified）、已暂存（Staged）、已提交（Committed）**

![](git-media/Git 的3种状态.png)

### .git 目录结构

当使用 **`git init`**  指令初始化一个项目仓库之后，就会在当前项目根目录下创建一个 **`.git`  隐藏文件夹**，内部存储的是当前项目的一些 Git 相关的重要信息。

![](git-media/.git 目录结构.png)

#### ==hooks==  目录

作用：包含客户端与服务端的**钩子脚本**。

- > Git 本身也是一个**可拔插的程序【可自定义扩展】**，它为用户交互仓库过程时提供了一些相对应的钩子函数来执行，同时开发人员也可以来自主编写这些钩子函数。

- `.sample`  脚本文件

#### ==info==  目录

作用：包含一个**全局性排除文件**。可**自定义某些不需要 Git 管理的文件**。

- exclude 排除文件

#### `logs` 目录

作用：保存日志信息。【其中包含 `refs`  被引用的分支及 HEAD 分支指针信息】。

- refs：引用的分支 log 信息
- HEAD 分支指针

#### ==objects==  目录

作用：**存储所有的数据内容（tree 树对象、blob 数据对象、commit 提交对象）**

#### ==refs== 目录

作用：存放**指向数据的提交对象的指针（分支）**。

- `heads`：当前 Git 项目所处的分支

  > **每当 `git checkout -b` 创建一个分支时，都会在 `refs/heads` 目录下创建一个对应的分支文件，每个文件代表一个分支的提交，而分支文件内部保存的是最后一次提交对象的 hash**
  >
  > ```shell
  > 10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/example3/.git/refs/heads (GIT_DIR!)
  > $ ll
  > total 2
  > -rw-r--r-- 1 10461 197609 41 Nov 25 14:13 develop
  > -rw-r--r-- 1 10461 197609 41 Nov 25 11:03 master
  > 
  > 10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/example3/.git/refs/heads (GIT_DIR!)
  > $ cat develop
  > 13f3587365844abfa7ec8599020cf3532dd9f9e5
  > 
  > 10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/example3/.git/refs/heads (GIT_DIR!)
  > $ git cat-file -p 13f3587365844abfa7ec8599020cf3532dd9f9e5
  > tree 635dac506a927cf1b53c284bfd9151d382bbc39e
  > parent dca2ba83991210551a75cc58c8587405ff1702c3
  > author huang <1046129660@qq.com> 1637809396 +0800
  > committer huang <1046129660@qq.com> 1637809396 +0800
  > 
  > deleted README.md
  > ```

  - `master`
  - 其他分支

- 当前引用的 head 分支指针

- remote/origin ：.git 仓库的分支来源

- 当前项目所创建的 tags 标签

#### ==config==  **配置文件**

- [core] ：核心配置
- [remote "origin"] ：远程仓库来源地址
- [branch "develop"]：分支信息
  - merge：`develop`  分支的合并分支

- `description`  本地仓库描述信息文件

#### ==index== 暂存区

作用：**暂存区数据信息**

#### ==HEAD==  分支指针

作用：一个指针，**会指向 `git checkout` 切换的分支**。

> ref: refs/heads/develop

- **随着 commit 对象的迭代，HEAD 指针也会随之同步指向最后一次提交的 commit 对象**。HEAD 指针就是分支。

- > 当执行 `git checkout -b` 切换分支时，HEAD 中的内容也会随之指向为切换的分支。

#### `FETCH_HEAD` 

作用：一个临时的 `refs`  引用指向，**用于跟踪刚刚从远程仓库中 `fetch > pull `  获取的内容**。

#### `ORIG_HEAD` 操作记录

作用：当使用 `reset` 、`merge`、`rebase`  等风险操作时，Git 会将 HEAD 原来所指向 commit 对象的 sha-1 值存放于 `ORIG_HEAD`  文件中。它**可以让我们找到最近一次风险操作的 HEAD 位置**。

#### `packed-refs` 

作用：打包的 `tags`  标签及标头信息，用于高效的数据库访问。

#### `COMMIT_EDITMSG` 

作用：存储上一次 `commit`  提交时 `-m`  的备注信息。

### 三个对象

Git 底层提供了三个对象来分别对应 Git 工作流程所需的数据及操作对象。在我们指定一些 Git 操作时，内部就是通过这三个对象来完成的一些底层操作。

主要有如下：

#### blob 存储对象

Git 的核心部分就是一个简单的**键值对数据库**。开发人员可以向该数据库中插入任意类型的数据内容，一般保存在 `objects`  目录下，**Git 会根据插入的内容生成一个唯一 hash 值作为唯一标识，通过该唯一标识可以在任意时刻再次检索该内容**。

写入数据的流程则是由 Git 提供的 **blob** 对象来实现的。

- blob 对象是用来存储文本内容的。即**把一个包含具体文本内容的文件作为一个 blob 对象存储在 `git`  系统中**。

blob 对象的作用：==**Git 之所以能够作为版本控制系统，是因为 Git 会把文件的每次修改结果都作为一个对象保存起来。**==

##### 常见的 blob 操作

###### 创建一个文件并写入

> 通过 `git`  命令创建一个文本文件，并生成一个 blob 对象，最终插入到 `objects`  目录下保存。
>
> - ==**objects/ 目录就是 commit  提交之后所在的版本库信息**==

```shell
$ echo "Hello World" | git hash-object -w --stdin
```

- 'Hello World' : 文本内容
- `git hash-object` ：git 底层命令，**可以根据传入的文本内容返回表示这些内容的键值【唯一 hash 值】**
- `-w`：使 `hash-object`  命令存储数据，若不指定 `-w` 参数则仅返回键值而不存储内容
- `--stdin`：指定从标准输入设备如键盘来读取内容，若不指定 `--stdin` 参数则需要指定一个输入文件的路径

生成的 hash 值：

```shell
# ce013625030ba8dba906f756967f9e9ca394464a
```

------

###### 查看 Git 是如何存储数据的

```shell
find .git/objects -type f

# .git/objects/ce/013625030ba8dba906f756967f9e9ca394464a
```

> Git 存储数据内容的方式：blob 对象的组织结构很像是一个文件系统。
>
> ==**一个文件【blob 对象】对应一个内容。由其生成的 hash 值来标识子目录和文件名**。==
>
> - **键：文件夹名【以 hash-object 生成的 hash 值前 2 位】**
>
> - **值：文件名【以 hash-object 生成的 hash 值后 38 位】**，内部存储压缩后的文件内容
>
> ==**在 Git 中一个 blob 对象表示一次 commit  提交的记录。**==

------

###### 通过键值查看数据内容

> 可以通过之前生成的 hash 键值来反向解析出存储的内容。

```shell
$ git cat-file -p ce013625030ba8dba906f756967f9e9ca394464a
# hello
```

- **-p** 选项：可指示该命令自动判断内容的类型，并为我们显示格式友好的内容

> 通过键值查看数据内容的类型

```shell
$ git cat-file -t ce013625030ba8dba906f756967f9e9ca394464a
# blob
```

- **-t** ：检索出数据内容的类型。

------

###### 对一个文件进行简单的版本控制

> 创建一个新文件并将其存入数据库【工作区 >> 版本库】

```shell
$ echo 'version v1' > test.txt
$ git hash-object -w test.txt
```

- `git hash-object`  会读取 `test.txt`  文件中的内容并存储到 `objects`  子目录下作为一个 blob 对象存储。

> 往 `test.txt`  中追加内容

```shell
$ echo 'version v2' > test.txt
$ git hash-object -w test.txt

# 若使用 vim 编辑 test.txt 文件之后，Git 并不会自动管理该文件内容的更新，而是需要手动提交一次 hash-object 才会插入到对应的 objects 子目录下存储。
```

> 查看存储的数据库内容

```shell
$ find .git/objects/
.git/objects/
.git/objects/f9
.git/objects/f9/14ca8b4497a44a7ea594e2d9579245688e608d
.git/objects/fb
.git/objects/fb/35247ad55b9e611657af32ea64f610abcee907
```

- ==**每一次追加内容，都会生成一个对应的 blob  对象，代表文件每一次的 commit  提交。**==

------

###### 回退版本

> 首先查看 test.txt 的文件内容

```shell
$ cat test.txt 

#version v1
#version v2
```

- ==**Git 之所以把每次修改的结果都保存为一个blob对象，是方便版本回撤，即能把一个文件退回到任何时刻**。==

```shell
$ git cat-file -p f914ca8b4497a44a7ea594e2d9579245688e608d > test.txt

#version v1
```

> **直接解析出某次 commit 提交的版本记录内容来覆盖源数据**。这样，下次 Git 再从 test.txt 文件中读取的就会是上一次版本的内容。

注意：==**blob 对象只对应项目中一个文件的改动，而一次版本的记录包含项目中多个文件的改动。**==

------

以上操作都是直接从工作区 >> 版本库，而真实的 Git 应该涉及到 暂存区。

#### tree 树对象

前提问题：

- 人为来记录 `objects/`  下每个文件的不同版本对应的 Sha-1 哈希值并不现实

- 且在 Git 中 文件名并没有被保存，而只是保存了文件的内容

  > 这样也就无法对具体版本的文件进行索引

> 为了能更方便的检索出文件版本的改动记录，Git 采用树结构管理 hash 索引，对应压缩文件进行版本控制的。

##### 概念

树 (tree) 对象，它能解决文件名保存的问题，也允许我们将多个文件组织到一起。**Git 采用一种类似于 Unix 文件系统的方式存储内容**。所有内容均以 **tree 树对象和 blob 数据对象的形式**存储，其中==**树对象对应了 Git 文件系统中的目录项**==，==**blob 数据对象则对应具体内容**==。

**一个树对象中可以包含一条或多条记录，每条记录都会包含一个指向 blob 数据对象或子树对象的 SHA-1 指针**，以及响应的模式、类型、文件名信息。**一个树对象可以包含若干个 blob 数据对象和若干个 tree 树对象**。

> 理解：**树对象用来索引 Git 项目中每个文件产生的 blob 数据对象内容，从而达到快速查找的作用**。

##### 构建树对象

###### update-index  创建暂存区

通过 `git update-index`  指令可以==**为某个文件的版本创建一个暂存区，表示一个文件的临时版本记录**==。

> **在暂存区中，每次 `update-index`  都表示一个文件需要更新版本，故后来者会覆盖之前该文件在暂存区的记录内容**。

```shell
$git update-index --add --cacheinfo 100644 [文件的hash值] test.txt
```

- `update-index` ：表示为某个 `[文件名]` **创建一个暂存区**

- `--add`：因为此前该文件并不存在暂存区中，**首次加入需要 `--add`**

- `--cacheinfo`：因为将要添加的文件位于 Git 数据库中，而不是位于当前 workspace 工作区目录中，所以需要 `--cacheinfo`

- `100644`： **文件类型的标识**

  - Git 提供了如下几种文件标识：

    > 100644：表示一个普通文本文件
    >
    > 100755：表示一个可执行文件
    >
    > 120000：表示一个符号链接

- `[hash值]`：**对应记录在 `.git/objects/` 版本库中的某个文件内容的 hash 值。【`hash-object` 生成的】**

  - > 故要想将文件保存在暂存区中，**先在版本库中有记录，再根据某个文件记录塞入到暂存区中持续更新**。

- `test.txt`：**对应要塞入暂存区的工作区文件名**

###### 查询暂存区

该文件在暂存区生成的 hash 索引：

```shell
$git ls-files -s

#100644 cc628ccd10742baea8241c5924df992b5c019f71 0       new.txt
#100644 ce013625030ba8dba906f756967f9e9ca394464a 0       test.txt
```

> 文件标识--暂存区 hash 索引--undefined--文件名

###### write-tree 生成树对象

之后再通过 `write-tree` ==**将暂存区中的所有文件版本记录一并打包并写入到 .git/objects 版本库中，作为项目最新的版本**==。

```shell
$git write-tree
```

> 即：==**暂存区记录着工作区每一个文件的最新版本，而树对象记录着每一个项目的最新版本【包含多个 blob 文件】**==。
>
> 也可以说，**一个树对象代表暂存区某一时刻的快照**。
>
> > 故，**暂存区与工作区 文件同步**。

此时，`.git/objects` 版本库中至少有三个文件：

```shell
.git/objects/92/0512d27e4df0c79ca4a929bc5d4254b3d05c4c # 工作区项目的第一个版本记录 【树对象】
.git/objects/a6/dwa891d9w1a9d1w98d45w98d4w98d4w98dw8d7 # new.txt 的第一个版本记录 【blob 对象】
.git/objects/ce/013625030ba8dba906f756967f9e9ca394464a # test.txt 的第一个版本记录 【blob 对象】
```

> - **blob 对象：文件版本**
> - **tree 树对象：项目版本【可能包含多个 blob 或 tree】**

若项目中多个文件进行了更新：

- 若执行了 `hash-object` 指令，则会在版本库中各自生成对应的版本记录

- 若执行了 `update-index` 指令，则在暂存区中覆盖之前的版本记录

  > `update-index`  指令前提是得有 `.git/objects`  生成的 hash 记录



##### 示例

Git 从创建文件 > 塞入暂存区 > 构建项目版本记录流程如下：

```shell
$echo "hello" > test.txt
$git hash-object -w test.txt
$find .git/objects #ce/013625030ba8dba906f756967f9e9ca394464a
#---------------------------- 编写一个文件，并存入到版本库中【生成相对应的 hash 值】，作为该文件的第一个版本记录

$git update-index --add --cacheinfo 100644 ce013625030ba8dba906f756967f9e9ca394464a test.txt
$git ls-files -s #100644 ce013625030ba8dba906f756967f9e9ca394464a 0       test.txt
#---------------------------- 将写入到版本库中的某个文件版本记录存入到暂存区中，表示该文件的临时最新版本记录

$git write-tree 
#---------------------------- 将暂存区中的所有文件版本记录一并打包为项目版本记录到版本库中，作为项目最新的版本

$find .git/objects -type f
#.git/objects/92/0512d27e4df0c79ca4a929bc5d4254b3d05c4c  工作区项目的第一个版本
#.git/objects/ce/013625030ba8dba906f756967f9e9ca394464a  test.txt 文件的第一个版本
```

##### 图解

###### Git 三大分区工作流程

工作区 > 暂存区 > 版本库 图解如下：

![](git-media/Git 三个分区工作流程.png)

##### read-tree 合并树对象

前面提到，tree 树对象中不仅可以包含 blob 数据对象，也可以包含 tree 子树对象，即通过 `read-tree`  指令来实现。

```shell
$git read-tree --prefix=bak [树对象的 hash 值]
```

- `--prefix=bak` ：**表示新生树对象额外引用的一个暂存区引用，会与暂存区中其他文件记录同名【bak = 别名】。**

> **通过引用某个树对象在 `.git/objects`  版本库记录的 hash 值索引，可以将该树对象包含到某个新生的树对象中。**
>
> 此时**该新生树对象则不仅持有其他 blob 对象，还持有这个子 tree 树对象的引用**。且不会管该子  tree 树对象的内容。

之后再通过 `git write-tree`  将包含子 tree 树对象的新生树对象写入到版本库中。

###### 示例

> 假设版本库中有如下记录：

```shell
$find .git/objects -type f

#cc/628ccd10742baea8241c5924df992b5c019f71 # 树对象
#ce/013625030ba8dba906f756967f9e9ca394464a # blob 对象【new.txt】
#d7/fd677e7af85c7ef0d36f5181e11fed163b25a2 # blob 对象【test.txt】
```

> 假设此时暂存区中有如下记录：

```shell
$git ls-files -s

#100644 cc628ccd10742baea8241c5924df992b5c019f71 0       new.txt
#100644 ce013625030ba8dba906f756967f9e9ca394464a 0       test.txt
```

合并树对象：

```shell
$git read-tree --prefix=bak cc628ccd10742baea8241c5924df992b5c019f71
$git write-tree
```

查看暂存区：

```shell
#100644 cc628ccd10742baea8241c5924df992b5c019f71 0       bak/new.txt
#100644 ce013625030ba8dba906f756967f9e9ca394464a 0       bak/test.txt
#100644 cc628ccd10742baea8241c5924df992b5c019f71 0       new.txt
#100644 ce013625030ba8dba906f756967f9e9ca394464a 0       test.txt
```

###### 图解

![](git-media/Git 合并树对象.png)

![](git-media/Git 合并树对象--结构.png)

##### 解析树对象

​	Git 根据某一时刻暂存区（即 Index 区域）所表示的状态创建并记录一个对应的树对象，如此重复便可依次记录（某个时间段内）一系列的树对象。

​	其实树对象就是对暂存区内操作的抽象，这棵树对象相当于就是快照。当我们的工作区有任何更改同步到暂存区时。便会调用 `write-tree`  命令。

​	通过 `write-tree` 命令向暂存区内容写入一个树对象。它会根据当前暂存区状态自动创建一个新的树对象。即每一次同步都产生一棵树对象。且该命令会返回一个 hash 指向树对象。

​	在 Git 中每一个文件（数据）都对应一个 hash （blob），每一个树对象都对应一个 hash（tree）。

​	总结：**树对象就是项目快照**。

##### 查看树对象

```shell
$git cat-file -p master^{tree} / [树对象的 hash]
```

- `master^{tree}`：表示 `master`  分支上最新的提交所指向的 tree 树对象

> 由此可以看出，==**树对象就像是某个待选择的记录目标，由 HEAD 切换分支来指向并提交 tree 树对象所包含的项目版本**==。

- `[树对象的 hash]`：查看指定 tree 树对象所包含的内容

```shell
$ git cat-file -p 84a225d8da142ada585856c613ed573a5f389132

#040000 tree d7fd677e7af85c7ef0d36f5181e11fed163b25a2    bak
#100644 blob cc628ccd10742baea8241c5924df992b5c019f71    new.txt
#100644 blob ce013625030ba8dba906f756967f9e9ca394464a    test.txt
```

#### commit 提交对象

##### 前提问题

​	现在有两个树对象（执行了两次 write-tree），分别代表了我们想要跟踪的不同项目快照。然而问题依旧，若想重用这些快照，你必须记住所有两个树对象的 SHA-1 哈希值。并且，你也完全不知道是谁、在什么时刻保存了这些快照。

​	而这些以上，正是提交对象（commit object）能为你保存的基本信息。

##### 概念

提交对象的直接作用就是 ==**对某个树对象进行包裹，并包含某次提交该树对象的一些基本信息**==。

树对象才是项目真正的一次版本记录，提交对象只是对某次树对象的提交操作封装了一些信息而已，提交对象所包含的信息直接面向于开发人员。

##### 构建提交对象

可以通过 `commit-tree`  来**生成一个提交对象，内部包含对应的快照（树对象），最后 commit 对象会存入到本地版本库中**，它返回一个 commit 提交对象的 hash 值：

```shell
$echo 'first commit' | git commit-tree [树对象的 hash]

#6e4e6320333c3c0824ccebe9dcfeb26439f0e743
```

> 作用：**对某个树对象【项目快照】进行一次提交，并备注提交的信息。**
>
> - `echo 'first commit'`：本次提交的备注信息
> - `[树对象的 hash]`：提交的具体树对象【项目快照】
>
> > 等价于 `git commit -m 'first commit'`

##### 查看提交对象

```shell
$git cat-file -p [提交对象的 hash]

$git cat-file -t [提交对象的 hash]
# commit
```

返回：

```shell
tree 84a225d8da142ada585856c613ed573a5f389132   # 提交对象指向的 tree 树对象 hash
author huang <1046129660@qq.com> 1637681081 +0800	# 项目作者信息
committer huang <1046129660@qq.com> 1637681081 +0800 # 本次提交者信息

first commit  # 本次提交的备注信息
```

> 提交对象的格式很简单：
>
> 它先指定一个顶层树对象，代表当前项目快照；然后是作者/提交者信息（依据你的 user.name 和 user.email 配置来设定，外加一个时间戳）；留空一行，最后是提交注释

##### 提交对象的父子关系

`commit` 提交对象最有趣的地方在于它**具备父子关系**，表示为**自顶向下的链式结构**。

每一次提交操作之后，若是第一次提交则作为根提交记录存在，若不是，则会在每次提交之后都保存指向上一次的提交对象的 hash 。

之所以保存上一次提交对象的 hash 索引的目的就是为了==**版本回滚**==。

而 `commit`  提交对象具备的父子关系就是为了==**能更好的根据提交对象的 hash 索引来指定项目回滚到具体的某个版本**==。

###### 指令

```shell
echo 'second commit' | git commit-tree [树对象的 hash] -p [上一次提交对象的 hash]
```

> 作用：**提交某个树对象【项目快照】的同时保存上一次的提交记录，便于版本回滚**。

再次查看：

```shell
tree 84a225d8da142ada585856c613ed573a5f389132
parent 6e4e6320333c3c0824ccebe9dcfeb26439f0e743  # 上一次 commit 对象提交的记录
author huang <1046129660@qq.com> 1637681654 +0800
committer huang <1046129660@qq.com> 1637681654 +0800

second commit
```

- `parent`：指向上一次 commit 对象提交的记录。

##### 图解

![](git-media/commit 对象的结构图.png)

由此图可以看出，每次 `commit` 对象提交都会指向一个 tree 树对象【项目快照】，这是 Git 内部所管理的，外部无需关心；而每次又有新的提交后，都会产生一个 `parent`  变量来指向上一次的提交，便于版本回滚，并形成自顶向下的链式结构；而版本回滚的操作，就是**将当前 `commit`  对象指向的引用变更到某个想要切换的 `commit`  对象即可获取到对应的 `tree`  树对象【项目快照】，完成版本回滚的操作**。

## 高层概念

> 高层命令就是对 Git 底层命令一系列操作的抽象

### 基本流程

#### init 初始化仓库

```shell
$git init
```

作用：初始化后，在当前目录下会出现一个名为 `.git` 的隐藏目录，所有 Git 需要的数据和资源都存放在这个目录中。不过目前，仅仅是按照既有的结构框架初始化好了里边所有的文件和目录，还没有开始**跟踪**管理项目中的任何一个文件。

#### add 添加到暂存区

```shell
$git add [目录文件名 | ./(当前目录所有修改的文件)]
```

- > **`git add`** 是以下两个底层命令的结合：
  >
  > ​	>> **`git hash-object -w ...`**  
  >
  > ​			# 将修改的文件添加到本地版本库作为版本记录，并生成一个 hash。有 n 个修改的文件，则会执行 n 次。
  >
  > ​	>>  **`git update-index`**     
  >
  > ​			# 将版本库中的文件版本记录存入到暂存区，并创建一个对应的树对象。

作用：==**将当前工作区中改动的文件添加到暂存区中作为文件版本记录**==。

真实的内部流程：

> 先通过 `hash-object`  将修改的文件内容生成一个 hash 值存储到 `.git/objects` 版本库中，再从版本库中提取该文件执行 `update-index` 放入到暂存区中。当每一次 `git add` 之后，都会在版本库中生成新的文件版本记录【增量】，而暂存区中则是该文件的最新记录【覆盖】。

> 注：**至于那些工作区未曾改动的文件，由于文件内容不变，hash 不变，故不会生成版本记录到版本库中，也就不会存入暂存区**。

#### commit 提交到本地版本库

```shell
$git commit
# 输入注释信息
```

作用：==**将当前暂存区的内容添加到本地版本库中**==。

> 表示要进入 vim 编辑器页面输入**多行的注释提交信息**
>
> > 注意：注释内容不可以写在带有 `#` 注释的区域，否则会被 Git 当成注释信息来处理，不会进行提交。

![](git-media/git commit.png)

真实的内部流程：

> 之后，当用户 `git commit` 执行提交操作时，Git 会参照暂存区中的内容执行 `write-tree` 生成一个树对象并存入版本库中，提取当前 HEAD 指针指向的树对象，执行 `commit-tree`，注入一些提交信息，最后封装成 `commit`  提交对象，存入版本库中。

总结：一个完整的 Git 流程至少包含一个 blob 数据对象、一个 tree 树对象、一个 commit 提交对象。

##### 参数附带

###### -m 单行注释

```shell
$git commit -m "注释信息"
```

- `-m`：表示要输入的 `message` 单行注释信息。

> **`git commit`** 是以下两个底层命令的结合：
>
> ​	>> **`git write-tree`**  
>
> ​			# 将指定的封装了暂存区信息的 树对象写入到版本库中，并返回一个 hash，代表版本记录。
>
> ​	>>  **`git commit-tree`**     
>
> ​			# 提取一个树对象，并注入相对应的提交信息，封装成一个 commit 提交对象，存入到本地版本库中，待 push。

###### -a 简写

```shell
$git commit -a -m '注释信息'
```

- `-a`：表示跳过 `git add` 命令的输入。

注意：**`-a` 的前提是该文件是已跟踪状态，即之前执行过 `git add` 存入暂存区才可以**。

> 表面上看似是跳过了暂存区的步骤，实际上 Git 内部还是会帮你搞定 `git add` 跟 `git commit`  两条命令的执行。

#### 工作流程图解

![](git-media/Git 内部工作流程.png)

### 文件状态管理

#### 概念

​	工作区目录下的所有文件都不外乎两种状态：**已跟踪**、**未跟踪**。

​	已跟踪的文件是指==**本来就纳入到 Git 版本控制管理的文件**==，在上次快照中有它们的记录，工作一段时间后，它们的状态可能是**已提交、已修改、已暂存**。

​	未跟踪的文件是==**指在 git init  之前就存在的文件**==，在初始化之后未将该文件纳入到 Git 版本控制管理中。它们既没有上次更新时的快照，也不在当前的暂存区。

> 初次克隆某个仓库时，工作区目录下的所有文件属于已跟踪文件，且状态是已提交；在编辑过某些文件后，Git 将这些文件都标记为已修改。我们逐步把修改过的文件放到暂存区域，直到最后一次性提交所有这些暂存起来的文件。

#### 文件状态变化周期

![](git-media/Git 文件状态变化周期.png)

- `untracked`：未跟踪  >>>  添加了文件 【`unmodified`】
- `unmodified`：未修改  >>>  编辑了文件【`modified`】
- `modified`：已修改  >>>  存入暂存区【`staged`】
- `staged`：已暂存  >>>  `commit`  提交【`unmodified`】

#### 检查当前文件状态

```shell
$git status
```

作用：**确定当前文件处于什么状态**。**（已跟踪（已提交、已暂存、已修改） 未跟踪）**

##### 克隆仓库后的文件

如果在克隆仓库之后立即执行此命令，会看到类似这样的输出：

```shell
$> git status

On branch master
nothing to commit, working directory clean
```

> 表示所在的工作区相当干净。换句话说，所有已跟踪文件在上次提交后都未被修改过。此外，上面的信息还表明，当前目录下没有出现任何处于未跟踪的新文件，否则 Git 会在这里列出来。最后，该命令还显示了当前所在的分支是 master，这是默认的分支名称，实际上是可以修改的。

##### 未跟踪文件

如果创建一个新文件 README，保存退出后执行 `git status` 会看到 README 文件出现在未跟踪列表中：

```shell
$> git status

On branch master
Untracked files: # 未跟踪文件
 (use "git add <file>..." to include in what will be committed)
 README
nothing added to commit but untracked files present (use "git add" to track) # 使用 git add 标记为跟踪
```

> 在状态报告中可以看到新建的 README 文件出现在 `Untracked files` 下面。未跟踪的文件意味着 Git 在之前的快照（提交）中没有这些文件；Git 不会自动将之纳入跟踪范围，除非你明确告诉 Git “我需要跟踪该文件”，因而不用担心把临时文件什么的也归入版本管理。

##### 跟踪新文件（暂存）

执行以下命令：

```shell
$git add [filename]
$git status

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
  (use "git reset <file>..." to unstage)
        new file:   README.md
```

可以看到：

>  README  文件已被跟踪，并处于暂存状态。
>
>  > 只要是在 `Change to be committed` 这句话下面的都表示处于暂存状态【下一步是提交】，如果此时提交，那么该文件此时此刻的版本将被留存在历史记录中。
>
>  > 在 `git add` 后面可以指明要跟踪的文件和文件路径。如果是目录的话，就说明要递归跟踪该目录下的所有文件。
>  >
>  > 译注：其实 `git add` 的潜台词是把目标文件快照放入暂存区域，即 `add file to staged area`，同时未曾跟踪过的文件标记为已跟踪。

##### 暂存已修改文件

现在 README 文件都已暂存，下次提交时就会一并记录到仓库。假设此时，你想要在 README 里再加条注释，重新编辑存盘后，准备好提交。不过且慢，再运行 git status 看看：

```shell
$git status

On branch master
Changes to be committed: # 告诉我们下一步应该要提交此文件。
 (use "git reset HEAD <file>..." to unstage)
 new file: README
Changes not staged for commit: # 告诉我们下一步应该去提交之前的暂存
 (use "git add <file>..." to update what will be committed)
 (use "git checkout -- <file>..." to discard changes in working directory)
 modified: README
```

> README 文件出现了两次！一次算已修改，一次算已暂存，这怎么可能呢？好吧，实际上 Git 只不过暂存了你运行 git add 命令时的版本，如果现在提交，那么提交的是添加注释前的版本，而非当前工作目录中的版本。所以，运行了 git add 之后又作了修订的文件，需要重新运行 git add 把最新版本重新暂存起来：

```shell
$ git add README
$ git status

On branch master
Changes to be committed:
 (use "git reset HEAD <file>..." to unstage)
 new file: README
```

小结：**已暂存：绿色，已修改：红色，已提交：啥都没有**。

#### 查看暂存和未暂存文件

实际上 `git status`  的显示比较简单，仅仅只是列出了修改过的文件，如果要看具体修改了什么地方，可以通过 `git diff` 命令来查看。

##### 修改后未暂存

```shell
$git diff

diff --git a/README.md b/README.md
index d905d9d..2dfd801 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,4 @@
-e
# 修改的内容 ∨
+wdwdhwuhdwi
+
+
+dwadawe
```

> 作用：**查看工作区目录下所有修改过，但未暂存的文件（未执行 `git add `）**。

##### 暂存后未提交

```shell
$git diff --staged / --cached

diff --git a/README.md b/README.md # 暂存后未提交文件
new file mode 100644  # 模文件式
index 0000000..d905d9d # 文件的暂存区索引
--- /dev/null
+++ b/README.md
@@ -0,0 +1 @@
+e
```

> 作用：**查看暂存区中未提交的文件（未执行 `git  commit`）**。

#### 被删除文件的状态

当从工作区目录中删除了某个文件，再执行 `git status` 查看状态时，会提示如下信息：

```shell
$rm README.md
$git status

On branch master
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

> 可以看到，**任何工作区的文件改动，包括修改、删除、增加，在 Git 眼中，都是修改状态**。只不过提示的信息不同：
>
> - **`new  file`：新增的文件**
> - **`modified`：修改的文件**
> - **`deleted`：删除的文件**

此时，由于文件状态是符合 Git 流程的，所以还是可以执行 `git add` 、`git commit`  等一系列操作。

```shell
$git add

On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    README.md # 此时由 未跟踪的红色 转为 已跟踪的绿色

$git commit -m 'deleted README.md'
[master 13f3587] deleted README.md
 1 file changed, 4 deletions(-)
 delete mode 100644 README.md
```

此时，再查看暂存区与版本库信息：

```shell
$ git ls-files -s
# 未输出任何信息

$ find .git/objects/ -type f
.git/objects/13/f3587365844abfa7ec8599020cf3532dd9f9e5
.git/objects/2d/fd8014f9ce0d377fdc4694016aa957a51f7a69
.git/objects/63/5dac506a927cf1b53c284bfd9151d382bbc39e
.git/objects/65/91a864d2dd3365486bab5ebedc443bf03a5008
.git/objects/76/4c56f52bb309aa0cc5bb8c7a70dadeb45e3094
```

> 可以看到，==**暂存区中的记录随着工作区文件的删除而删除，但版本库中的信息，却是随着 `git commit`  操作的执行而新增了一条树对象【项目记录】，只不过这条新增的树对象之中并未包含任何表示文件内容的 blob 数据对象**==。由此，这个**被删除的文件并不会再纳入到 Git 版本管理中**了，因为没有任何树对象指向该文件。

#### 被重命名文件的状态

当为工作区目录某个文件重命名之后，再执行 `git status` 查看状态时，会提示如下信息：

```shell
$mv REAMDE.md REAME
$git status

On branch master
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README

no changes added to commit (use "git add" and/or "git commit -a")

```

> 可以看到，工作区目录文件的重命名操作，在 Git 内部是**先删除源文件，再新增一个文件**。
>
> `rm` 指令相当于是一次性执行了以下三条命令：
>
> - mv README.txt README​
>
> - rm README.txt
> - git add README

故还需要为重命名的文件执行一次 `git add` 表示将重新跟踪重命名的文件：

```shell
$git add README
$git status

On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        renamed:    README.md -> README
```

> 于此，重命名文件的状态在 Git 中表示 **`renamed`**。在内部的细节流程中，重命名文件的操作需要进行一套完整的 `add > commit` 流程。

## 分支操作

几乎所有的版本控制系统都支持分支。使用分支意味着你可以把你的工作从开发主线上分离出来，以免影响开发主线。

> 在分支中，在基于主分支已有代码的基础上，你可以进行任意的操作，并且完全不用担心会污染主分支，相当于是拉了一个主分支的副本出来。在实际工作中，当想实验性的开发一个功能时，可以利用分支来完成该实验功能的实现，若功能实现效果达到预期需求，则可以将该分支合并到主分支中作为一个功能的完善；就算分支上开发的实验功能效果不完美，也尽可以删除该分支，而相关无事。

在很多版本控制系统中，分支是一个略微低效的过程——常常需要完全创建一个源代码目录的副本。对于大型项目来说，这样的过程会耗费很长时间。（SVN就是如此，往往从 SVN 中切换一个分支要等许久）

而 Git 的分支是极其轻量且高效的，是 Git 的一大必杀技，也正因为这一特性，使得 Git 从众多版本控制系统中脱颖而出。

### 分支的本质

分支的本质 ：**多个 commit 提交对象的集合，单个提交对象是一个快照。分支在某个时刻只会指向其中一个提交【快照】，而默认的分支别名为 `master`** 。

HEAD：**是一个可变指针，所有的分支都有机会被 HEAD 所引用（HEAD 一个时刻只会指向一个分支，默认为 `master` 分支），当项目有新的提交时，HEAD 会携带当前持有的分支往前移动。切换分支时其实就是改变 HEAD 文件的 refs 内容，从而指向不同的分支（提交对象）**。	

#### **分支原理**

#####  .git/refs **目录** 

这个目录中保存了分支及其对应的提交对象

##### HEAD **引用** 

当运行类似于 git branch (branchname) 这样的命令时，Git会取得当前所在分支最新提交对应的 SHA-1 值，并将其加入你想要创建的

任何新分支中。当你执行 git branch (branchname) 时，Git 如何知道最新提交的 SHA-1 值呢？ 答案是 HEAD 文件。

**HEAD 文件是一个符号引用（symbolic reference），指向目前所在的分支**。 所谓符号引用，意味着它并不像普通引用那样包含一个 SHA-1 值。它是一个指向其他引用的指针。

#### 分离头指针

![](git-media/Git 分离头指针.png)

##### 解决方案

解决的办法是：**在当前提交上重新创建一个分支，让 HEAD 指向 新分支，新分支指向 commit ，完成统一**。

![](git-media/Git 分离头指针--解决办法.png)

#### 分支类别

##### 长期分支

![](git-media/Git 长期分支.png)

许多使用 Git 的开发者都喜欢使用这种方式来工作，比如只在 master 分支上保留完全稳定的代码——有可能仅仅是已经发布或即将发布的代码。 他们还有一些名为 develop 或者 next 的平行分支，被用来做后续开发或者测试稳定性——这些分支不必保持绝对稳定，但是一旦达到稳定状态，它们就可以被合并入 master 分支了。等待下一次的发布。随着你的提交而不断右移的指针。稳定分支的指针总是在提交历史中落后一大截，而前沿分支的指针往往比较靠前。

![](git-media/Git 长期分支历史图.png)

###### production 分支

> （主线分支用于发版，不会直接改）

###### master 分支

​	这个分支只能从其他分支合并，不能在这个分支直接修改

###### develop 分支

> （开发分支）

​	这个分支是我们是我们的主开发分支，包含所有要发布到下一个 release 的代码，这个主要合并与其他分支，比如 feature分支。

###### feature 分支

> （新功能分支）

​	这个分支主要是用来开发一个新的功能，一旦开发完成，我们合并回 develop 分支进入下一个 release 。

###### release 分支

> （偏向测试）

​	当你需要一个发布一个新 release 的时候，我们基于develop分支创建一个 release 分支，完成 release 后，我们合并到 master 和develop 分支。

###### hotfix 分支

> （紧急bug发布）

​	当我们在 production 发现新的Bug时候，我们需要创建一个 hotfix, 完成 hotfix 后，我们合并回 master 和 develop 分支，所以 hotfix的改动会进入下一个 release。

##### 特性分支 (topic)

 特性分支是一种短期分支，它被用来实现单一特性或其相关工作。 即 **基于某个分支创建来实现某种功能的子分支**。

### branch 命令

#### 创建分支

```shell
$git branch [分支名]
```

作用：创建了一个可以移动的新指针，这会在当前的提交对象上创建一个指针。默认以 `master` 为主分支衍生出的分支。

> 但该指令并不会自动的切换到新分支去，该命令仅仅是创建一个当前分支的副本出来给新分支引用。
>
> 此时的 HEAD 还是指向 `master`，而 `master` 内部保存的是最后一次的提交对象。

![](git-media/git branch.png)



#### 查看分支

##### 本地分支

```shell
$ git branch
```

作用：**列出本地仓库的所有已创建分支**。

###### 底层

当 `git init` 创建一个新项目，并书写了第一次工作区时，此时还并未提交，由于没有生成任何 `commit`  提交对象，所以 `.git/refs/heads` 内部是空的【并没有想象中的 `master`】；而也正因为此，由于 `master` 主分支没有指向任何 commit  提交对象的 hash ，所以当执行 `git branch` 查看时，并没有任何分支列表可供查看。

![](git-media/git 分支底层理解.png)

- 由此图可以理解到，其实 **==git branch 列出的都是每个已提交的分支==**。

> 原因：**任何分支的内部都是依靠着 commit 提交对象来指向的，HEAD >>> 分支 >>> commit 提交对象**。
>
> 这点，可以从 `git log` 中查看到：
>
> ```shell
> $ git log --oneline
> 13f3587 (HEAD -> develop, master, damu) deleted README.md
> dca2ba8 dw
> 6591a86 adw
> 764c56f dwdjiwjdoiwj :
> ```
>
> > 当前指向的分支 develop，意味着当前期间每次 commit 提交之后更新的是 `develop` 分支中的代码。而其他的 `master`、`damu` 分支都是保持着其最后一次的提交记录。
>
> > 初始化的 `master` 主分支由于没有指向任何 commit 提交对象，所以 `git branch` 分支列表为空。
>
> > 而如果是 `master` 分支中有提交记录的，那么从 `master` 分支中创建出的子分支， 执行 `git branch` 也是可以看到的。因为从 `master` 分支创建的子分支其指向的就是 `master` 分支所指向的 commit 提交对象。【**子承父业**】
> >
> > ![](git-media/git branch 底层理解--已有分支.png)

> **当项目提交时，HEAD 会带着指向的 master 找到本次提交对象的 hash ，并保存到 `master` 内部中更新为最新一次的版本记录。**

##### 查看本地和远程分支

```shell
git branch -a     # 查看本地和远程的所有分支
```

##### 查看远程分支

```shell
git branch -r # 查看远程所有分支
```

#### 删除分支

##### -d 已合并分支

```shell
$git branch -d [分支名]
```

作用：删除指定的已修改且已合并 / 未修改的子分支。

> 注意：如果删除的子分支内的代码在原主分支基础上有所修改，但未合并。则会报如下错误：
>
> ```shell
> $ git branch -d develop
> error: Cannot delete branch 'develop' checked out at 'C:/Users/10461/Desktop/SkillsWork/Git/test5'
> ```
>
> > > Git 规定，已修改、但未合并的分支视为一个谨慎操作的节点，不应该随意删除，所以需要 `-D` 参数来强制删除。

##### -D 未合并分支

```shell
$git branch -D [分支名]
```

作用：强制删除指定的未合并分支。

#### -v 查看分支最新提交

```shell
$ git branch -v
* develop 5a7bcf9 init develop
  master  44ea4da develop base
```

作用：说白了，就是查看每个分支指向的最后一次的 commit 提交对象。

##### 底层

假设有 `develop`、`damu` 两个分支，`damu` 分支是从 `develop` 分支中衍生出来的，则 **`branch -v` 展示出来的 `damu` 分支指向的提交对象与 `develop` 分支所指向的提交对象一致**。

```shell
10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/test5 (damu)
$ git branch -v
* damu	  1a11547 add file
  develop 1a11547 add file
  master  ad51a5d init
```

若第一次在 `develop` 分支中修改了文件，再切换到 `damu` 分支是可行的，此时会提示：

```shell
$ git checkout damu
Switched to branch 'damu'
M       a.dada
```

而如果**将在 `develop` 分支中修改的代码，切换到 `damu` 分支进行第一次的 `commit -m` 提交，那么此时 `damu` 就会指向该提交对象**，从而 `damu` 分支也有了第一次自己的提交记录。

这点，可以从 `git branch -v` 中看出：

```shell
10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/test5 (damu)
$ git branch -v
* damu    8be850d 213
  develop 1a11547 add file
  master  ad51a5d init
```

而之后若再想要实现此操作，就会报错。

```shell
$ git checkout damu
error: Your local changes to the following files would be overwritten by checkout:
        a.dada
Please commit your changes or stash them before you switch branches.
Aborting
```

##### 总结

> 由此可以理解到：**由主分支创建的子分支，一开始指向的是同一个提交对象；这意味着主分支是子分支是完全一致的；可以实现在主分支下修改代码，再切换到子分支下提交的，这样更新的代码就会提交到子分支上，并指向最新的提交对象，此时主分支才与子分支是真正意义上的不一致。再之后想要实现此操作，则不可行，会报错。**
>
> ```shell
> $ git checkout damu
> error: Your local changes to the following files would be overwritten by checkout:
>         a.dada
> Please commit your changes or stash them before you switch branches.
> Aborting
> ```

#### 版本穿梭

```shell
$git branch [分支名] [提交对象的 hash]
```

作用：新建一个分支并使该分支指向指定的提交对象。意为版本穿梭，也叫“时光机”。

- 该命令最大的作用：**可以通过指定某个历史版本的提交 hash 来回滚到指定的项目记录，从而实现自由穿梭在众多版本记录中。**

```shell
10461@HKJ-PC MINGW64 ~/Desktop/SkillsWork/Git/example3 (damu)
$ git log --oneline --decorate --graph --all
* 32a4ec2 (HEAD -> damu) del a.txt
* 13f3587 (master, develop) deleted README.md
* dca2ba8 dw
* 6591a86 adw
* 764c56f dwdjiwjdoiwj :
```

```shell
$ git branch name 13f3587 # 穿梭到上一个版本
```

#### 查看已合并的分支

```shell
git branch --merged
```

> 作用：**查看哪些分支已经合并到当前分支**。
>
> 描述：**在这个列表中分支名字前没有 * 号的分支通常可以使用 `git branch -d` 删除掉**。

#### 查看未合并的分支

```shell
git branch --no-merged
```

> 作用：**查看所有包含未合并工作的分支**。
>
> **一旦出现在此列表中的分支，应该观察一下是否可合并。**
>
> > 尝试使用 git branch -d 命令删除在这个列表中的分支时会失败。如果真的想要删除分支并丢掉那些工作，可以使用 -D 选项强制删除它。

#### -m 重命名分支

需要将一个分支的名称修改为指定名称，执行如下步骤：

1、先切换到旧分支：

```shell
git checkout [old branch]
```

2、将旧分支最新的远程仓库代码 pull 下来，与本地仓库同步：

```shell
git pull origin [old branch]
```

3、重命名旧分支：

```shell
git branch -m [old branch] [new branch]
```

4、将创建的本地新分支 push 到远程仓库

```shell
git push --set-upstream [new branch]
```

5、删除远程仓库的旧分支：

```shell
git push origin --delete [old branch]
```

原理：

- **本次仓库：建立一个与旧分支代码同步的新分支，再推送到远程仓库**
  - **此时同时存在两个代码相同的分支**
- **远程仓库：直接删除不用的旧分支，这样只剩下改名后的新分支**



### log 查看分支结构

理解为：**查看当前项目所衍生的所有子分支的提交记录的历史组织结构。**

#### 当前分支

```shell
$git log --oneline --decorate
```

作用：查看当前分支的结构（包括主分支、子分支的切换、提交过程）。

![](git-media/git log--oneline --decorate.png)

注：**前面有`()` 代表刚切换了分支后提交的，没有 `()` 的代表是同一个分支下提交的多个**。**以 `()` 来划分每个分支的提交记录范围**。

> **HEAD -> 则是指向当前提交的分支，后面紧随着的则是没有任何改动、未提交的分支。**

#### 所有分支

```shell
$git log --oneline --decorate --all
```

作用：查看当前项目所有分支的结构（包括主分支、所有子分支的切换、提交过程）。

![](git-media/git log --oneline --decorate --all.png)

#### 图形所有分支

```shell
$git log --oneline --decorate --graph --all
```

作用：以更友好的图形来查看当前项目所有分支的组织结构（包括主分支、所有子分支的切换、提交过程）。

![](git-media/git log --oneline --decorate --graph --all.png)

> 由此结构图可以看到：分为 `master`、`develop` 、`damu`、`datas`、`data` 分支。其中除了 `data` 分支没有任何改动，其他的分支都是已改动且提交的新项目记录。



### checkout 命令

#### 切换分支

Git 提供了 `checkout` 命令来进行分支的切换，每个分支代表一个工作目录，每次切换分支后都会更改以下三个文件：

-  `HEAD` 文件指向更改为切换的分支名，分支指向最新的 提交对象
-  `暂存区` 变为切换的分支所属的暂存区
- `工作目录` 变为切换的分支对应的工作区

```shell
git checkout [分支名]
```

内部工作流：

- **git checkout testing**

![](git-media/git 切换分支流程1.png)

- **做出修改，再提交**

![](git-media/git 切换分支流程2.png)

- **切回** **master**

![](git-media/git 切换分支流程3.png)

注意：分支切换会改变你工作目录中的文件在切换分支时，一定要注意你工作目录里的文件会被改变。如果是切换到一个较旧的分支，你的工作目录会恢复到该分支最后一次提交时的样子。如果Git 不能干净利落地完成这个任务，它将禁止切换分支。

故：**每次在切换分支前提交一下当前分支**

#### -b 创建/切换新分支

`checkout` 命令除了能切换分支之前，还可以给定 `-b` 参数**基于当前分支来创建一个新分支并切换**。

```shell
git checkout -b [新分支名]
```

注意：当切换的分支名包含有 `#` 等特殊字符时，需要使用 `""` 双引号包裹。

```shell
git checkout -b "#53"
```

#### 分支污染【踩坑】

分支的污染主要体现在**第一次初始化分支未提交的**时候，当创建一个新分支并初始化，但并未 `add -> commit ` 跟踪提交暂存后，又切换到了其他分支，虽然可以切换成功，但是上一个分支所创建的文件会存在于切换的分支区域中，从而形成分支污染。

建议：在每次切换分支之前都建议先提交，否则会造成对其他分支的污染。

#### 切换分支的注意点

在切换分支的时候一定要保证当前分支是干净的！！！

- 允许切换分支：
  - 分支上所有的内容处于 `已提交` 状态
  - （避免）分支上的内容是初始化创建，处于 `未跟踪` 状态
  - （避免）分支上的内容是初始化创建，`已跟踪 > 已暂存 > 未提交` 状态
- 不允许切换分支：
  - 分支上所有的内容处于 `已修改` 状态，或 `已提交过的 => 已暂存`状态



### merge 命令

#### 场景

##### Git 分叉分支

所谓 “分叉分支” 即**在一个 `master` 分支上建立了多个分支并提交的状态**。

```shell
(master) --> commit
	checkout -b (develop)  --> commit
<- checkout master
	checkout -b (hotbug) --> commit
```

- `直接下游`： 即按照不同子分支提交的顺序，**最后一个提交的分支即是 `master` 分支的直接下游**，**而该子分支的 `直接上游` 就是 `master` 主分支**。

![](git-media/git 分支分叉.png)

#### 合并分支

采用 `git merge ` 命令可将指定分支合并到当前分支中。

```shell
git merge [branch Name]
```

> 在实际开发工作中，**为保证两个分支代码同步，减少冲突，一般首先会 `pull`  一下最新的远程代码，再 `merge`  合并指定的分支。**

```shell
git merge --abort
```

> 中止合并

#### 实际案例

##### 工作流：

​	1.开发某个网站。

​	2.为实现某个新的需求，创建一个分支。

​	3.在这个分支上开展工作。

​		正在此时，你突然接到一个电话说有个很严重的问题需要紧急修补。 你将按照如下方式来处理：

​		1.切换到你的线上分支（production branch）。

​		2.为这个紧急任务新建一个分支，并在其中修复它。

​		3.在测试通过之后，切换回线上分支，然后合并这个修补分支，最后将改动推送到线上分支。

​		4.切换回你最初工作的分支上，继续工作。

##### Git 流：

​	1、假设在 `master` 分支上，已经做出了一些提交。

​	2、你开设了一个 `iss53` 分支用于一些 `master` 分支上的功能检验。

> 此时的 `iss53` 分支是 master 分支的直接上游。
>
> ![](git-media/hot bug 解决的git 流.png)

​	3、此时，突然接到一个 `#53` 问题，需要紧急修复。这时你只需要提交 `iss53`  分支的修改，使分支环境足够干净之后，再切回到 `master`  分支来对 `#53` 问题进行处理即可。

> 注：当你切换分支时，Git 会重置你的工作目录、使其看起来像回到了你在那个分支上最后一次提交的样子。Git 会自动添加、删除、修改文件以确保此时你的工作目录与这个分支最后一次提交的样子一模一样。

​	4、接下来，你需要在 `master` 分支基础上建立一个 `hotfix` 分支用来紧急处理 `#53` 的 bug 问题，最后运行测试完毕之后，`merge` 合并到 `master` 分支并部署到线上。

合并前：

![](git-media/hot bug 解决的git 流2.png)

合并后：【之后即可删除 `hotfix` 分支，因为 ` master` 已经指向该位置，且不再需要它了】

![](git-media/hot bug 解决的git 流3.png)

#### 快进合并

> 以上这种形式叫做 “快进” 合并：由于当前 master 分支所指向的提交是你当前提交的直接上游，所以 Git 只是简单的将指针向前移动。 换句话说，当你试图合并两个分支时，如果顺着一个分支走下去能够到达另一个分支，那么 Git 在合并两者的时候，只会简单的将指针向前推进（指针右移），因为**这种情况下的合并操作没有需要解决的分歧**——这就叫做 “快进（fast-forward）。
>
> ![](git-media/Git 快进合并.png)

简单来说：**在一条开发线上的分支就叫快进合并。**

#### 典型合并

> **不在一条开发线上的分支叫典型合并**。

一般情况下，工作分支体系中，会存在有更早的分支，即**存在分叉分支**。早期的分支会与当前分支拥有一个分叉的起点，即**共同祖先**。

如下图：

![](git-media/Git 典型分支合并.png)

当想要将多个早期分支与当前分支合并在一起时，Git 不得不做一些额外的工作。

出现这种情况时，**Git 会使用两个分支的末端所指的快照（C4 和 C5）以及这两个分支的工作祖先（C2），做一个简单的三方合并**。

##### 三方合并

Git 会自动选取哪一个提交作为最优的共同祖先，并以此作为合并的基础。

![](git-media/Git 一次合并提交.png)

Git 会将此次三方合并的结果做成一个新的快照并且自动创建一个提交来指向它，这个被称作 **一次合并提交** （C4、C5、C6），它的特别之处在于它有不止一个父提交。

> 三方：C6 是一个空提交，它包含了 C4、C5 两个分支的提交内容。

#### 合并冲突

出现场景：**如果你在两个不同的分支中，对同一个文件的同一部分进行了不同的修改提交，Git 就没法干净的合并它们，在合并它们的时候就会产生冲突**。

> 例如 C4 和 C5 分支都对 `a.txt` 文件进行了同一个地方的修改，且都进行了提交，在合并它们的时候就会产生冲突。

Git 会出现如下提示：

![](git-media/Git 合并冲突.png)

```shell
冲突(内容): 合并冲突在a.txt # 表示两个分支的 a.txt 文件有不同的修改，需要进行择优处理。
自动合并失败;修复冲突，然后提交结果。
```

此时 Git 做了合并，但是没有自动地创建一个新的合并提交。Git 会暂停下来，等待你去解决合并产生的冲突。

#### 解决冲突/择优处理

##### Unmerged 未解决状态

可以在任意时刻使用 `git  status` 命令来查看哪些因包含合并冲突而未合并的（**unmerged**） 状态的文件，任何因为包含合并冲突而有待解决的文件，都会以未合并状态标识出来。

![](git-media/Git 合并冲突状态.png)

- **`git merge --abort` ：中止本次合并**。

- **`both modified` ： 表示两个分支都修改了 `a.txt` 文件而由此产生了合并冲突。**

  > 红色：表示为 **`冲突未合并文件`**。

**对比两个分支的冲突**：

> 我们需要做的就是 `vim a.txt` 来查看 `a.txt` 文件内的冲突位置并解决。
>
> ![](git-media/Git 合并冲突查看.png)

**<<<<< HEAD**

表示当前 `merge` 主动合并的分支所修改的 `a.txt` 的冲突位置内容。

**\>>>>> develop**

表示被动合并的分支所修改的 `a.txt` 的冲突位置内容。

> 我们要做的就是**择优处理**，**将它们两个不同的地方根据业务需求进行删改，并最终形成一个不影响业务功能的干净文件**。
>
> 最后，删除 `<<< HEAD`  和 `>>>> develop` 两个文本内容。

##### merged  已解决状态

当按照上面的处理，解决了冲突之后，可通过 `git status` 看到如下文件状态：

![](git-media/Git 解决冲突并标记提交.png)

- **`modified` ：绿色，表示合并冲突已经解决，uncommit 待提交状态。**

流程：使用 **`git add .`** 将解决了冲突的文件重新标记并跟踪，最后 **`git commit `** 提交即可完成本次的合并冲突。

> `(master|MERGING)` 也会变为 `(master)`

分支提交结构：

![](git-media/GIt 典型合并的分支提交结构.png)





## Git 存储

### 简介

Git 提供了 `stash` 存储的功能，即当你在工作到一半突然需要切换到另一个分支上，但又不想提交时，可将当前做出的修改通过 `git stash` 命令存储起来，之后再从其中重新读取之前的状态。

#### 注意事项

若修改的文件没有执行 `git add`  即未被跟踪，则该文件不会被 `git stash` 存储，会提示 `No local changes to save`。

### git stash

```shell
git stash

Saved working directory and index state WIP on master: 4fae394 a
```

作用：将未完成的修改保存到一个栈上，在任何时候都可以重新应用这些改动。

> `git stash` 其实会帮你做一次提交，只不过不被 `git log`  记录。

#### git stash list

```shell
$ git stash list
stash@{0}: WIP on master: 4fae394 a
```

作用：查看当前 Git 存储的栈空间。

#### git stash apply

```shell
$ git stash apply stash@{0}
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   b
```

作用：重新应用某个分支的修改状态。

#### git stash pop

```shell
$git stash pop [stash@{0}]

On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   b

Dropped stash@{1} (748234869014c1bbbea8abcc1c781abfbace25ee)
```

作用：应用栈上存储的 `stash@{0}` 改动，并移除它。

#### git stash drop

```shell
$ git stash drop stash@{0}

Dropped stash@{0} (e1aaddefd1f1c2500822a1a8753f3e53445585ff)
```

作用：移除 Git 栈上存储的 `stash@{0}` 的改动。

## Git 后悔药

Git 后悔药是指在 Git 工作系统中的任意位置的修改都可以进行撤回或回滚操作。

首先来看三大分区的流程图：

![](git-media/三大分区的转换关系.png)

可以看出，Git 能够实现回滚操作的位置主要是三大分区：`工作目录`、`暂存区`、`本地版本库`。

注意：**一切撤销回滚的操作都是基于文件被 Git 系统跟踪监听的状态，即执行了 `git add` 命令**。否则会提示：

> error: pathspec 'init.txt' did not match any file(s) known to git 【没有匹配到任何已知的 git 文件】

### 工作目录 checkout

针对工作目录的修改撤销，Git 主要提供了以下两种方式：

#### checkout -- [file]

> 注：这是 Git 的早期命令，在Git @2.26.0 之后便不推荐这么做。后期推荐使用 `restore` 命令。

语法：

- **`[file]` ：撤销单个文件的修改**
- **`.` ：撤销所有文件的修改**

```shell
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory) 
  # 使用"git restore …"丢弃工作目录中的更改
        modified:   init.txt

no changes added to commit (use "git add" and/or "git commit -a")

$ git checkout -- init.txt

$ git status
On branch master
nothing to commit, working tree clean
```

作用：**撤销针对当前工作目录的上一次更改**。

原理：`checkout` 切换分支会重新覆盖工作目录。

#### restore [file]

语法：

- **`[file]` ：撤销单个文件的修改**
- **`.` ：撤销所有文件的修改**

```shell
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory) 
  # 使用"git restore …"丢弃工作目录中的更改
        modified:   init.txt

no changes added to commit (use "git add" and/or "git commit -a")

$ git restore init.txt

$ git status
On branch master
nothing to commit, working tree clean
```

作用：**撤销针对当前工作目录的上一次更改**。

### 暂存区 add

Git 提供了几种方式来将文件**从 `已跟踪` 状态回滚到 `未跟踪` 状态**：

已跟踪：

![](git-media/Git add.png)

#### reset [file]

> 早期不推荐指令

```shell
git reset a.txt/.
```

作用：将文件撤回到 `未跟踪` 状态

#### reset HEAD [file]

> 早期不推荐指令

```shell
git reset HEAD a.txt/.
```

作用：**重置 `HEAD` 指向的同时将文件撤回到 `未跟踪` 状态**。

#### restore --staged [file]

> 推荐指令

```shell
git restore --staged a.txt/.
```

作用：**将文件撤回到 `未跟踪` 状态**。

未跟踪状态：

![](git-media/git 撤回 add.png)

#### rm -r --cached

```shell
$git rm -r --cached [. || fileName]
```

作用：**删除暂存区文件**。

> \$ git ls-files -s
> 100644 d905d9da82c97264ab6f4920e20242e088850ce9 0       a,nd
>
> \$ git rm -r --cached .
> rm 'a,nd'

### 本地库 commit

>  **本地库的回滚操作对应的是 `commit` 提交的撤销操作**。

`commit` 提交的撤回系列操作主要有以下场景：

#### 修改已提交的备注信息

##### --amend

当你修改了某些文件并提交之后发现 `commit message` 提交的备注信息写错了，那么可以通过 `--amend` 参数来修改：

```shell
$ git commit -m "init commit"
$ git add .
$ git commit --amend
```

注意：**`--amend` 参数只针对上一次提交的备注信息更改，不包含对 commit 提交对象本身的撤回**。

> `--amend` 指令会进入 `vim` 文本编辑器页面来支持你修改上一次 `commit` 提交的任何表面信息。
>
> 注：`--amend` 指令会帮你重新提交一次，相当于有两次提交，只不过最后一次会覆盖上一次的提交。
>
> ![](git-media/git commit --amend.png)

#### 删除上次提交

##### reset 三部曲

> `reset` 指令主要用于撤销、删除等重置操作。

注意：**删除上次提交后本地和远程仓库的数据都将被删除，故在删除上次提交时，记得备份数据！**

语法：

```shell
$git reset [--soft | --mixed | --hard | --merge | --keep ] [-q] [ HEAD || commit hash]
```

作用：**实现对`工作目录`、`暂存区`、`commit` 一系列流程的撤销操作。**

说明：

- HEAD：**将 HEAD 指针往前顺移**。
  - **`HEAD` ：删除当前最新的提交**
  - **`HEAD^ / HEAD~`：删除上一次提交**
  - **`HEAD^^ / HEAD~2`：删除上上次提交**
  - ...
- `<commit hash>`： **直接跳到某次提交。**

###### reset 与 checkout 的区别

一个 Git 系统的指引流程主要有三部分参与：**`HEAD 分支指向`、`Index 暂存区`、`Working Directory 工作目录`**。

![](git-media/git reset.png)

reset 与 checkout 的区别就在于：

- **reset 会移动 HEAD 分支的指向，而 checkout 只会移动 HEAD 自身来指向另一个分支。**

如图：

![](git-media/Git 分离头指针.png)

`git reset`  命令提供了 3 个参数来针对 `HEAD 分支指向`、`Index 暂存区`、`Working Directory 工作目录` 三部分的撤销操作：

###### --soft

```shell
git reset --soft [HEAD^ | <commit hash>]
```

作用：**撤销 commit 提交，不撤销 git add，不删除工作空间改动代码**。

> **本地仓库、暂存区、工作区**都不改变。

![](git-media/git reset.png)

![](git-media/git reset --soft.png)

###### --mixed

> 默认参数：`git reset --mixed HEAD^` 和 `git reset HEAD^` 效果是一样的。

```shell
git reset --mixed [HEAD^ | <commit hash>]
```

作用：**撤销 commit 提交，撤销 git add ，不删除工作空间改动代码**。

> **修改暂存区的内容 >> 工作区、本地仓库不变**。

![](git-media/git reset --mixed.png)

![](git-media/git reset --mixed 代码.png)

###### --hard <慎用>

```shell
git reset --hard [HEAD^ | <commit hash>]
```

作用：**撤销 commit 提交，撤销 git add 状态，删除工作空间改动代码**。 

> **修改暂存区、工作区的内容**，本地仓库不变。

注意：完成这个操作后，就**完全恢复到了上一次的commit状态**。**这个操作相当于是完全重置，会删除很多文件，慎用！**

![](git-media/git reset --hard.png)

![](git-media/git reset --hard 代码.png)

##### revert HEAD

```shell
git revert HEAD <[commit Hash]|''>
```

作用：**放弃指定 `commit hash` 提交的修改，但是会生成一次新的提交，需要填写新的注释，以前的 `git los` 历史记录都在。**

- `''` ：不给 `commit hash` 则指向最近一次的提交
- `commit hash`：指定某次提交，并以此为基础重新生成一次提交。

![](git-media/GIt 删除上次提交-revert.png)

###### reset 和 revert 的区别

- reset：**将 HEAD 指针指向到指定提交，`git log` 历史记录中不会出现放弃的提交记录**。
- revert：**放弃指定 `commit hash` 提交的修改，但是会生成一次新的提交，需要填写新的注释，以前的 `git los` 历史记录都在。**

##### checkout

###### 不带路径

- **git checkout [branch]**

`运行 git checkout [branch] 与运行 git reset --hard [branch] 非常相似，它会更新三者使其看起来像 [branch]`。

不过有两点重要的区别：

1、**首先不同于 reset --hard 指令，checkout 对工作目录是安全的，它会通过检查来确保不会将已更改的文件弄丢**。而 reset --hard 则会不做检查就全面地替换所有东西。

2、其次是如何更新 HEAD。 

​	**reset 会移动 HEAD 分支的指向【commit 提交】，而 checkout 只会移动 HEAD 自身来指向另一个分支。**

​	例如，假设我们有 master 和 develop 分支，它们分别指向不同的提交；我们现在在 develop 上。 如果我们运行 git reset master，那么 develop 自身现在会和 master 指向同一个提交。而如果我们运行 gitcheckout master 的话，develop 不会移动，HEAD 自身会移动。 现在HEAD 将会指向 master。所以，虽然在这两种情况下我们都移动 HEAD 使其指向了提交 A，但做法_是非常不同的。 reset 会移动 HEAD 分支的指向，而 checkout 则移动 HEAD 自身。

![](git-media/git checkout 删除提交.png)

###### 带路径

- **git checkout commithash <file>** 

运行 checkout 的另一种方式就是指定一个文件路径，这会像 reset 一样不会移动 HEAD。 它就像是 git reset --hard [branch] file。 这样对工作目录并不安全，它也不会移动 HEAD **将会跳过第 1 步 更新暂存区 和 工作目录**

- **git checkout -- <file>**

区别：**相比于** **git reset – hard commitHash** **跟文件名的形式第一 第二步都没做**。

## Git 恢复

当在使用 Git 工作出现意外丢失了一次提交时，可以通过以下方式来恢复：

>  场景：假设已经提交了 5 次，需要跳转到 `v3` 版本的提交。

原理：**`reset --hard` 重置到指定提交，后建立 `branch` 新分支来指向越过的分支，从而让其恢复工作**。

### 过程

1、`git log` 查看要跳转的提交：

```shell
$git log --oneline
1d80c97 (HEAD -> master) v5
646f08d v4
5ad5c4f v3
c23755e v2
ac163ce v1

$git reset --hard 5ad5c4f
```

> 硬重置到 `v3` 提交，提示 `HEAD is now at 5ad5c4f v3` 代表已经 HEAD 指向已经变更。
>
> 现在顶部的两个提交已经丢失了 - 没有分支指向这些提交。 你需要找出最后一次提交的 SHA-1 然后增加一个指向它的分支。

2、`git reflog` 查看要恢复的分支：

```shell
$git reflog

1d80c97 (HEAD -> master) HEAD@{0}: reset: moving to 1d80c97
5ad5c4f HEAD@{1}: reset: moving to 5ad5c4f9866a673305719c6c6a7c896688ba30d1
1d80c97 (HEAD -> master) HEAD@{2}: commit: v5
646f08d HEAD@{3}: commit: v4
5ad5c4f HEAD@{4}: commit (amend): v3
75f473e HEAD@{5}: commit: v2
c23755e HEAD@{6}: commit: v2
ac163ce HEAD@{7}: commit (initial): v1
```

> - **可以选择硬重置回去，也可以选择新建分支来指向顶部的两个提交**。
>
> 但是**硬重置还是在当前分支操作，所以推荐新建分支**。

### 方式

#### reset --hard 恢复

> 后悔药

```shell
git reset --hard 1d80c97  # 在当前分支重置回 v5 提交，但 v3 提交不保证。
```

#### branch [name] [hash] 新建分支恢复

> 版本穿梭（时光机）

```shell
git branch recover-branch 1d80c97 # 新建一个分支指向 v5 提交，让其恢复。
```

## 打 Tag

### 简述

Git 可以给历史中的某一个提交打上标签 `tag`，以示重要。人们一般用 `tag` 功能来标记发布节点（v1.0...）。

`tag`  与 分支很像，区别在于：

- **轻量标签 `tag` 是固定的，不能移动**
- **分支 是不固定的，可移动**

### 创建标签

Git 主要使用两种标签：**轻量标签、附注标签**。

#### 轻量标签

特点：轻量标签 `tag` 很像一个不会移动的分支，它只是一个特定提交的引用。

语法：

> **给最新的提交打 tag**：

```shell
$git tag [name]
```

> **给指定提交打 tag**：

```shell
$git tag [name] [commit hash]
```

#### 附注标签



### 查看标签

#### 所有标签

```shell
$git tag
```

#### 单个标签

```shell
$git tag -l [name]
```

#### 标签具体信息

```shell
$git show [tagName]
```

> ommit ac163cefc4e7f0268069784ee99fb861b2be7ddf (tag: v1.1)
> Author: huangkaijun <1046129660@qq.com>
> Date:   Wed Dec 29 16:34:47 2021 +0800
>
>     v1
>
> diff --git a/init b/init
> new file mode 100644
> index 0000000..626799f
> --- /dev/null
> +++ b/init
> @@ -0,0 +1 @@
> +v1

> `show` 命令除了能查看 `tag` 具体信息之外，还可以查看 `tree`、`commit`、`blob` 对象。

### 切换标签

```shell
$git checkout [tagName]
```

注：虽然说这会使你的仓库处于“分离 头指针（detacthed HEAD）”状态。在“分离头指针”状态下，如果你做了某些更改然后提交它们，标签不会发生变化，但你的新提交将不属于任何 分支，并且将无法访问，除非访问确切的提交哈希。因此，如果你需要进行更改——比如说你正在修复旧版本的错 误——这通常需要创建一个新分支。

### 删除标签

```shell
$git tag -d [tagName]
```

### 远程标签



## 团队协作

### .gitignore 文件

文档官网：**https://github.com/github/gitignore**

#### 简介

​	一般我们总会有些文件**无需纳入 Git 的管理**，也不希望它们总出现在未跟踪文件列表。可以创建一个 `.gitignore` 的文件，**列出要忽略的文件模式**。

> 简单来说，就是 **push 的时候可以忽略某些文件**。

​	注：它是一个文本文件。

#### 格式规范

可以使用标准的 glob 模式匹配

* **`*` ：代表匹配任意个字符：**

- **`？`：代表匹配任意一个字符**

- **`**`： 代表匹配多级目录**
- **\# 注释**

匹配模式前跟反斜杠（/） 这个斜杠代表项目根目录

匹配模式最后跟反斜杠（/）说明要忽略的是目录。

要忽略指定模式以外的文件或目录，可以在模式前加上惊叹号（!）取反。

#### 示例

```sh
# 此为注释 – 将被 Git 忽略

# 忽略所有 .a 结尾的文件
*.a

# lib.a 除外
!lib.a

# 仅仅忽略项目根目录下的 TODO 文件，不包括 subdir/TODO
/TODO

# 忽略 build/ 目录下的所有文件
build/

# 会忽略 doc/notes.txt 但不包括 doc/server/arch.txt
doc/*.txt

# 忽略 doc/ 目录下所有扩展名为 txt 的文件
doc/**/*.txt
```

### 远程仓库

​	远程仓库【Remote Directory】是指**托管在因特网或其他网络中的你的项目的版本库**。你可以有好几个远程仓库，通常有些仓库对你只读，有些则可以读写。 **与他人协作涉及管理远程仓库以及根据需要推送或拉取数据**。 管理远程仓库包括了解如何添加远程仓库、移除无效的远程仓库、管理不同的远程分支并定义它们是否被跟踪等等。

> 相当于是把本地 Git 仓库放在了网上平台托管。

### GitHub

​	GitHub 是最大的 Git 版本库托管商，是成千上万的开发者和项目能够合作进行的中心。大部分 Git 版本库都托管在 GitHub，很多开源项目使用 GitHub 实现 Git 托管、问题追踪、代码审查以及其它事情。

> GitHub 是国外平台，Gitee 是国内平台。

​	GitHub 网址：https://github.com/ 

### 基本流程

​	一个项目在 GitHub 平台上托管，就必须有对应的管理体系，根据职责不同，对应的 Git 可操作权限也不同，而 GitHub 也为该体系提供了一套基本的团队协作流程。根据职责主要分为 `项目负责人`、`团队开发人员` 及其他成员。

![](git-media/三大分区的转换关系.png)

#### 项目负责人

##### 1、 GitHub 上创建远程仓库

> 不初始化 `README.md` 文件，直接为空仓库。
>
> > GitHub 上的项目可通过HTTP或 SSH 访 问，格式是 ：
> >
> > - HTTP ： https://github.com/<user>/<project_name> 
> > - SSH ： git@github.com:<user>/<project_name> 
> >
> > Git 可以通过以上两种 URL 进行抓取和推送，但是用户的访问权限又因连接时使用的证书不同而异。
>
> 注：
>
> > 通常对于公开项目可以优先分享基于 HTTP 的 URL，因为用户克隆项目不需要有一个 GitHub 帐号。 如果你分享 SSH URL，用户必须有一个帐号并且上传 SSH 密钥才能访问你的项目。 HTTP URL 与你贴到浏览器里查看项目用的地址是一样的。

##### 2、创建本地库，并搭建项目的基本框架

```shell
$git init
```

> 现在的概念是远程搭建一个空仓库，本地搭建一个基本库，再将本地库 push 到远程库上实现联动。

##### 3、配置本地项目级别的用户信息

```shell
$git config user.name="hkj"
$git config user.email="1046@qq.com"
```

注意：**配置用户信息一定要在项目 commit 提交之前，否则引用的便是更改之前的全局配置**。

##### 4、添加远程仓库并配置别名

远程仓库主涉及到 `remote`、`push`、`pull` 、`fetch`等常用指令。

```shell
$git remote add <shortName> <git url>

# git remote add origin https://gitee.com/hkjGitee/test_remote.git
```

作用：**根据 `git`  地址添加远程仓库到本地，同时设置一个别名。【若是 `clone` 则默认的远程仓库别名为 `origin`】。**

可以通过 `git remote -v` 查看当前 `git`  地址的别名：

```shell
origin    https://gitee.com/hkjGitee/test_remote.git (fetch) # 拉取的远程仓库别名 -- git 地址
origin    https://gitee.com/hkjGitee/test_remote.git (push) # 推送的远程仓库别名 -- git 地址
```

> 

##### 5、推送本地仓库到远程仓库

```shell
$git push [remote-name] [branch-name]

#git push test master
```

> 将本地指定的分支推送到远程仓库中。

###### Windows 凭据

​	在你的计算机**首次建立一个 GitHub 或 Gitee 的远程仓库，并打算由本地仓库 push 到远程仓库时**，GitHub / Gitee 平台为了安全保证，会首先在你的计算机中存入一个 Windows 凭据，该凭据的作用主要是**用于验证你是否在 GitHub / Gitee 平台上有相关的账户**，验证用户名密码通过之后，就可以让你将代码推送到它们的平台上进行托管，否则不可 push。

![](git-media/Windows 凭据管理器.png)

###### 远程跟踪分支

​	在 Git 本地仓库 push 到远程仓库实现同步之后，会根据本地仓库的分支附带生成远程跟踪分支。

​	远程跟踪分支对应本地工作的分支【默认 `origin/master` 分支】，意义就在于**远程分支与本地分支保持同步工作**，而若本地新建了一个 branch 分支，且 push 到 `origin`  远程仓库之后，也会相应的创建 `origin/develop` 远程跟踪分支。

![](git-media/Git 远程跟踪分支.png)

> 若是使用 `checkout`  命令切换到远程跟踪分支，则会出现 `HEAD 分离头指针` 的情况，这是因为 `checkout`  指令只移动 HEAD 指向到 `origin/master` ，而分支的指向还是在 `develop`  上，导致了 **HEAD 与 分支指向不同步**。
>
> 如图：
>
> ![](git-media/Git 分离头指针.png)
>
> 解决的办法是：**在当前提交上重新创建一个分支，让 HEAD 指向 新分支，新分支指向 commit ，完成统一**。
>
> ![](git-media/Git 分离头指针--解决办法.png)

##### 6、邀请成员加入团队，开始协同开发

> 在没有加入某个团队之前，你是没有任何权限的。



#### 开发人员

##### 1、克隆远程仓库到本地

```shell
$git clone [git 地址]
```

注：**默认克隆时为远程仓库起的别名为 origin**

在一开始 `clone` 远程仓库下来之后，在本地 `master` 分支没有做任何提交之前，是无法查看到任何信息的：

![](git-media/Git clone 未提交状态.png)

当你发生过一次提交之后，`clone` 会自动创建对应的远程跟踪分支并做一个 HEAD 变更的工作，被 `git reflog`  记录下来：

![](git-media/git clone 远程跟踪分支.png)

​	远程仓库名字 `origin` 与分支名字 `master` 一样，在 Git 中并没有任何特别的含义一样。 同时 `master` 是当你运行 `git init` 时默认的起始分支名字，原因仅仅是它的广泛使用，`origin` 是当你运行 `git clone` 时默认的远程仓库名字。 

##### 2、推送提交到远程仓库

```shell
$git push [remote-name] [branch-name]
```

> 注：只有当你有所克隆服务器的写入权限，并且之前没有人推送过时，这条命令才能生效。 当你和其他人在同一时间克隆，他们先推送到上游然后你再推送到上游，你的推送就会毫无疑问地被拒绝。 你**必须先将他们的工作拉取下来并将其合并进你的工作后才能推送**。==【**若有多人协同开发同一分支，则先 pull 自动合并后，再 push**】==

##### 3、项目负责人更新成员提交的内容

```shell
$git fetch [remote-name]
```

> 这个命令会访问远程仓库，从中拉取所有你还没有的数据。执行完成后，你将会拥有那个远程仓库中所有分支的引用，可以随时合并或查看。必须注意 `git fetch` 命令会将数据拉取到你的本地仓库，它并不会自动合并或修改你当前的工作，需要你手动合并到你的工作中。

### 远程跟踪分支

#### 概述

​	根据仓库的环境不同，对应的仓库分支也不同，本地仓库有**本地分支**，远程仓库则有**远程分支**。

​	而**为了实现本地仓库与远程仓库联动同步的效果，就需要==远程跟踪分支==来作为==媒介==起到一个==桥梁==的作用，将本地分支与远程分支的状态同步一致**。**远程跟踪分支相当于是远程分支在本地分支上的映射体现。**

​	**跟踪分支是一种和某个远程分支有直接联系的不可移动的本地分支**。当你做出任何网络通信操作时，它们会自动移动。

​	它们以 **`(remote)/(branch)`**  的形式命名。例如：`origin/master`。

![](git-media/git clone 远程跟踪分支.png)

#### 工作流程

##### 简述

​	在 `clone` 克隆远程仓库时，**Git 通常会自动创建一个名为 `master` 的本地分支来跟踪 `origin/master` 远程分支**。这正是 `git push` 和 `git pull` 一开始就能正常工作的原因。

> 此时，`origin/master` 跟踪分支会与 `master` 本地分支同时存在并相互关联。

> ​	假设你有一个 Git 地址 [https://gitee.com/hkjGitee/test_remote.git] 。若执行 `git clone`，**`clone` 命令会自动将该远程仓库命名为 `origin` ，拉取它的所有数据，创建一个指向它的 `master` 远程分支的指针，并且在本地将其命名为 `origin/master`**。Git 也会给你一个与 `origin/master` 远程分支同步的 `master` 本地分支，这样你就能在此基础上工作。

![](git-media/GIt  远程跟踪分支.png)

`Local branch` 是你工作的基础，当你在本地 `master` 分支做出一些修改工作时，它会继续向前行进，但是在此期间若你不与远程仓库通信，那么 `origin/master` 还是会在原来的位置上：

> 且如果有其他开发人员也从这条线开始 commit，那么你们的提交历史记录则会是不同的节点。

![](git-media/Git origin-master 远程分支.png)

##### fetch 抓取更新

​	当多人协同开发同一个远程分支时，**一旦远程主机的版本库有了更新**（Git术语叫做[commit](https://so.csdn.net/so/search?q=commit)），需要将这些更新取回本地，这时就要用到 `git fetch` 命令。

​	`git fetch` 命令**会首先查找对应的 Git 服务器【origin】，从远程仓库中抓取本地没有的数据，并且更新本地数据库，移动对应的远程跟踪分支（origin/master）指向新的、更新后的位置**。 

```shell
git fetch origin
```

##### merge 合并

​	最后，需要进行一次合并操作，因为 **`fetch` 仅仅只是抓取数据的操作，要完成真正意义上的同步，需要再借助 `merge`  命令来实现 远程跟踪分支与 本地分支 状态完全一致**。

```shell
git merge origin/master
```

​	总结：==**多人协同开发时，使用 `fetch`  抓取更新代码到远程跟踪分支，再通过 `merge`  合并到本地分支中**==。

##### pull 简写

​	前面的一系列流程，其实都可以通过 `git pull`  指令来一步完成，==**pull = fetch  + merge**== 的简写。`pull`  指令会自动抓取远程分支的数据并合并到本地分支中。

```shell
git pull
```

#### 远程/本地分支绑定

​	前面说到，当 `clone` 一个 Git 远程仓库后，会自动创建一个 `origin/master`  远程跟踪分支，它是自动与 `master ` 本地分支绑定在一起的，所以我们才能一开始就顺利的直接将修改的代码 push 上去。

注：

- **如果是自己创建的分支，在 push 的时候会自动生成对应的远程跟踪分支**
- **如果是别人的分支，则需要第一次 `fetch` 才能拿到对应的远程跟踪分支**

>  **`clone` 会完全拿到远程仓库的所有远程跟踪分支**。

##### checkout 新建本地跟踪远程分支

当然你也可以**在新建本地分支时，指定想要跟踪的远程分支**，通过如下指令：

```javascript
git checkout -b [branch] [remotename]/[branch]

//or

git checkout --track [远程分支]
```

> 此操作还有一个作用：当你尝试切换不存在的本地分支 `a`，恰好有一个名字与之匹配的远程分支 `b`，那么 `checkout` 就会帮你自动创建一个跟踪分支。

###### 别名

如果想要**将本地分支与远程分支设置为不同的名字**，你可以增加一个不同名字的本地分支：

```shell
git checkout -b develop origin/serverfix

#Branch sf set up to track remote branch serverfix from origin.
#Switched to a new branch 'develop'
```

> 现在，本地分支 `develop` 会自动从 `origin/serverfix` 拉取。

##### branch 已有本地更改跟踪分支

​	在实际工作中，常常会出现多个人对同一个远程仓库进行工作，假设 A 开发人员新建并 `push` 了一个远程分支 `origin/a`，那么其他人在 `push` 之前必须先 `pull`  更新同步一下远程仓库在本地没有的数据。同时在本地就会出现没有的远程分支 `a`，那么其他开发人员则需要建立对应的本地分支 `a` 来同步远程分支 `origin/a`，这种操作可通过 `branch` 命令来实现。

> **本地的分支（master 除外）是不会自动与远程分支进行绑定同步的，需要 `-u` 手动跟踪**

作用：**设置已有的本地分支跟踪一个刚刚拉取下来的远程分支，或者修改一个正在跟踪的远程跟踪分支**。

```shell
git branch --set-upstream-to=origin/serverfix

# 简写

git branch -u origin/serverfix 
```

注：**如果本地分支与远程分支不对应绑定，是无法 `push` 的，因为本地分支不知道要提交到哪里去**。

如图：

![](git-media/git branch --set-upstream.png)

###### upstream is gone 问题

当出现如下问题时：

```shell
git status
>Your branch is based on 'origin/home_branch', but the upstream is gone.
```

> 说明：基于远程分支 `origin/home_branch` 已经不见了，失去了关联依然还是可以提交和更新的，但是在效率上会差很多。这种情况一般是由于远程分支被删除了导致的。

解决方法：

1、**通过 `--set-upstream-to` 让本地分支与远程分支重新建立关联**。

```shell
git branch --set-upstream-to=origin/home_branch
```

2、**通过 `git push -u` 在提交时指定远程分支**

```shell
git push -u origin home_branch
```

区别：

​	`push -u` 和 `--set-upstream-to` 两者都可以达到**本地分支关联远程分支**的目的，但是前者更通用。

​	原因：

​	若我们在 `push` 时并没有对应的远程分支

- 那么 `--set-upstream-to` 就不可行，因为它是**基于已有远程分支基础上进行更改跟踪分支的指向**
- 而 `push -u` 则是**在 `push` 的同时若远程分支不存在，则会被新建**

#### 查看设置的所有跟踪分支

```shell
git branch -vv

# iss53 7e424c3 [origin/iss53: ahead 2] forgot the brackets
#  master 1ae2a45 [origin/master] deploying index fix
# * serverfix f8674d9 [teamone/server-fix-good: ahead 3, behind 1] 
# this should do it
#  testing 5ea463a trying something new
```

> - iss53 分支正在跟踪 origin/iss53 并且 “ahead” 是 2，意味着本地有两个提交还没有推送到服务器上
> - master 分支正在跟踪 origin/master 分支并且是最新的
> - serverfix 分支正在跟踪 teamone 服务器上的 server-fix-good 分支并且领先 3 落后 1，意味着服务器上有一次提交还没有合并入同时本地有三次提交还没有推送
> - testing 分支并没有跟踪任何远程分支

##### 先抓取再查看

注意：`branch -vv` 只会抓取最后一次 `fetch` 的数据，即本地缓存的服务器数据，若想要统计最新的领先和落后数字，需要在 `branch -vv` 命令之前 `fetch` 远程仓库所有最新的数据。

```shell
$ git fetch --all
$ git branch –vv
```

#### 删除远程分支

1、删除远程分支

```shell
git push [remote-name] --delete [branch-name]
```

注：在删除远程分支时，一定要保证有对应的跟踪分支存在。

> remote: Powered by GITEE.COM [GNK-6.2]
> To https://gitee.com/hkjGitee/test_remote.git
>
>  - [deleted]         develop

2、列出仍在远程跟踪但是远程已被删除的无用分支

```shell
git remote prune origin --dry-run
```

3、清除上面命令列出来的远程跟踪

```shell
git remote prune [branch-n ame]
```



### 冲突解决

#### 冲突

​	当涉及到多人协同开发时，经常会出现同一分支合并时产生冲突的问题，此时就需要我们来解决冲突。

​	一般情况下，多人开发同一分支时出现冲突的情况都会是，开发人员 A 与 开发人员 B 在同一分支，同一文件都都编写了对应的内容，A或B 在 `push` 的时候无法与远程分支中的内容进行同步，此时就会产生冲突。

- **多人同时修改并 `push` 同一分支中同一位置的代码而导致冲突**。

假设当 A 修改并 `push` 了某个文件，B 也准备这么做时，会报出如下错误：

![](git-media/git push 冲突-1.png)

> 表示我们需要先 `pull`  拉取最新分支数据下来。

当 `pull`  之后，Git 首先发现当前工作区的 `a.txt` 与远程分支的 `a.txt` 同一位置的代码有冲突，于是需要我们手动解决冲突位置：

> ![](git-media/git push 冲突-3.png)
>
> 择优处理：
>
> ![](git-media/git push 冲突-4.png)
>
> > HEAD：本地分支的代码，94f1：远程分支的代码
> >
> > 解决冲突之后，直接 `add ` -> `commit` -> `push` 正常提交流程即可。
> >
> > ![](git-media/git push 冲突-5.png)

#### 覆盖

​	当我们 `clone` 了一个远程仓库，且工作期间有人 `push` 了新分支的数据，那么我们必须在 `push` 之前先 `pull`  拉取一下；此时，若我们要 `push` 的代码与远程分支上的已有代码产生冲突时，可能会导致 `pull`  中 `merge` 合并失败，并产生覆盖问题；那么我们必须先解决冲突，之后才能 `push`。

- **单人 `push` 远程分支的已有代码而导致冲突，可能产生覆盖现象**。

当 `pull`  之后，Git 首先发现当前工作区的 `a.txt` 与远程分支的 `a.txt` 同一位置的代码有冲突，于是便报出合并失败，可能会覆盖的问题：

![](git-media/git push 覆盖冲突-1.png)

> 解决方法：**先将本地修改未 push 的代码执行 `add commit push` 一系列流程之后，再进行 pull 操作**。
>
> 此时，`pull`  下来的代码与本地仓库的代码具有冲突问题：
>
> ![](git-media/git push 覆盖冲突-2.png)
>
> 需要手动择优处理，与上述问题的解决方案是一样的。
>
> ![](git-media/git push 覆盖冲突-3.png)
>
> 最后，再执行一次 `add commit push` 操作，完成！



### 常用命令

#### clone 命令

`clone` 命令的作用是 克隆复制 某一个 Git 地址（ssh://, http(s)://, git://）上的远程仓库到本地。

##### -b 克隆分支

```shell
git clone -b [branch-name] [git 地址]
```

作用：**克隆 git 远程仓库上的指定分支**。

##### -o 配别名

```shell
git clone -o [newName] [git 地址]
```

作用：**克隆 git 远程仓库的同时为其配置别名【默认 `origin`】**。



#### remote 命令

##### add 添加远程仓库

```shell
git remote add <别名> <git 地址>
```

作用：**向本地添加一个 git 地址的远程仓库**。

注意：若一个本地仓库 `add` 两个相同 git 地址的远程仓库，假设设定了不同别名： `origin \ test`，一个 `develop` 指向 `test` 远程仓库，一个 `master` 指向 `origin` 远程仓库，对于这两个不同名但相同 git 地址的远程分支来说。在 `add commit push` 等一系列操作上，`develop` 与 `master` 是不冲突的两个操作对象，但是最终 push 之后的却是同一个远程仓库，其中存储的内容也会被另一个本地分支的 `push`  提交所覆盖，另外其他分支 `pull` 的也是被覆盖的内容。

![](git-media/git remote add 情况.png)

##### -v 显示别名

```shell
git remote -v

#origin  https://gitee.com/hkjGitee/test_remote.git (fetch)
#origin  https://gitee.com/hkjGitee/test_remote.git (push)
```

作用：**显示远程仓库使用到 Git 别名及对应的 URL 地址**。

##### show 查看信息

```shell
git remote show [remote-name]
```

作用：**查看 `[remote-name]` 远程仓库的更多信息**。

> * remote origin
>   Fetch URL: https://gitee.com/hkjGitee/test_remote.git
>   Push  URL: https://gitee.com/hkjGitee/test_remote.git
>   HEAD branch: master
>   Remote branch:
>     master tracked
>   Local branch configured for 'git pull':
>     master merges with remote master
>   Local ref configured for 'git push':
>     master pushes to master (up to date)

##### rename 更名

```shell
git remote rename [old-name] [new-name]
```

作用：**重命名某个远程仓库**。

##### rm 删除

```shell
git remote rm [remote-name]
```

作用：**移除某个 `remote-name` 远程仓库**。

##### set-url 设置本地仓库

```shell
git remote set-url [name] [xxx.git]
```

作用：用于重置某个本地库要 `push` 的远程仓库，常用于仓库移植。后续跟 **`git push -f/--force xxx ` 强制提交**。

#### fetch 命令

作用：**拉取指定远程仓库最新的数据到本地中，等待下一步合并**。

```shell
git fetch [remote-name]
```

> 默认不加【remote-name】，则以 `origin` 为准进行拉取。

​	注意：当抓取到新的远程跟踪分支时，本地不会自动生成一份可编辑的副本（拷贝）。 换句话说，这种情况下，不会有一个新的 **serverfix** 分支，只有一个不可以修改的 **origin/serverfix** 指针

##### --all 拉取所有

```shell
git fetch --all
```

作用：**拉取所有远程仓库的最新数据**。



#### pull 命令

作用：拉取远程上有，本地没有的数据到本地中，并直接 `merge` 合并。**等价于 `fetch + merge` 两个命令的合集**。



#### push命令

##### 基本用法

```shell
git push
```

作用：**向默认远程仓库（origin）推送数据**。

> 等同于 **`git push origin [branch]`**

##### 指定远程仓库

```shell
git push [remote-name] [branch-name]

#git push origin master
```

作用：**推送数据到目标远程仓库的指定分支上**。

###### 详解

​	`git push` 其实是 Git 的简化写法；

​	真实写法应该是 **`git push origin master:master`**，Git 会自动将分支名称 `master` 展开为 **`refs/heads/master:refs/heads/master`**。表示：**推送本地的 master 分支，将其作为远程仓库的 master 分支**。

```shell
git push origin master ==> git push origin master:master
```

当然你也可以这样：

```shell
git push origin master:devMaster
```

表示：**将本地的 master 分支推送到远程仓库的 devMaster 分支上**。

###### HEAD 写法

```shell
git push origin master:devMaster
```

> 这里的 **`master` 其实可以用 HEAD 作为代替，表示推送当前引用的分支**。

```shell
git push origin HEAD:devMaster
```

###### 问题案例

**当存在多个 `remote` 在本地分支上时，在 `push` 提交的时候需要指明提交的目标远程仓库及对应的分支**，若直接 `push` 不指定目标仓库及分支，则会出现混乱的问题：

![](git-media/git push remote HEADbranch.png)

> 这里的 HEAD 就是 develop ，避免 HEAD 头指针与分支指针分离，可从 `reflog` 中查看。

由此可知：**Git 所有的操作，不论是HEAD、分支【本地、远程】、标签、commit 提交，其实都是单独的个体对象，它们之间产生的关联都是可以随时任意改变的，只要符合 Git 系统的规定，随便玩**。

##### -u 提交指定远程分支

```shell
git push -u [remote-name] [branch-name]
```

作用：**当新建了本地分支准备 `push` 时，通过 `-u`  参数来指定要关联未创建的远程分支，并创建对应的跟踪分支来顺利推送数据**。

- 与 `branch --set-upstream-to` 不同的是，前者需要已有远程分支，`push -u` 则会自己创建。

##### --set-upstream 指定远程分支

​	场景：`git` 提交推送到远程出现 报错 **The current branch xxx/xxxx has no upstream branch.**【没有上游分支】

​	原因：没有和远方的仓库关联 （找不到家）推送不上去。

​	解决办法：通过 `git push -u` 或 `git push --set-upstream [remote] [branch]`  来解决。

> 名词解释：**upstream => 上游**

```shell
git push --set-upstream <remote> <branch>

git push -u <remote> <branch>
```

> 常见于：
>
> ​	当 `remote add` 了若干个远程仓库而导致本地仓库的上游分支不知道是哪个远程分支时，就会导致 `push` 的时候不明确目标分支，而产生 `The current branch master has no upstream branch.`  问题【当前分支没有上游分支】，这种情况，需要我们在 `push` 的时候明确提交的目标分支。 
>
> 这种情况，是**因为本地分支提交时没有目标分支而导致无法自动创建跟踪分支进行同步绑定的问题**。

##### --delete 删除远程分支

```shell
git push [remote-name] --delete [branch-name]
```

作用：**删除目标远程仓库的指定远程分支**，下一步需要删除本地跟踪分支。



### Pull Request

​	如果你想要参与某个项目，但是并没有推送权限，这时可以对这个项目进行“派生”（Fork）。 派生的意思是指，GitHub 将在你的空间中创建一个完全属于你的项目副本，且你对其具有推送权限。通过这种方式，项目的管理者不再需要忙着把用户添加到贡献者列表并给予他们推送限。 人们可以派生这个项目，将修改推送到派生出的项目副本中，并通过创建合并请求（Pull Request）来让他们的改动进入源版本库。

#### 基本流程

1. 从 master 分支中创建一个新分支 （自己 fork 的项目）

2. 提交一些修改来改进项目 （自己 fork 的项目）

3. 将这个分支推送到 GitHub 上 （自己 fork 的项目）

4. 创建一个合并请求

5. 讨论，根据实际情况继续修改

6. 项目的拥有者合并或关闭你的合并请求

#### SSH 方式

- **ssh-keygen –t rsa –C** 你的邮箱：生成公私钥
- **.ssh** 文件位置：`C:\Users\Administrator\.ssh`
- **ssh -T** git@github.com ：测试公私钥是否已经配对

#### 注意点

每次在发起新的 Pull Request 时 要去拉取最新的源仓库的代码，而不是自己 fork 的那个仓库。

- **git remote add <shortname 源仓库> <url 源仓库>**

- **git fetch 远程仓库名字**

- **git merge 对应的远程跟踪分支**

## 查看

### 查看版本

```shell
$git --version

#git version 2.32.0.windows.2
```

### 查看记录

#### git log

```shell
$git log
```

作用：该命令可以查看 Git 项目中所有**提交记录**，包含 commit 提交对象的 `hash` 值、作者、时间、注释信息等。

> commit dca2ba83991210551a75cc58c8587405ff1702c3
> Author: huang <1046129660@qq.com>
> Date:   Thu Nov 25 10:55:00 2021 +0800
>
>     dw
>
> commit 6591a864d2dd3365486bab5ebedc443bf03a5008 # 提交对象
> Author: huang <1046129660@qq.com> # 作者
> Date:   Thu Nov 25 10:31:58 2021 +0800 # 时间
>
>
>     adw	# 注释信息

##### -[n] 指定条数

```shell
$git log -[n]
```

作用：显示 `n`  条历史提交记录。

##### -g 标准格式

```shell
$git log -g
```

作用：以标准格式回显历史提交记录【包含 `reflog`，被废弃的 `commit` 提交记录】。

##### --stat 更新状态回显

```shell
$git log 3 --stat
```

作用：**显示最后 3 条包含有更新状态的提交记录**。

![](git-media/git log --stat.png)

##### 一行显示

```shell
$git log --pretty=oneline

13f3587365844abfa7ec8599020cf3532dd9f9e5 (HEAD -> master) deleted README.md
dca2ba83991210551a75cc58c8587405ff1702c3 dw
6591a864d2dd3365486bab5ebedc443bf03a5008 adw
764c56f52bb309aa0cc5bb8c7a70dadeb45e3094 dwdjiwjdoiwj :
```

作用：将所有的提交信息以一行的形式输出。

##### --oneline 简写

> 也可以以更简写的形式输出：

```shell
$git log --oneline

13f3587 (HEAD -> master) deleted README.md
dca2ba8 dw
6591a86 adw
764c56f dwdjiwjdoiwj :
```

#### git reflog

```shell
git reflog
```

作用：查看当前分支**完整的所有操作记录**。

> **只要 HEAD 有变动，`reflog` 就会新增一条记录。**

![](git-media/git reflog.png)

### 显示 HEAD 信息

```shell
git show HEAD
```

### 版本冲突

当执行 `push` 命令，发现本地资源 与 主服务器上的资源的代码内容发生冲突时，可以通过 `mergetool` 冲突解决工具来实现版本冲突解决的问题。

```shell
$ git mergetool
```

注意：`mergetool` 命令会自动寻找本地已安装的可以解决版本冲突问题的软件工具。例如：SVN的 TortoiseSVN 。如果没有安装任何可以解决版本冲突的工具则无法启动。

同时，要想执行 `mergetool` 命令启动版本冲突工具，必须先 `pull` 先将主服务器上的资源更新下来【没有主服务器的资源则没有东西对比】，再执行 `mergetool` 命令启动版本冲突工具，相当于是拿主服务的资源与本地资源进行对比。

当冲突解决完毕之后，标记为已解决之后，再重新 `add` --> `commit` --> `push` 完成版本冲突问题。

流程如图：![](git-media/Git 服务流程.png)



