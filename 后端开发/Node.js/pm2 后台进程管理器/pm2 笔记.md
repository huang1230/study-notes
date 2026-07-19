### pm2

#### 介绍

pm2 是**一个带有负载均衡功能的 Node 应用的进程管理器**。

当你要把你的独立代码利用全部的服务器上的所有 CPU，并保证进程永远都或者，0 秒的重载，可以使用 pm2。

```shell
开发了一个nodeJs项目。因为nodeJs是单进程的，所以只能支持单核cpu。我如果想充分利用多核cpu，可以使用PM2这个模块吗？
> 对，就是起这个作用的。
```

> 它非常适合IaaS结构，但不要把它用于PaaS方案（随后将开发Paas的解决方案）.
>
> > **SaaS**、**PaaS** 和 **IaaS** 是云服务模式。
> >  SaaS 软件即服务，例如Google的 Gmail 邮箱服务.面向应用型用户.
> >  PaaS 平台即服务.例如Google的GAE,面向开发型用户
> >  IaaS  基础架构即服务,例如亚马逊的AWS，IaaS对于不知道新推出的应用程序/网站会有多成功的创业公司来说非常有用

简单来说，**pm2 是一个可以管理 Node Web 应用的一个工具，它可以同时管理多个由 Node.js 开发并运行的网站进程**。

> 通过 node 指令运行的 Web 网站，一旦 cmd 关闭，Web 服务也随之关闭，而 pm2 则不会，它会保证所开启的 node 服务一直运行，除非你通过 pm2 的指令来强制关闭。

特性：

- 内建负载均衡（使用Node cluster 集群模块）
- 后台运行
- 0秒停机重载，我理解大概意思是维护升级的时候不需要停机.
- 具有Ubuntu和CentOS 的启动脚本
- 停止不稳定的进程（避免无限循环）
- 控制台检测
- 提供 HTTP API
- 远程控制和实时的接口API ( Nodejs 模块,允许和PM2进程管理器交互 )

测试过Nodejs v0.11 v0.10 v0.8版本，兼容CoffeeScript,基于Linux 和MacOS.

#### 开始使用

全局安装：

```shell
npm install pm2 -g
```

#### cmd 指令

##### 启动 node 项目：

```shell
# 启动单个项目，并为其命名
> pm2 start <[/app.js]> --name <name>
```

> <name>：表示在 pm2 工具上运行的 Node 项目的别名，可当做索引用于关闭、重启等操作。

```shell
# 启动 n 个项目
> pm2 start <[/app.js]> -i 4
```

> 后台运行 pm2，启动 4 个 app.js

![](media\pm2 list.png)

> name : 自定义名称，id 项目进程索引。

##### 查看运行的项目列表：

```shell
> pm2 [list | ls]
```

##### 重启项目：

```shell
#重启单个项目
> pm2 restart <name | id>
```

```shell
#重启所有项目
> pm2 restart all
```

##### 停止项目：

```shell
# 停止单个项目
> pm2 stop <name | id>
```

```shell
# 停止所有项目
> pm2 stop all
```

##### 删除项目：

```shell
# 删除单个项目
> pm2 delete <name | id>
```

```shell
# 删除所有项目
> pm2 delete all
```

##### 0秒停机重载进程 ：

> 用于 NETWORKED 进程

```shell
> pm2 reload all
```

##### 监视所有进程：

```shell
> pm2 monit 
```

##### 显示所有进程日志：

```shell
> pm2 logs
```

![](media\pmg2 monit.png)

示例：

> 以启动两个 node 服务为例：
>
> - 8081：node 静态服务器端口号
> - 8888：node API 接口服务器端口号

![](media/pm2--test.png)