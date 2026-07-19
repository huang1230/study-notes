# MongoDB

# 概念

​	MongoDB 为一种面向文档存储的数据库【文档型数据库】，文档中包含的是Bson【Beta son >  Json 的二进制化】 数据。

​	MongoDB 文档数据库内部执行引擎是由JavaScript 解释器编写的，它内部通过JavaScript 将文档存储成Bson 结构，在查询数据时，将其转换为JS对象，并可以通过JS 语法来操作。说白了，MongoDB 存储JSON数据，而JSON数据又是JavaScript的技术，所以，在MongoDB 存储数据，取出数据，转换数据的这一整个过程的编程语言都是通过 JavaScript 来实现的。

## 历史

- 2007年10月，MongoDB由10gen团队所发展。2009年2月首度推出。
- 2012年05月23日，MongoDB2.1 开发分支发布了! 该版本采用全新架构，包含诸多增强。
- 2012年06月06日，MongoDB 2.0.6 发布，分布式文档数据库。
- 2013年04月23日，MongoDB 2.4.3 发布，此版本包括了一些性能优化，功能增强以及bug修复。
- 2013年08月20日，MongoDB 2.4.6 发布。
- 2013年11月01日，MongoDB 2.4.8 发布。
- ……

## 下载、安装

MongoDB 官网：[https://www.mongodb.com](https://www.mongodb.com/)

MongoDB 64位资源下载地址：[http://dl.mongodb.org/dl/win32/x86_64  ](http://dl.mongodb.org/dl/win32/x86_64)【MongoDB已不再支持 32位】

进入此官网后 > Try Free 试用 > 进入下载页面 >  Server 【服务】> 选择对应的系统版本、点击下载、之后等待。

安装界面：

- 点击 `next` 后：
  -  选项一 `Complete`： 默认安装，会以默认目录安装 【C:/ 盘】
  -  选项二 `Custom`：自定义安装，可配置安装目录，和其他选项
- 最后一直点 `next` ，直到安装完成 ，点击`finish`。

安装完之后，需要进行 `Path` 环境变量配置：

- 找到 MongoDB 的安装目录 中的`\bin` 目录，将目录路径复制下来。
- 打开我的电脑 > 属性 > 高级系统设置 > 环境变量 > 系统变量 > Path 选项。
- 将 `\bin` 复制到 环境变量 `Path` 选项中添加即可。

最后确认是否安装成功：

- 查看版本号

```shell
$mongod --version
```

如果有版本号输出，则代表安装成功，反之安装失败。如图：

![](MongoDB-media/版本号输出.png)

### mongosh

`mongosh` 是MongoDB 最新推出的专门用于 MongoDB Shell 操作的 cli 脚手架工具，之后 MongoDB 自带的 Shell 将会被移除取代。

#### 下载、安装

https://www.mongodb.com/try/download/shell?jmp=docs

下载完成之后，直接一路 `next` 即可，安装完成之后：

- 在安装目录下双击 `mongosh.exe` 执行 shell 面板：
- 直接在 `cmd`  中输入 `mongosh` 进入Mongo Shell：

![](MongoDB-media/mongosh.png)



# 简介

MongoDB 是一个基于分布式文件存储的 数据库。底层由C++编写，引擎内部使用 JavaScript 实现。旨在为 Web应用体统可扩展的高性能数据存储解决方案。在高负载的情况下，添加更多的节点，可以保证服务器性能。

同时，MongoDB是一个介于关系型与非关系型数据库之间的产品，是非关系型数据库当中功能最丰富的，最像关系型数据库的。

所有的关系型数据库都是基于 **SQL性质** 的，但MongoDB 是非关系型数据库，也就是说，它是 **NoSQL 性质**的。

​	**SQL 与 NoSQL的区别就在于。数据库是否使用 `sql` 语言与语法性质来实现数据库的存储。**



## No SQL的概念

### 简史

​	NoSQL(NoSQL = Not Only SQL )，意即"不仅仅是SQL"。

​	NoSQL一词最早出现于1998年，是Carlo Strozzi开发的一个轻量、开源、不提供SQL功能的关系数据库。

​	在现代的计算系统上每天网络上都会产生庞大的数据量。这些数据有很大一部分是由关系数据库管理系统（RDBMS）来处理。 1970年 E.F.Codd's提出的关系模型的论文 "A relational model of data for large shared data banks"，这使得数据建模和应用程序编程更加简单。

​	通过应用实践证明，关系模型是非常适合于**客户服务器编程**，远远超出预期的利益，今天它是**结构化数据存储**在网络和商务应用的主导技术。

NoSQL 是一项全新的数据库革命性运动，早期就有人提出，发展至2009年趋势越发高涨。NoSQL的拥护者们提倡运用非关系型的数据存储，相对于铺天盖地的关系型数据库运用，这一概念无疑是一种全新的思维的注入。

发展：

- 2009年，Last.fm的Johan Oskarsson发起了一次关于分布式开源数据库的讨论，来自Rackspace的Eric Evans再次提出了NoSQL的概念，这时的NoSQL主要指非关系型、分布式、不提供ACID的数据库设计模式。

- 2009年在亚特兰大举行的"no:sql(east)"讨论会是一个里程碑，其口号是"select fun, profit from real_world where relational=false;"。因此，对NoSQL最普遍的解释是"非关联型的"，强调Key-Value Stores和文档数据库的优点，而不是单纯的反对RDBMS。

#### 概念

​	NoSQL 通常指的是非关系型的数据库。NoSQL 有时也称为 Not Only SQL【不是只有 SQL】的缩写，是对不同于传统的关系型数据库的数据库管理系统的统称。

​	NoSQL 用于超大规模的数据的存储【例如 HBase 用于分布式大数据的存储，以及谷歌或Facebook每天为他们的用户收集万亿比特的数据，都是使用的 NoSQL数据库】。这些类型的数据不需要固定的模式，无需多余操作就可以横向扩展【存储任意类型】。

> 为什么使用 NoSQL？
>
> ​	今天我们可以通过第三方平台（如：Google,Facebook等）可以很容易的访问和抓取数据。用户的个人信息，社交网络，地理位置，用户生成的数据和用户操作日志已经成倍的增加。我们如果要对这些用户数据进行挖掘，那SQL数据库已经不适合这些应用了, NoSQL 数据库的发展却能很好的处理这些大的数据。

##### NoSQL的优点/缺点

优点:

- \- 高可扩展性
- \- 分布式计算
- \- 低成本
- \- 架构的灵活性，半结构化数据
- \- 没有复杂的关系

缺点:

- \- 没有标准化
- \- 有限的查询功能（到目前为止）
- \- 最终一致是不直观的程序

##### NoSQL 数据库分类

| 类型          | 部分代表                                         | 特点                                                         |
| ------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| 列存储        | HbaseCassandraHypertable                         | 顾名思义，是按列存储数据的。最大的特点是方便存储结构化和半结构化数据，方便做数据压缩，对针对某一列或者某几列的查询有非常大的IO优势。 |
| 文档存储      | MongoDB，CouchDB                                 | 文档存储一般用类似json的格式存储，存储的内容是文档型的。这样也就有机会对某些字段建立索引，实现关系数据库的某些功能。 |
| key-value存储 | Tokyo Cabinet / TyrantBerkeley DBMemcacheDBRedis | 可以通过key快速查询到其value。一般来说，存储不管value的格式，照单全收。（Redis包含了其他功能） |
| 图存储        | Neo4JFlockDB                                     | 图形关系的最佳存储。使用传统关系数据库来解决的话。性能低下，而且设计使用不方便。 |
| 对象存储      | db4oVersant                                      | 通过类似面向对象语言的语法操作数据库，通过对象的方式存取数据。 |
| xml数据库     | Berkeley DB XMLBaseX                             | 高效的存储XML数据，并支持XML的内部查询语法，比如XQuery,Xpath。 |

基于 SQL 与 NoSQL 主要体现在 关系型数据库 与非关系型数据库之间。



#### 关系型数据库

关系型数据库【RDBMS】 最大的特点就在于：

​	数据的存储是基于**表结构**的，表内部记录数据存储的字段类型以及字段之间的关系。

​	关系型数据库基于表结构，按照事先设计好的表结构来规定存储的数据限制与关系，一旦数据表更改，所有存储在此表中的数据都会受到影响，比较不灵活，可以说关系型数据库是严格的。

​	通常一个业务对应一个表记录，且表与表之间也会有联系，通过**约束**。

​	表的约束能够对数据字段进行存储数据的限制以及数据字段之间的关系表示。约束 例如：

- 唯一约束：字段值唯一，不可重复
- 主外键约束：表与表之间联系的关键点，通过对多个表的字段定义主键与外键从而定义主从表关系。使得多个表之间都互相有联系。【数据存在联系】
- 默认值约束：在存储数据时，规定数据的默认值。
- 非空约束：规定字段值不可为空 null。

由此可以发现，关系型数据库中存储的数据都是互相联系，有关系表示的。

传统的关系型数据库主要有：Oracle 、SQL Server 、MySQL等，它们都是基于 `sql ` 语言来实现存储数据的代码，而这也是 有 SQL 的数据库

#### 非关系型数据库

非关系型数据库相较于关系型数据库非常的灵活。

大多数非关系型数据库都不需要设计表结构，是 `no sql`的。

此外，有的非关系型数据库是以 `key : value ` 键值对的形式来存储数据格式的。比如 MongoDB 。

MongoDB 不需要设计表结构，它的数据形式都是 Bson类型【 Json 的二进制】。也就是说，MongoDB 对于 JavaScript 的支持非常好，它内部数据的存储，API 调用都是以 JavaScript 形式来实现的。

同时，MongoDB 虽然是非关系型数据库，但是它却有着关系型数据库的很多特点：

- 数据库 --> 数据库  
- 数据表 -->  集合【数组】
- 表记录 --> 文档对象

​	MongoDB 中，也是需要建立一个单独的数据库来分类存储数据，而数据分类的原则是基于 集合【数组】的【关系型数据库是 表】，此外，关系型数据库以 表记录来存储数据，而 MongoDB 以文档模型对象来存储数据。

由于 MongoDB 不需要设计表结构，也就意味着存储的数据没有任何 **结构性与限制性** 一说，直接存储即可。

### 特性介绍

MongoDB 作为文档型数据库，属于非传统式数据库的一种，那么它与传统型数据库的相比如下：

不同处：

​	传统型数据库【例如MySQL】：结构化数据，为数据库定义好了表的结构之后，存储到表中每列的数据，必须是符合创建表时对每个列字段的约束【例如主键约束，非空约束等】才能插入数据，并且，表中定义了多少列，那么在插入数据的时候，个数，类型以及插入顺序都必须要与创建表时对字段的个数定义，每个字段的存储类型定义以及定义了多少个字段等约束相同，属于范式化结构【死板】。

​	MongoDB 文档型数据库：以JSON对象的形式表示一个数据，每个数据可视为一个文档，当创建表时不需要为其定义什么需求。由于对象都有自己特定的属性，每个对象都不同，这就代表着存储对象的数据库并不能对存储的对象数据的属性格式进行范式化约束，所以在MongoDB存储数据的时候，字段【对象的属性】可以随时增删，只要数据类型的JSON对象，其中的数据多少都不会对表造成什么影响，所以表下的每个文档都有自己独特的结构。由此，MongoDB属于非范式化结构【灵活】，并且比传统的**行/列模型**更具表现力和强大功能。

但是以上区别只针对于存储JSON对象的情况相比。

#### 举例

如果有个电影部分的需求，其中有电影，影评，影评的回复，回复的打分等结构，需要使用数据库存储与之对应的关系以及结构。

传统型数据库：建立电影表，影评表，影评的回复表，回复的打分表，另外，为此四张表建立相互关系，例如：影评表与电影表建立主从表关系，影评表与影评的回复表；影评的回复表与回复的打分表都建立主从表的关系等......这样下来，可能建立出来的关系链就比较麻烦，复杂，不好取出数据。

MongoDB 数据库：以JSON对象的格式表示这些数据的关系，建立电影对象，电影对象中添加影评属性，影评也作为一个对象，建立影评的回复属性，以此类推，最终表示的结果为：

```java
{
    video {
    	name:"飞驰人生"
            影评 :["电影风格不错，赞一个",{
                影评的回复:{['支持'，['好'],{
                    回复的打分:2分
                        ....
                } }
            }]
	}
}
```

以上结构为JSON结构，JSON结构是通过树状结构来进行扩展数据，比较的灵活。

### 存储原理

​	MongoDB 的数据存储并不是存储在磁盘中的，它在磁盘文件系统上包装了一个自己的存储结构，名为 GridFS 【Grid File System >  Grid 文件系统】，在这个文件系统中存储的是BSON数据【JSON的二进制化对象】，由于MongoDB 数据库的引擎是JavaScript 解释器，所以在此数据库当中BSON数据的增删改查都是通过JavaScript解释器来操作的，外部通过JavaScript将JSON数据存入MongoDB，MongoDB通过内置的JavaScript解释器将JSON数据转换为BSON数据存储在GridFS 当中，从MongoDB 内部取出数据，过程一样、由此可以得知，**其实Mongo DB数据库就是通过JavaScript操作BSON与JSON之间的数据转换以及存储流程。**

原理如图：

![](MongoDB-media\MongoDB 的简单原理.png)

#### 存储结构

MongoDB的存储结构基于 JSON 格式。

- 一个MongoDB 数据库中可以有多个子数据库。-
- 每个子数据库可以有多个集合数组【表】。
- 每个集合数组可以有多个文档对象数据。
- 集合数组存储的文档结构很灵活，没有任何限制。
- MongoDB 很灵活，不需要像 MySQL 一样先创建数据库、表、设计表结构
  - 在这里只需要，当你需要插入数据的时候，指定往哪个数据库的哪个集合插入即可【db.xxx.xxx()】
  - 一切都由MongoDB 来自动完成建库，建表的操作。

存储结构如下：

> 以某个网站的信息数据分类为例：
>
> - 以信息的关键性，用处等方面设定多个子数据库，专门存储某些特定的信息数据。
> - 子数据库下，根据某些信息特性的统一组成多个特定结构的集合数组，并专门存储相应结构的信息数据
> - 以 Map 集合结构存储的文档对象。都是一个个用户信息。

```json
//苏宁网站的 MongoDB数据库服务 
{
    // main 子数据库，专门存储关键信息数据
    "main":{
        //用户集合，存储用户信息
        “users” : [
            // 用户信息的组成：id 编号、姓名、年龄、性别、电话....
            {id: '001',name: '张三',age:19,sex:'男',phone:12341885789},
            {id: '002',name: '艾利',age:29,sex:'女',phone:12341885789},
            {id: '003',name: '张皓龙',age:13,sex:'男',phone:12341885789},
            {id: '004',name: '浩南',age:35,sex:'男',phone:12341885789}
            ...
        ],
        //产品集合，存储产品信息
        "products" : [
            //产品信息的组成： id编号 、产品名称、价格、存货数量...
            {id: '001' name :"IPhone X",prise: 8999,inventory: 1000...},
            {id: '002' name :"IPhone X Pro",prise: 10999,inventory: 1000...},
            {id: '003' name :"IPhone 5",prise: 3999,inventory: 1000...},
            {id: '004' name :"IPhone 6",prise: 5999,inventory: 1000...}
            ....
        ]
    }
}
```

从以上存储结构可以发现，一整个数据库其实就是一整个 JSON格式的统一规范【底层是Bson【JSON的二进制数据】】。

但是以 JSON格式存储数据有一些比较大的缺陷：

- 一条 JSON 数据不可过长，显然mongodb不擅长于处理单条信息很大的数据。

所以，MongoDB 常用于处理简单的，但不影响处理 千万级别数量的 JSON 数据条。

结构如图：

![](MongoDB-media/MongoDB架构图.png)

# 启动/关闭数据库服务

由于 MongoDB 4.0 版本之前，默认不会自动配置服务到 `services.msc` 系统服务组件中去，可供用户手动、自动、禁用等权限操作数据库服务。所以必须自己手动配置好数据库服务的启动配置【4.0版本之后 不用】。

启动/关闭 MongoDB 数据库服务有以下两种方式：

## 临时启动服务

​	通过使用 `mongod`  指令来开启 MongoDB 数据库服务。

```shell
C:\Users\Administrator>$ mongod
```

​	但是MongoDB **规定数据库存储的目录是 输入`mongodb`  指令所在的盘符下的 `/data/db` 目录下**。

​	也就是说，如果输入 `mongod` 指令的路径是在 C盘，则将  `c:/data/db` 目录作为 MongoDB的数据库存储目录，而如果没有 `/data/db` 目录，数据库服务会启动失败。所以在第一次执行` mongod` 命令开启数据库服务的时候，要自己手动在 `mongod` 所在盘符下新建一个 `/data/db` 目录。

如果想要修改 MongoDB 默认的数据库存储目录，可以输入以下指令：

```shell
$ mongod  --depath= 路径
```

不过这个指令只能**临时**修改 MongoDB 的数据库存储目录，一旦 `Ctrl+C` 退出控制台，关闭数据库服务，则下次开启还是需要重新输入此指令修改，否则还是使用默认的 `mongod` 指令所在盘符下的 `/data/db`  目录。

### 示例

C 盘符下没有 `/data/db` 目录，直接输入 `mongod` 指令。

启动失败：

![](MongoDB-media/%E5%90%AF%E5%8A%A8%E5%A4%B1%E8%B4%A5.png)

`mongod` 指令在 C盘符 目录下输入，所以在 C盘 新建一个 `/data/db` 目录之后，再重新输入 `mondod` 指令。

启动成功：

![](MongoDB-media/%E5%90%AF%E5%8A%A8%E6%88%90%E5%8A%9F.png)



## 配置 MongoDB 服务

在没有将 MongoDB 配置到 Windows 服务列表时，每次启动都必须 cd 到 `data\db` 盘再执行 `mongod` 启动 MongoDB 服务，且 cmd 窗口不可关闭，比较麻烦。

在 MongoDB@4.0开始，即可在 MongoDB 安装过程中将MongoDB 服务实例配置为 Windows 服务，若不小心在服务列表禁用/删除自动配置到 MongoDB 服务，则可以用以下步骤来重新配置。

> cmd 删除 MongoDB 服务：
>
> > **sc.exe delete MongoDB**

**管理员模式**打开命令行窗口

 创建目录。执行下面的语句来创建数据库和日志文件的目录：【以 MongoDB 安装在 D盘为例】

```shell
$ mkdir d:\data\db
$ mkdir d:\data\log
```

### 配置文件

#### mongod.cfg 文件

MongoDB 安装目录\bin\ 有一个配置文件 `mongod.cfg`。该配置文件用于配置 `mongod` 服务参数。

该文件必须设置`systemLog.path` 参数，包括一些附加的配置选项更好。

主要配置内容如下：

```shell
systemLog: # log 日志文件配置
    destination: file
    path: d:\data\log\mongod.log	//data\log 创建在 D 盘并设置 path参数
storage: # data 数据文件配置
    dbPath: d:\data\db	//data\db 创建在 D 盘并设置 path参数
```

#### 安装 MongoDB 服务

以管理员方式打开 dos，通过执行 `mongod.exe`，使用 `--install` 选项来安装服务，使用 `--config` 选项来指定之前创建的配置文件。

cd 到 `MongoDB 安装目录\bin` ，执行以下命令：

```shell
mongod.exe --logpath D:\MongoDB_data\Server\4.2\log\mongodb.log 
--logappend --dbpath D:\MongoDB_data\Server\4.2\data\db --directoryperdb --serviceName MongoDB --install

#若报错 100，则可以将 `--install` 改成 `--remove` 删除服务，再重新注册服务。
```

> 此处 MongoDB 在 C 盘，log、data 文件在 D 盘。
>
> > 100错误：**解决办法：**
> >
> > 1.先在 mongodb\data\db 找到你数据库文件夹中的这两个文件 mongod.lock 和 storage.bson
> > 2.删掉他们
> > 3.重启 

要使用备用 dbpath，可以在配置文件（例如：C:\mongodb\mongod.cfg）或命令行中通过 --dbpath 选项指定。

如果需要，可以安装多个 mongod.exe 或 mongos.exe 的 MongoDB 实例服务。只需要通过使用 `--serviceName` 和

` --serviceDisplayName` 指定不同的实例名。只有当存在足够的系统资源和系统的设计需要这么做。

即可将MongoDB 实例服务加载到 Windows Services 中，以后只需要执行 `mongo` 即可连接 MongoDB 服务。

![](MongoDB-media/MongoDB服务.png)

##### 启动服务

```shell
$ net start MongoDB
```

##### 关闭服务

```shell
$ net stop MongoDB
```

##### 移除服务

执行 MongoDB 安装目录下的 `mongod.exe`

```shell
cd D:\MongoDB\bin\
$ mongod.exe --remove
```

**临时运行 MongoDB 服务器** 和 **配置 MongoDB 服务** 任选一个方式启动就可以。

两者之间的区别：

- 临时运行 MongoDB 服务器在每次启动时都需要切换到 `/data/db` 目录**所在的盘符**下执行 `mongod` 指令才生效，否则启动失败。
- 而配置 MongoDB 服务 已经配置好数据库的存储目录了，所以在**任何路径**下都可以开启 MongoDB 服务。

#### .mongorc.js 文件

MongoDB 服务启动时，mongo 会检查用户主目录中【C\User\Administor】名为 `.mongorc.js` 的 JavaScript 文件，如果找到，则在第一个显示提示符之前解释 `mongorc.js`中的内容。如果使用 shell 来计算 JavaScript 文件或表达式，或者在命令行上使用 `--eval` 选项，或者将 .js 文件指定给mongo，mongo 则会在 JavaScript 完成处理后读取 `.mongorc.js` 文件，你可以使用 `--norc` 来防止 `.mongorc.js` 文件被加载。



### 连接/断开数据库

#### 本地连接

方式一：

控制台直接输入`mongo` ，会默认连接到本地的 MongoDB 数据库服务。

```shell
$ mongo
```

方式二：

我们可以在命令窗口中运行 `mongo.exe` 命令即可连接上 MongoDB，执行如下命令：

```javascript
C:\mongodb\bin\mongo.exe
```

#### 远程连接

在连接其他计算机上的 MongoDB 服务器时，需明确指定 ip 主机名 / 端口号。

- 直接使用字符串连接

```shell
mongo "mongodb://<域名/ip地址>:<port>"
```

> `#mongo"mongodb://mongodb0.example.com:28015"`

- 命令行参数 --host

```shell
mongo --host <域名/ip地址>:<port>
```

> `mongo --host mongodb0.example.com:28015`

- 命令行参数 --host ，--port

```shell
mongo --host <域名/ip地址> <port>
```

>  `mongo --host mongodb0.example.com --port28015`

#### 身份验证连接

要连接到 MongoDB 实例，需要进行身份验证。

可以使用 `--user` ，`--password` 参数连接到指定的 MongoDB 服务实例：

```shell
mongo --username <用户名> --password --authenticationDatabase <用户源> --host <ip> --port<port>
```

> `mongo --username alice --password --authenticationDatabase admin --host mongodb0.examples.com --port28015`

#### 断开

在连接状态下，输入 `exit` 指令即可断开数据库连接【不会关闭数据库服务】。

```shell
>exit
```

注意：

- 在没有配置 MongoDB 数据库服务的时候，需要先打开一个 `cmd` 控制台，转到`/data/db` 所在的盘符下，首先指定 `mongod` 打开数据库服务，这个视为**服务端控制台**。
- 然后再打开一个 `cmd` 控制台，专到 MongoDB安装的`\bin` 目录下，输入`mongo `，连接数据库服务。这个视为**客户端控制台**。

> mongod：服务端
>
> mongo：客户端

在客户端控制台中可以输入 MongoDB 操作的命令来实现数据库操作。

# MongoDB Shell

MongoDB 数据库分为两种角色的控制台，即：

> mongod : 服务端
>
> mongo ：客户端

`mongod` 主要负责在用户机中 MongoDB 数据库管理系统的运行和数据管理，`mongo` 则是操作服务器来对数据进行处理。

### Shell REPL 环境

如果你需要进入MongoDB后台管理，你需要先打开mongodb 安装目录的下的`bin`目录，然后执行`mongo.exe`文件，**MongoDB Shell是MongoDB自带的交互式 Javascript shell，用来对MongoDB进行操作和管理的交互式环境【REPL】**。

当你进入mongoDB后台后，它默认会链接到 test 文档（数据库）：

```shell
> mongo
MongoDB shell version: 3.0.6
connecting to: test
……
```

由于它是一个JavaScript shell，您可以运行一些简单的算术运算:

```shell
> 2 + 2
4
>
```

#### 规则

##### 清空输出内容

```shell
cls
```

##### 输入

该 Shell 会等待第二个 ])} 的输入

```shell
> if(1+1
...
```

连续输入两个换行，则会退出等待

```shell
> if(1+1
...
...
>
```

##### Tab 补全提示

在 Shell 中使用 API 方法时。

- 单击 <Tab> 键可补全 API 方法名
- 双击 <Tab> 键可列出有关此字母开头的可用方法列表

```mysql
#单
> db.con.get

#双
> db.con.get
db.con.getCollection(          db.con.getIndices(             db.con.getShardDistribution(
db.con.getDB(                  db.con.getMongo(               db.con.getShardVersion(
...
```

##### 退出

**quit() / exit** ：退出 当前`mongo` 客户端。

##### 帮助

**help**：获取 Mongo Shell 帮助



#### 打印

##### print()

输出指定内容到 Shell 上。

```mysql
> print(2131);
2131
```

##### printjson()

将指定内容转化成  json **对象**输出。

```mysql
> printjson({name:1});
{ "name" : 1 }
```

##### printjson(tojson())

将指定内容转化成  json **字符串**输出。【转义 "" 双引号】

```mysql
> printjson(tojson({name:1}));
"{ \"name\" : 1 }"
```

#### 查看服务器状态信息

##### db.serverStatus()

作用：查看当前 MongoDB 服务器相关状态信息。

```mysql
> db.serverStatus();
{
        "host" : "HKJ-PC",
        "version" : "4.2.11-rc0-1-g000a397",
        "process" : "C:\\Program Files\\MongoDB\\Server\\4.2\\bin\\mongod.exe",
        "pid" : NumberLong(11980),
        "uptime" : 61406,
        "uptimeMillis" : NumberLong(61406263),
        "uptimeEstimate" : NumberLong(61406),
        "localTime" : ISODate("2020-12-10T01:36:02.055Z"),
....
```



### Script Shell 脚本

#### 基本概念

在 MongoDB 中，不仅仅只有 Shell 指令操作，其内部将数据库、集合、文档都视为 JavaScript 对象，并提供了一系列的实例对象API 来操作，这意味着 MongoDB 既可使用 Shell 操作，内部也可使用 REPL 交互式的 JavaScript 对象实例 API 来具体操作数据管理。

由于 MongoDB 内部是以 JavaScript 引擎来编写语法的，所以 **MongoDB 的数据库文件也是以 `.js` 文件来保存的。**

这意味着在 MongoDB 中可以使用 JavaScript 为Shell 编写脚本来对MongoDB 的数据进行操作与管理。

#### 打开新连接

使用 `mongo()` 构造函数的实例来创建一个新链接。

##### Mongo([host:port])

作用：通过 `new ` 创建一个 MongoDB 的新连接，传入 `host:port` 参数指定 MongoDB 主机与端口号。

###### 创建本地连接

```mysql
> var conn = new Mongo();
> conn
connection to 127.0.0.1:27017
> var user = conn.getDB('user'); # 获取到本地 user 数据库
> user
user
> show collections;
3 test
my
```

###### 连接其他实例

```mysql
> var conn = new Mongo('127.0.0.1:27017');
> conn
connection to 127.0.0.1:27017
```

> 以本机 127.0.0.1 ip 地址为例

##### connect(param)

作用：该方法可以通过不构造 Mongo 实例的情况下，新建一个连接，此连接等同于一次会话，作用与 `Mongo()` 一致。

- 参数 `param` ：此参数接收一个字符串，包含` 域名: 端口号/数据库`

```mysql
> var conn = connect('127.0.0.1:27017/user'); 
connecting to: mongodb://127.0.0.1:27017/user
Implicit session: session { "id" : UUID("d5f66c52-976c-4f1a-a911-4af0351fa69a") }
MongoDB server version: 4.2.11-rc0-1-g000a397
> conn
user
```

> 连接本地的 `user` 数据库并保存到 `conn` 变量中。

###### 获取数据库引用

通过连接到指定 MongoDB 服务实例【本机/其他主机 上的】，获取该 MongoDB服务实例中的指定数据库的引用。

```mysql
>var conn = new Mongo();
>db = conn.getDB('user');
>db
user
```

> 连接到本机 MongoDB 实例，并获取 `user` 数据库引用，将 `db` 当前数据库引用指向 `user`  数据库。

#### Shell 助手 与 Script REPL的共同功能

Shell 助手 即 `show`、`use` 等可直接在 Shell 面板中输入的可执行关键字。

Script REPL ：进入 `mongo` 的REPL 交互式环境后，以 JavaScript 引擎来编译解析输入的 JavaScript 代码并作出相应的操作功能。

以下为 Shell 助手 映射到 JavaScript 的共同功能，即两者作用一致：

| Shell 助手         | JavaScript API                                               | 说明                   |
| ------------------ | ------------------------------------------------------------ | ---------------------- |
| show dbs\databases | db.adminCommand('listDatabases');                            | 显示所有数据库列表     |
| use <db>           | db = db.getSiblingDB('<db>');                                | 获取数据库并使用       |
| show collections   | db.getCollectionNames();                                     | 显示当前数据库所有集合 |
| show users         | db.getUsers();                                               | 显示所有用户信息       |
| show roles         | db.getRoles({showBuiltinRoles : true});                      | 显示所有角色信息       |
| show log <logname> | db.adminCommand({ ' getLog '  : '<logname>'});               | 显示全部/指定日志信息  |
| show logs          | db.adminCommand({ ' getLog ' : '*' });                       | 显示全部日志信息       |
| it                 | cursor = db.collection.find();<br />if( cursor.hasNext() ){<br />    cursot.next()<br />} | 迭代剩余的查询结果     |

#### `--eval` 执行 Script

作用：向  `mongo` 传递一个 JavaScript 片段并执行。

```mysql
> mongo --eval 'db.huang.find()'
MongoDB shell version v4.2.11-rc0-1-g000a397
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("d4177113-cf0a-42d2-acb7-e7a32e31fb84") }
MongoDB server version: 4.2.11-rc0-1-g000a397
```

> 对 `mongo` 服务传递 `db.huang.find()` script 脚本，要求其查询 `huang` 集合的所有文档列表。

#### Shell 执行 Js 文件

##### Mongo Shell

你可以直接在 Windows Shell 面板中通过 `mongo` 指令执行当前目录下的 `.js` 文件来进行操作。

语法：

```shell
$ mongo <ip>:<port>/<db> <.js文件>
```

注： **`mongo` 指令所处的路径必须与 `.js` 文件处于同一目录**。

示例：

> 假设 Shell 路径与 `prof.js` 文件都在 C:\Users\Administrator\Desktop 同一个目录中。

`prof.js`

```mysql
var con = db.getCollectionNames();

printjson(con);

var user = db.getSiblingDB('user');

var docs = user.con.find();

while(docs.hasNext()){
	var doc = docs.next();
	print(doc);
}
```

Shell 执行：

```mysql
C:\Users\Administrator\Desktop> mongo localhost:27017/huang prof.js
MongoDB shell version v4.2.11-rc0-1-g000a397
connecting to: mongodb://localhost:27017/huang?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("0ba2ef7c-3541-497b-bc0b-d9f0a56a0fbe") }
MongoDB server version: 4.2.11-rc0-1-g000a397
[ "myCollection" ]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
```

> 此操作会连接 本机 MongoDB ，同时产生一次会话。

##### load([dir])

作用：该方法用于在 MongoDB Shell 环境下使用，传入 `.js` 文件所处的 `dir`   目录来执行该 Js 文件。

该方法接收相对路径 和 绝对路径，相对路径必须与 MongoDB Shell 处于同一目录下。

```mysql
#相对路径
> load('prof.js');
[ ]

#绝对路径
> load('C:\\Users\\Administrator\\Desktop\\mpApplets\\prof.js');
[ ]
true
```

### Windows Shell 命令

#### 通用命令

| 参数             | 描述                                 |
| ---------------- | ------------------------------------ |
| -h \ --help      | 获取命令帮助                         |
| -f \ --config    | 配置参数                             |
| --version        | 输出版本号                           |
| --ipv6           | 启用IPv6 支持【默认禁用】            |
| --maxConns [arg] | 设置最大同时连接数【默认(=1000000)】 |

#### mongod 命令

> 注： [arg] 代表对应的参数配置，(=16) 代表默认值。

##### 基本参数

| 参数                     | 描述                                                         |
| ------------------------ | ------------------------------------------------------------ |
| --quiet                  | 安静输出                                                     |
| --port [arg]             | 指定服务端口号，默认端口27017                                |
| --bind_ip [arg]          | 绑定服务IP，若绑定127.0.0.1，则只能本机访问，不指定默认本地所有IP |
| --logpath [arg]          | 指定MongoDB日志文件，注意是指定文件不是目录                  |
| --logappend              | 使用追加的方式写日志                                         |
| --pidfilepath [arg]      | PID File 的完整路径，如果没有设置，则没有PID文件             |
| --keyFile [arg]          | 集群的私钥的完整路径，只对于Replica Set 架构有效             |
| --unixSocketPrefix [arg] | UNIX域套接字替代目录,(默认为 /tmp)                           |
| --fork                   | 以守护进程的方式运行MongoDB，创建服务器进程                  |
| --auth                   | 启用验证                                                     |
| --cpu                    | 定期显示CPU的CPU利用率和iowait                               |
| --dbpath [arg]           | 指定数据库路径                                               |
| --diaglog [arg]          | diaglog选项 0=off 1=W 2=R 3=both 7=W+some reads              |
| --directoryperdb         | 设置每个数据库将被保存在一个单独的目录                       |
| --journal                | 启用日志选项，MongoDB的数据操作将会写入到journal文件夹的文件里 |
| --journalOptions [arg]   | 启用日志诊断选项                                             |
| --ipv6                   | 启用IPv6选项                                                 |
| --jsonp                  | 允许JSONP形式通过HTTP访问（有安全影响）                      |
| --maxConns [arg]         | 最大同时连接数 默认2000                                      |
| --noauth                 | 不启用验证                                                   |
| --nohttpinterface        | 关闭http接口，默认关闭27018端口访问                          |
| --noprealloc             | 禁用数据文件预分配(往往影响性能)                             |
| --noscripting            | 禁用脚本引擎                                                 |
| --notablescan            | 不允许表扫描                                                 |
| --nounixsocket           | 禁用Unix套接字监听                                           |
| --nssize [arg] (=16)     | 设置信数据库.ns文件大小(MB)                                  |
| --objcheck               | 在收到客户数据,检查的有效性，                                |
| --profile [arg]          | 档案参数 0=off 1=slow, 2=all                                 |
| --quota                  | 限制每个数据库的文件数，设置默认为8                          |
| --quotaFiles [arg]       | number of files allower per db, requires --quota             |
| --rest                   | 开启简单的rest API                                           |
| --repair                 | 修复所有数据库run repair on all dbs                          |
| --repairpath [arg]       | 修复库生成的文件的目录,默认为目录名称dbpath                  |
| --slowms [arg] (=100)    | value of slow for profile and console log                    |
| --smallfiles             | 使用较小的默认文件                                           |
| --syncdelay [arg] (=60)  | 数据写入磁盘的时间秒数(0=never,不推荐)                       |
| --sysinfo                | 打印一些诊断系统信息                                         |
| --upgrade                | 如果需要升级数据库                                           |

##### Replicaton 参数

| 参数              | 描述                                                         |
| ----------------- | ------------------------------------------------------------ |
| --fastsync        | 从一个dbpath里启用从库复制服务，该dbpath的数据库是主库的快照，可用于快速启用同步 |
| --autoresync      | 如果从库与主库同步数据差得多，自动重新同步，                 |
| --oplogSize [arg] | 设置oplog的大小(MB)                                          |

##### 主/从参数

| 参数               | 描述                       |
| ------------------ | -------------------------- |
| --master           | 主库模式                   |
| --slave            | 从库模式                   |
| --source [arg]     | 从库 端口号                |
| --only [arg]       | 指定单一的数据库复制       |
| --slavedelay [arg] | 设置从库同步主库的延迟时间 |

##### Replica set(副本集)选项

| 参数            | 描述           |
| --------------- | -------------- |
| --replSet [arg] | 设置副本集名称 |

##### Sharding(分片)选项

| 参数             | 描述                                                         |
| ---------------- | ------------------------------------------------------------ |
| --configsvr      | 声明这是一个集群的config服务,默认端口27019，默认目录/data/configdb |
| --shardsvr       | 声明这是一个集群的分片,默认端口27018                         |
| --noMoveParanoia | 关闭偏执为moveChunk数据保存                                  |

以上参数都可以写入 `mongod.cfg` 配置文件中。如：

```shell
dbpath = /data/mongodb
logpath = /data/mongodb/mongodb.log
logappend = true
port = 27017
fork = true
auth = true
```

#### mongo 命令

##### 基本参数

| 参数                          | 描述                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| --host [arg]                  | 要连接的 MongoDB 主机【arg ：ip地址】。<br />$ mongo --host localhost<br/># 连接本地的 MongoDB |
| --port [arg]                  | 要连接的 MongoDB 主机端口号【默认 27017】                    |
| --verbose                     | 增加冗长                                                     |
| --shell                       | 在执行文件后运行shell                                        |
| --nodb                        | 启动时不连接mongod 不需要输入“db address”参数                |
| --norc                        | 启动时不会运行 "mongorc.js" 文件                             |
| --eval [arg]                  | 运行 JavaScript                                              |
| --disableJavaScriptJIT        | 禁用 JavaScript 实时编译器                                   |
| --enableJavaScriptJIT         | 启动 JavaScript 实时编译器                                   |
| --disableJavaScriptProtection | 允许自动JavaScript函数封送                                   |
| --retryWrites                 | 在出现暂时性网络错误时自动重试写入操作                       |
| --disableImplicitSessions     | 不要自动创建和使用隐式会话                                   |
| --jsHeapLimitMB [arg]         | 设置js作用域的堆大小限制                                     |

##### 身份验证参数

| 参数                            | 描述                                           |
| ------------------------------- | ---------------------------------------------- |
| -u \ --username [arg]           | 登入用户要验证的用户名。                       |
| -p \ --password [arg]           | 登入用户要验证的密码                           |
| --authenticationDatabase [arg]  | 要验证的用户源（默认为dbname）                 |
| --authenticationMechanism [arg] | 身份验证机制                                   |
| --gssapiServiceName [arg]       | 验证身份时要使用的服务名称【默认（=mongodb）】 |
| --gssapiHostName [arg]          | 要用于远程主机名 GSSAPI/Kerberos 的身份验证    |

##### FLE AWS 参数

| 参数                       | 描述                               |
| -------------------------- | ---------------------------------- |
| --awsAccessKeyId [arg]     | 适用于FLE Amazon KMS的AWS访问密钥  |
| --awsSecretAccessKey [arg] | 适用于FLE Amazon KMS的AWS密钥      |
| --awsSessionToken [arg]    | 可选的AWS会话令牌ID                |
| --keyVaultNamespace arg    | 数据库.collection存储加密的FLE参数 |
| --kmsURL arg               | 重写KMS的URL的测试参数             |

##### TLS 协议参数

| 参数                                  | 描述                                                        |
| ------------------------------------- | ----------------------------------------------------------- |
| --tls                                 | 将tls用于所有连接                                           |
| --tlsCertificateKeyFile [arg]         | TLS的PEM证书/密钥文件                                       |
| --tlsCertificateKeyFilePassword [arg] | TLS的PEM文件中密钥的密码                                    |
| --tlsCAFile [arg]                     | TLS的证书颁发机构文件                                       |
| --tlsCRLFile [arg]                    | TLS的证书吊销列表文件                                       |
| --tlsAllowInvalidHostnames            | 允许连接到主机名不匹配的服务器                              |
| --tlsAllowInvalidCertificates         | 允许连接到具有无效证书的服务器                              |
| --tlsFIPSMode                         | 启动时激活FIPS 140-2模式                                    |
| --tlsCertificateSelector [arg]        | TLS证书选择器参数                                           |
| --tlsDisabledProtocols [arg]          | 要禁用的TLS协议的逗号分隔列表[TLS1\U 0、TLS1\U 1、TLS1\U 2] |

### 数据类型

Mongo BSON【存储类型】可支持除了 JSON 以外的其他数据类型。MongoDB  Shell 以宿主语言为这些数据类型提供本机支持，且MongoDB Shell 还提供了一些类用于支持在 Mongo JavaScript Shell  中使用这些数据类型。

#### Date 类型

Date 类型可用于作为一个字符串 或 Date 对象来返回日期。

在 MongoDB 内部，日期对象存储为带符号的从 1970-1-1 年来的 64 位整数时间戳，以 ms 为单位。

##### 构造函数

###### Date()

作用：返回一个 `string` 类型的 GMT 格式的 `Date` 字符串。

```mysql
> var co = Date();
> co
Fri Dec 04 2020 13:27:48 GMT+0800
```

###### new Date()

作用：构造一个 `Date`  对象，该 `Date` 对象使用 `ISODate()` 构造函数包装。其中包含 24 小时制的当前日期字符串。

```mysql
> var date = new Date();
> date
ISODate("2020-12-04T05:54:49.626Z")
```

###### ISODate()

作用：构造一个 `ISODate()` 对象，用于构造当前 24 小时制的 GMT 日期。

```mysql
> ISODate();
ISODate("2020-12-04T06:02:27.832Z")
```

###### ISODate() 与 Date() 的区别

`Date()` 返回日期字符串，`ISODate()` 则比 `Date()` 字符串少了 8 小时，这是由于mongo中的date类型以UTC（Coordinated Universal Time）存储，就等于GMT（格林尼治标准时）时间。而我当前所处的是+8区，所以mongo shell会将当前的GMT+0800时间减去8，存储成GMT时间。 

#### ObjectId 类型

该类型专门用于生成一个时间戳字符串，在插入每个 文档时用作 `_id` 属性的属性值作为唯一性标识。

**ObjectId()** ：随机构造一个不重复的时间戳字符串：

```mysql
> ObjectId();
ObjectId("5fc9d2ad87db7bfaaf352849")
```

#### NumberLong

默认情况下，**Mongo Shell 将所有数字都视为浮点值**，MongoDB Shell 提供 `NumberLong()` 构造函数来处理64位整数。

##### NumberLong(Long)

作用：该构造函数接收一个`string` 类型的 `long`  长整型数值来构造一个 NumberLong 类型。

`Long` 参数取值最大不能超过 JavaScript 定义的最大整数值 `Number.MAX_SAFE_INTEGER`  【2^53 - 1】。

示例：

```mysql
> db.c.insertOne({ name : 1, age : NumberLong('78484889') });
{
        "acknowledged" : true,
        "insertedId" : ObjectId("5fc9daae87db7bfaaf35284a")
}
>db.c.find();
{ "_id" : ObjectId("5fc9daae87db7bfaaf35284a"), "name" : 1, "age" : NumberLong(78484889) }
```

注意：尽管 `Long` 参数可以是不带 `'` 的数值类型，但不建议这么做。

#### NumberInt

##### NumberInt(int)

作用：该构造函数用于构造一个 32 位的整数值。

```mysql
> NumberInt('48556');
NumberInt(48556)
```

注意：尽管 `int` 参数可以是不带 `'` 的数值类型，但不建议这么做。

#### NumberDecimal

##### NumberDecimal(decimal)

默认情况下，MongoDB Shell 将**所有数字都视为 64 位双精度浮点值**。即**MongoDB 没有 float 类型，所有小数都是 Double 类型**。

它提供了 `NumberDecimal()` 构造函数来显示传入 **128位的十进制浮点值**，内部可对其进行精确的十进制舍入。

此功能适用于处理货币数据的应用程序，如金融、税务和科学计算等。

一般来说，建议 `decimal` 参数传入 `string` 类型的双精度浮点值，以免造成精度损失。

```mysql
> var double = NumberDecimal('1055.55');
> double
NumberDecimal("1055.55")
```

 若 `decimal` 直接传入 `double` 类型的双精度浮点值，容易造成精度损失的后果，不建议这么做。

```mysql
> var double = NumberDecimal(1055.55);
> double
NumberDecimal("1055.55000000000")
```



#### 类型检查

MongoDB Shell 为了确定字段的类型，提供了 `typeof` 和 `instanceof` 两个运算符用于检测字段类型。

##### typeof

作用：输出指定`字段`的类型。

```mysql
> typeof db.c.findOne({ age : NumberLong(78484889)});
object

> typeof 123
number

> typeof '213'
string

> typeof null;
object

> typeof undefined
undefined

> typeof ObjectId;
function

> typeof ObjectId();
object
```

##### instanceof

语法：**a instanceof A**

作用：判断 `a` 是否是 `A` 的实例对象，是 返回 `true`，不是 返回 `false`。

```mysql
> var a = new Date();
> a instanceof Date;
true
```





# 数据库操作

## Shell 指令集

#### 查看所有数据库

```mariadb
show [dbs/databases]
```

- admin 0.00 GB	系统级默认数据库
- local 0.00 GB     系统级默认数据库

`如果配置了数据库服务的日志文件，则会多一个 config 数据库。`

#### 查看当前使用的库

```shell
db
```

第一次使用，默认会输出 `test` ，`test` 是MongoDB 数据库中的默认数据库，因为没有插入数据，所以`show dbs` 不会输出 `test` 这个数据库。

#### 切换数据库



```mysql
use 数据库名
```

切换到某个数据库。MongoDB的数据库是**动态**创建的。

**注：如果这是一个未创建的数据库，那么在切换时，内部会自动默认创建要切换的数据库，并切换到此数据库使用，不需要特定的 create 语句，同时只有当插入一条真实的 document 文档数据时，才会真正创建该数据库**。

## Script 实例 API 

#### 引用多个数据库

##### **db.getSiblingDB(< serviceName>)**

作用：该操作会获取`serviceName` 数据库对象实例的引用，即可在一个面板中同时使用多个数据库对象。

```mysql
db = db.getSiblingDB(<'users'>); # 将当前数据库对象切换到 users
record = db.getSiblingDB('records'); # 获取 records 数据库对象的引用，并保存到 resord 变量中
```

输出

```shell
> db
user
> record
record
```

#### 获取帮助

```mysql
db.help();
```

#### 查看数据库版本

```mysql
db.version();
```

#### 查看数据库名

```mysql
db.getName();
```

#### 身份验证连接

如果 `Mongo()` 要连接的 MongoDB 实例下的某个数据库需要强制访问控制，则可以通过 `db.auth()`  输入 `username` 、`password` 对该数据库进行身份验证来完成数据库连接。

##### `db.auth(<username>,<password>)`

> 作用等同于 Shell 的：**mongo --username <uname> --password <pwd>**

```mysql
> db.auth('huang','123456');
```

##### passwordPrompt()

`<password>` 参数可传入 ``passwordPrompt()` ` 方法来以另一种方式输入密码：

```mysql
> db.auth('huang',passwordPrompt());
Enter password:
```

####  查看所有集合

```mysql
> db.getCollectionNames();
[ "- --", "c", "con", "stu" ]
```

#### 删除数据库

##### db.dropDatabase()

作用：删除当前数据库 `db` 。

```mysql
> db.dropDatabase();
{ "dropped" : "user", "ok" : 1 }
```

> {
>
> ​	"droped" : <删除的数据库名>
>
> ​	"ok" ：<是否删除>
>
> }



# 集合操作

### Shell 指令集

#### 查看库中所有集合

```mysql
show collections;
```

### Script 实例 API

#### 获取帮助

##### **db.collection.help();** 

作用：获取 collection 集合可使用的 API 方法帮助。

```mysql
db.c.help();
```

#### 创建集合

##### db.createCollection(name,options);

语法：

```mysql
db.createCollection( <name>,
   {
     capped: <boolean>,
     size: <number>,
     max: <number>,
     storageEngine: <document>,
     validator: <document>,
     validationLevel: <string>,
     validationAction: <string>,
     indexOptionDefaults: <document>,
     viewOn: <string>,              // Added in MongoDB 3.4
     pipeline: <pipeline>,          // Added in MongoDB 3.4
     collation: <document>,         // Added in MongoDB 3.4
     writeConcern: <document>
   }
)
```

> **注：`options` 参数都是可选的**

作用：**在指定数据库 `db` 下创建一个名称为 `name` 的指定架构的集合。**

参数：

- `name `：集合名

- `options` ： <document>【均为可选参数】

  - `capped`：是否创建一个有**存储上限**的集合。

    - true：则 `size ` 属性必须设定集合的最大大小
    - false：该集合没有存储上限

  - `size` ：<Number>

    - 指定上限集合的最大大小（以字节为单位）。一旦该集合达到上限大小，则删除旧文档，为新文档腾出空间。

  - `max` ：设定集合允许的最大文档数。`size` 限制优先于 `max` 限制。

    - 如果有上限的集合在达到 `max` 最大文档数限制 之前 达到 `size` 大小限制，则 MongoDB 会删除旧文档，在此之前，需要确保 `size` 最大大小能够容纳 `max` 限制的最大文档数。

  - `storageEngine`：仅适用于WiredTiger存储引擎。允许用户在创建集合时基于每个集合为**存储引擎**指定配置。

    - 相当于 SQL 的 `DBEngine`

    - > { storage-engine-name ：{options}}

  - **`validator` ：为该集合指定文档的架构。即字段个数、字段取值约束、字段插入顺序等。**

    - > **{ validator : { field : value ...} }**

  - `validationLevel` ：规定在更新过程中指定 **文档验证机制的严格程度**

    - `off` ：不验证插入/更新
    - `strict` ：将验证机制应用于所有插入/更新操作 【默认】
    - `moderate`：验证机制仅用于现有文档的插入/更新，无效文档则不验证

  - `validationAction` ：规定在插入/更新无效文档时的验证机制【允许插入无效文档】

    - `error` ：文档必须在写入之前通过验证，否则插入失败 【默认】
    - `warn`：文档不必通过验证。若写入之前文档验证失败，则插入时仅记录验证失败的信息

  - `indexOptionDefaults`：允许用户在创建集合时为索引指定默认配置。

    - >  ` indexOptionDefaults `选项接受一个` storageEngine` 文档，该文档应采用以下格式：
      >
      > {<storage-engine-name>：<options>}
      >
      > 在复制期间验证在创建索引时指定的存储引擎配置，并将其记录到操作日志中，以支持具有使用不同存储引擎的成员的副本集。

  - `viewon` ：从该集合创建视图的源集合或视图的名称。

    - 该名称不是集合或视图的完整名称空间。 即不包含数据库名称，而是与要创建的视图包含相同的数据库。 您必须在与源集合相同的数据库中创建视图。

  - `pipeline`：聚合管道规定

  - `collation`：规定集合的默认排序规则。

  - `writeConcern`：读写操作

###### 示例

> 通常 `db.createCollection()`  与 `$jsonSchema`  运算符配合使用
>
> 集合规则：
>
> > 1、创建一个有上限的集合
> > 2、集合最大限制为 5 m
> > 3、集合最大文档数为 5000 个
> > 4、集合指定 Schema 架构，使用 `$jsonSchema` 运算符编写
> > 5、指定集合在插入/更新文档时，只对有效文档进行验证
> > 6、规定在插入 无效文档时必须通过验证，否则失败
>
> 按照以上规则，创建名为 `Storage` 的集合：

```mysql
db.createCollection("Storage",{
    capped : true, # 创建一个有存储上限的集合
    size : 5242800 , # 设置集合存储上限为 5m 字节
    max : 5000, # 设置集合最大存储文档数为 5000 个
    validator : { # 编写该集合的文档架构
        $jsonSchema : { # 设定文档验证规则，即文档架构
            bsonType : 'object', # 文档 bson 类型
            required : ['id','name','sex'], # 必填字段
            properties : { # 字段列表
                id : {
                    bsonType : 'number', # 字段类型
                    description : '学生编号' # 字段注释 comment
                },
                name : {
                    bsonType : 'string',
                    pattern : '[qwertyuiop]', # 检查约束，规定该字符串字段的输入范围，会在插入时验证
                    description : '学生姓名'
                },
                sex : {
                    bsonType : 'string',
                    enum : ['男','女','保密'], # 检查约束，规定字段只能插入哪些完整值
                    description : '性别'
                }
            }
        }
    }
})
```

> 执行结果：
>
> > { 
> >     "ok" : 1.0
> > }

测试：

插入正确数据：

```mysql
db.Storage.insertOne({
    id : 1,name : 'qwe',sex : '男'
});
```

> 执行结果：
>
> { 
>     "acknowledged" : true, 
>     "insertedId" : ObjectId("5fdf06345acd880a447a9e0e")
> }

插入错误数据：

> `name` 字段规定只能输入 `qwertyuiop` ，而以下示例 为 `name` 字段输入 `asd` 不合法值  

```mysql
db.Storage.insertOne({
    id : 1,name : 'asd',sex : '男'
});
```

> 执行结果：
>
> [js] WriteError: Document failed validation 【文档验证失败】

#### 引用/命名集合

##### **db.getCollection(name) **

作用：

- 获取指定集合 `name` 的引用，与 `db.collection` 作用一致。若该集合不存在，可直接创建。
- 可为集合以特殊字符命名，同时若集合名本身不符合规范无法直接调用，也可将集合名传入该函数来间接调用
  - 一般情况下，MongoDB 默认约定集合命名不得含有数字，空格等开头。

不过可以通过 `db.getCollection(<name>)` 来为集合以特殊字符命名。除此之外，此 API 与 `db.collection` 作用无异。

```mysql
> db.getCollection("3 test").insertOne({ name : 1});
{
        "acknowledged" : true,
        "insertedId" : ObjectId("5fc74989e6b575e98a1fa795")
}
> show collections;
3 test
```

#### 删除集合

##### db.collection.drop()

作用：该操作会删除 `collection` 集合本身以及它内部所有的文档数据。并返回 `true / false ` 。

```mysql
> db.myCollection.drop();
true
```

#### 重命名集合

##### db.c.renameCollection(name)

作用：将集合 `c` 的名称改为 `name`。

```mysql
> db.col.renameCollection('myCollection');
{ "ok" : 1 }
> show collections;
myCollection
```

#### 获取文档大小

##### Object.bsonsize(document);

作用：获取 `document` 文档的 `bson` 大小，以 `byte` 为单位。

```mysql
> Object.bsonsize(db.dept.find());
78751
```



# CURD 操作

在MongoDB中，基于集合数组结构存储数据，其中存储的是 {key : value} 键值对的 json 对象，表示为文档对象。但是它集合的某些特性有点像表结构。MongoDB 的CRUD 以 集合 为单位来操作。

## 概念

MongoDB 的数据操作都是通过 JavaScript 引擎编写的 API 方法，它内部遵循 Js 语法，不仅可以使用 `var` 定义变量，还可以用于操作等等，同时 MongoDB 的每个 API 方法都会返回一个相应的对象，该对象可用 `var` 变量接收。

在 MongoDB 中，数据库和集合都不需要手动创建，当我们创建文档时，如果文档所处的集合/数据库不存在则会自动创建。即使用 `use` 的时候，数据库可以不存在，MongoDB 会自动创建此虚拟数据库，且只有当为 `use` 使用的数据库插入一条真实的 document 文档数据时，才会真正创建该数据库。

**若[数据库/集合]中没有[数据库/集合]，则[数据库/集合]也会随之删除。**

示例：

```mysql
var s = db.con.find(); # 查询出当前集合下的所有文档数据。并返回该对象给 s 变量。
```

如图：

![](MongoDB-media/变量接收.png)

## 插入数据

MongoDB 内部是**基于 JavaScript 实现文档数据操作**的，可以通过 API 调用的形式来实现数据操作【增删改查】。且MongoDB的存储数据的是集合数组，可以插入任意类型，任意长度的数据，不需要事先进行 int varchar 的类型规定。`可以把 MongoDB的数据操作理解为 往数组中插入元素。`

> **每次插入一条数据，MongoDB 会自动为该文档创建一个随机的 `_id` 属性用作索引**。

### **insert([{},{}])**

作用：**[批量-单个]插入文档数据到集合中。**

```mysql
db.<集合名>.insert([{key:value},{key:value}]);
```

> 注：一次性插入多条 {} ，应使用 [] 数组包含。若没有 [] ，则表示只插入一条，尽管后面有多个 {}，也仅插入第一条 {}。

示例：

```mysql
> db.con.insert([{name : 1},{name : 2}]);
BulkWriteResult({
        "writeErrors" : [ ],
        "writeConcernErrors" : [ ],
        "nInserted" : 2,
        "nUpserted" : 0,
        "nMatched" : 0,
        "nModified" : 0,
        "nRemoved" : 0,
})
```

BulkWriteResult 对象，表示批量插入多条数据：

- writeErrors：发生写入错误时的信息
- writeConcernError：none
- nInserted：新插入的数据条数
- nUpserted：更新插入的数据条数
- nMatched：none
- nModified：更新的数据条数
- nRemoved：删除的数据条数

### **insertOne({...}) **

作用：**插入一条文档数据到集合中。**

```mysql
db.<集合名>.insertOne({key : value})
```

MongoDB 的集合是**动态**创建的。只要当给定某个文档名，且调用 API 插入数据的时候，内部会自动在当前使用的数据库下创建给定的集合。

- db：代表【指向】 `use 数据库名` 所动态创建的数据库。

示例：

```mysql
> db.students.insertOne({ name: 'jack'}) #若 students 集合不存在则会自动创建，并往该集合中插入一条文档数据
WriteResult {
        "acknowledged" : true,
        "insertedId" : ObjectId("5d5cafe4741278b4fac0ecd1")
}
```

WriteResult 对象，该对象表示插入一条数据：

- acknowledged：此对象是否公开。 true 表示对象数据公开。
- insertedId：默认主键。MongoDB 会在插入某个键值对对象数据成功后，自动为其分配唯一性的 主键 id。

### insertMany([{},...])

作用：**批量插入文档数据到集合中**。

```mysql
db.<集合名>.insertMany([{key:value,...}]);
```

示例：

```mysql
> db.con.insertMany([{a:1},{b:2}]);
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("5fc75a40e6b575e98a1fa79e"),
                ObjectId("5fc75a40e6b575e98a1fa79f")
        ]
}
```

### ObjectId 唯一标识

当我们向集合中插入文档时，如果没有给文档设定 `_id` ，则 MongoDB 会自动为每个文档都生成一个 `_id` 属性，表示该文档的**唯一性**。

> `_id` 属性名是不可改的，是 MongoDB 默认约束的每个文档的唯一性标识。

```mysql
> db.con.find();
{ "_id" : ObjectId("5fc75064e6b575e98a1fa796"), "name" : 1 }
{ "_id" : ObjectId("5fc75295e6b575e98a1fa797"), "name" : 1 }
{ "_id" : ObjectId("5fc752c4e6b575e98a1fa798"), "name" : 1 }
{ "_id" : ObjectId("5fc75316e6b575e98a1fa799"), "name" : 2 }
```

MongoDB 自动生成的 `_id` 属性值是一个 `ObjectId` 类型的，该类型针对于机器码 + 时间戳 来创建，每ms 改变一次值，几乎不重复。

我们也可以调用 `ObjectId()` 来随机生成一个 `_id` 值。

```mysql
> ObjectId();
ObjectId("5fc83b1d3ad09ec773dd8061")
```

若不想用 MongoDB 默认给定的 `ObjectId()` 值，可以在插入文档时，自定义 `_id` 属性值。

```mysql
> db.c.insert({_id : 1,name : 2});
WriteResult({ "nInserted" : 1 })
```

## 更新数据

为了更新文档，MongoDB 提供了更新操作符 **`$set`**  来修改字段值。

### 更新运算符

#### $set

作用：用于更新文档指定的字段值，若该字段不存在，则创建该字段，并给定 `$set` 指向的值。

语法：

```mysql
{
	{<query>},
	{
        $set : {
            <field> : <value>
        }
	}
}
```

> **通过 `query` 条件查询出若干文档，并将指定 `field` 字段修改为 `value` 值**

#### $unset

作用：用于删除文档指定的字段。

语法：

```mysql
{
	{<query>},
	{
        $unset : {
            <field> : <value>
        }
	}
}
```

> 删除 `field` 字段，不用管 `value` 取值多少。

示例：

> 假设文档结构如下：
>
> { "_id" : 1.0,   "quiz1" : 0.0}

```mysql
db.students2.update({_id : 1},{ $unset : { quiz1 : 1}});
```

> { 
>     "_id" : 1.0
> }

#### $inc

作用：在原有值的基础上增加一定的值，可以用于 [增/减] 字段值。**增加：正值，减少：负值**。

> 等同于 +=

语法：

```mysql
{
	{<query>},
	{
        $inc : {
            <field> : <value>
        }
	}
}
```

> 为所有薪资低于1000的员工增加工资400元
>
> ```mysql
> db.emp.updateMany({ sal :{$lte : 1000} },{ $inc : { sal : 400}});
> ```

#### $currentDate

作用：用于更新每个文档的元属性 `lastModified` ，若该字段不存在，则创建该字段。

> `lastModified` ：上一次的修改时间

取值：

- true：`lastModified`  更新为当前日期。
- false：不更新，使用上一次 `lastModified` 的值。

语法：

```mysql
{
	{<query>},
	{
		$currentDate : {
			lastMidified : [true||false]
		}
	}
}
```

#### $replaceRoot

作用：用指定的文档替换原文档，该操作将替换原文档中的所有现有字段，包括 `_id` 字段。

> 从 MongoDB 4.2开始，添加了一个新的聚合变量 `$replaceWith` ，它是 `replaceRoot` 的别名。

语法：

```mysql
{ $replaceRoot : { newRoot : <replaceDocument> } }
```

> `replaceDocument` 替换文档可以是解析为文档的任何表达式，若 `replaceDocument` 不是文档或不存在，则该聚合变量执行出错

### update()

作用：更新一个或多个文档。默认只修改一个文档。

语法：

```mysql
db.collection.update(<query>,<update>,<option>);
```

**若在查询后，文档没有相应要更新的 `update ` 字段，则默认为每个查询到的文档新建该 `update ` 字段**

`option` 配置参数：

- `query` ： 选择条件
- `update`  ：修改字段
- `option` ：更新执行参数。【可选】
  - upsert：< boolean>
    - **若设置为 true，则在没有与查询条件匹配文档时创建新文档。默认值为 false，即在找不到匹配项时不会创建新文档。**
  - multi : < boolean>
    - **若设置为 true，则更新满足查询条件的多个文档。默认值为 false，即只更新一个文档。**
  - writeConcern： < document>
  - collation：< document>
  - arrayFilters：[ < filterdocument1>,...]
  - hint ：< document | string >

#### 替换

注意：`update()` 方法**若不使用 `$set` 更新操作符**的话，默认情况下**是将`query` 查询出来的文档替换为 `update` 新文档** 。

示例：

> 假设文档结构如下：
>
> db.students2.insertMany([
>    { "_id" : 1, quiz1: 8, test2: 100, quiz2: 9, modified: new Date("01/05/2020") },
>    { "_id" : 2, quiz2: 5, test1: 80, test2: 89, modified: new Date("01/05/2020") },
> ])

```mysql
db.students2.update({_id : 1}, { quiz1 : 10});
```

> 这句代表将 `_id`  为 1 的文档中的属性替换为 `quiz1:10` 这一个文档。
>
> db.students2.find();
>
> { "_id" : 1.0, "quiz1" : 10.0}

若不是替换，则需要使用 `$set` 操作符来指定具体修改的现有属性。

```mysql
db.students2.update({_id : 1},{ $set : { quiz1 : 100}});
```

#### 修改一个

`update()` 默认情况下，是修改一个文档。

> 假设文档结构如下：
>
> db.test.insertMany([
>     { name : 'huang', age : 1 ,address : '湖南' },
>     { name : 'kai', age : 2 ,address : '湖南' },
>     { name : 'jun', age : 3 ,address : '湖南' },
>     { name : 'aaa', age : 4 ,address : '湖南' }
> ]);

```mysql
db.test.update({name : 'huang'}, { $set : {name : 'huangkaijun'}});
```

> WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })

#### 修改多个

若要更新多个文档 ，则需要 `option` 第三个参数的 `multi` 属性设置为 `true` 。

```mysql
db.test.update({address : '湖南'}, { $set : {name : 'huangkaijun'}},{
    multi : true
});
```

> WriteResult({ "nMatched" : 4, "nUpserted" : 0, "nModified" : 4 })

#### 更新时插入文档

若`update()` 方法的`query` 没有查询到匹配文档时，默认情况下是不会执行任何操作，若想要在该情况下，为集合插入该新文档，则可以将 `option` 参数的 `upsert`  属性设置为 `true` 。

示例：

```mysql
db.test.update( { size : 1}, { $set : { gender : '男'} },{upsert : true,multi : true});
```

> db.test.find({},{_id : 0});
> { "name" : "huang", "age" : 1, "address" : "湖南", "size" : 1, "gender" : "男" }
> { "name" : "kai", "age" : 2, "address" : "湖南", "size" : 1, "gender" : "男" }
> { "name" : "jun", "age" : 3, "address" : "湖南", "size" : 1, "gender" : "男" }
> { "name" : "aaa", "age" : 4, "address" : "湖南", "size" : 1, "gender" : "男" }

#### 更新文档插入字段

`update()` 方法还有一个好处就在于可以为指定的字段添加若干属性。

当 `query` 查询到指定文档后，想要为该文档的某个属性添加若干字段，可以利用该字段作为 `query` 查询条件，然后以 `update()` 的语法传入第二个参数，即要为该字段添加的属性。

> 假设文档结构如下：
>
> db.student.insertMany([
>     {name : 'Alan', job : 'Student', isDel : 0  },
>     { name : 'Swith', job : 'Student',  isDel : 0 },
>     { name : 'Halen',job : 'Student',isDel : 0},
>     { name : 'Jack', job : 'Student',  isDel : 0 }
> ]);

```mysql
db.student.update({name : 'Alan'},{$set : {size : 1}});
```

> db.student.find();
>
> {name : 'Alan', job : 'Student', isDel : 0,size : 1},
> { name : 'Swith', job : 'Student',  isDel : 0 },
> { name : 'Halen',job : 'Student',isDel : 0},
> { name : 'Jack', job : 'Student',  isDel : 0 }

#### 小结

- 若 `update()` 没有查询到文档，则新建该文档
- 若 `update()` 没有使用 `$set` 运算符，则表示替换
- 若 `update()` 的 `query` 查询到文档，使用了 `$set` 运算符
  - 若`$set`指定的字段存在，则 为修改一个文档的字段值，
  - 若`$set` 指定的字段不存在，则会为结果文档的 `query` 参数中的字段添加 `$set` 指定的字段。
- `update()` 默认为修改一个文档，若 `multi` 参数为 true，则修改多个文档。
- 若 `update()` 没有查询到文档，默认不执行操作，将 `upsert` 设为 true，则新建该 `$set` 指定的字段为新  文档。

### updateOne()

作用：更新一个文档。

语法：

```mysql
db.collection.updateOne({query},{<update operator> : { <field> : <value> }}, <option>);
```

> 先用 `query` 条件查询出文档，然后再用 `$set` 运算符对查询出的文档作出修改。若设置 `option` 参数，则根据该参数来指定操作。 

示例：

> 假设集合文档结构如下：
>
> db.inventory.insertMany( [
>    { item: "canvas", qty: 100, size: { h: 28, w: 35.5, uom: "cm" }, status: "A" },
>    { item: "journal", qty: 25, size: { h: 14, w: 21, uom: "cm" }, status: "A" }
> ] );

> 查询出`item` 为 `canvas` 的文档，并将该文档中的 `qty` 属性值修改为 `200`，`status` 属性值修改为 `B`。

```mysql
db.inventory.updateOne({
    item : 'canvas'
},{
    $set : {
        qty : 200,
        status : 'B'
    },
    $currentDate : {
		lastModified : true
    }
});
```

> db.inventory.find({item : 'canvas'},{_id : 0,size:0});
> { "item" : "canvas", "qty" : 200, "status" : "B", "lastModified" : ISODate("2020-12-10T04:50:45.110Z") }

#### option

该参数可以在执行 `updateOne()` 过程中，对遇到的某些情况作出预处理。

##### upsert

作用：在执行 `updateOne()` 更新文档操作时，若 `query` 未查询到文档，则将新文档 `document` 直接插入到原集合中。

取值：

- true：新建新文档 `document`
- false ：不做任何预处理。【默认】 

```mysql
db.inventory.updateOne({
    item : 'canvas'
},{
    $set : {
        qty : 200,
        status : 'B'
    },
    $currentDate : {
		lastModified : true
    }
},{upsert : true});
```

 

### updateMany()

作用：更新多个文档。

语法：

```mysql
db.collection.updateMany({<query>}, { <update operator> : { <field> : <value>... } });
```

> 先通过 `query` 条件查询出文档，然后再使用 `$set` 运算符对查询出的文档作出修改。若要更新一个文档的多个属性，可使用 `[]` 包含若干要修改的属性。

示例：

> 假设 `inventory` 集合文档结构如下：
>
> db.inventory.insertMany( [
>    { item: "canvas", qty: 100, size: { h: 28, w: 35.5, uom: "cm" }, status: "A" },
>    { item: "journal", qty: 25, size: { h: 14, w: 21, uom: "cm" }, status: "A" },
>    { item: "mat", qty: 85, size: { h: 27.9, w: 35.5, uom: "cm" }, status: "A" },
>    { item: "mousepad", qty: 25, size: { h: 19, w: 22.85, uom: "cm" }, status: "P" },
>    { item: "notebook", qty: 50, size: { h: 8.5, w: 11, uom: "in" }, status: "P" },
>    { item: "paper", qty: 100, size: { h: 8.5, w: 11, uom: "in" }, status: "D" },
>    { item: "planner", qty: 75, size: { h: 22.85, w: 30, uom: "cm" }, status: "D" },
>    { item: "postcard", qty: 45, size: { h: 10, w: 15.25, uom: "cm" }, status: "A" },
>    { item: "sketchbook", qty: 80, size: { h: 14, w: 21, uom: "cm" }, status: "A" },
>    { item: "sketch pad", qty: 95, size: { h: 22.85, w: 30.5, uom: "cm" }, status: "A" }
> ] ); 

> 查询出 `qty` 小于 80 的若干文档，并对其 `status` 属性修改为 `B`。

```mysql
db.inventory.updateMany({
    qty : {
        $lt : 80
    }
},{
    $set : {
        status : 'B'
    }
});
```

> db.inventory.find({ status : 'B' }, {_id:0,size : 0,lastModified : 0});
> { "item" : "canvas", "qty" : 200, "status" : "B" }
> { "item" : "journal", "qty" : 25, "status" : "B" }
> { "item" : "mousepad", "qty" : 25, "status" : "B" }
> { "item" : "notebook", "qty" : 50, "status" : "B" }
> { "item" : "planner", "qty" : 75, "status" : "B" }
> { "item" : "postcard", "qty" : 45, "status" : "B" }

### replaceOne()

作用：替换文档。

语法：

```mysql
db.collection.replaceOne(<query>,<document>);
```

> **查询出集合中 符合`query` 条件的文档，并替换为 `document` 新文档。** 

描述：要替换 `_id` 字段以外的文档的所有内容，需要将一个全新的文档作为第二个参数 `document` 传递给`replaceOne()`  函数。

替换文档时，**新文档 `document` 必须仅由字段/值组成，即不包含更新运算符表达式**。**替换文档可以具有与原文档不同的字段**，在替换文档中，由于 `_id` 字段是不可变的，故**在替换时可以省略 `_id` 字段**，**若确实要插入 `_id` 字段，必须与原文档的 `_id` 字段具有相同值**。

示例：

> 假设原文档结构如下：
>
> { 
>     "_id" : ObjectId("5fd1fcf7e41d992a9cb948c8"), 
>     "name" : "huang", 
>     "age" : 12.0
> }

```mysql
db.inventory.replaceOne({ name : 'huang'}, {
    _id : ObjectId("5fd1fd6de41d992a9cb948dd"),
    person_name : 'kaijun',
    person_age : 13
})
```

> db.inventory.find();
>
> { 
>     "_id" : ObjectId("5fd1fd6de41d992a9cb948dd"), 
>     "person_name" : "kaijun", 
>     "person_age" : 13.0
> }

#### 文档字段顺序

若不出现以下情况，MongoDB 会在执行写操作后保留原文档字段的顺序。

- `_id` 字段始终是文档中的第一个字段
  - 若 `_id` 字段的值比其他文档的值都小，则**按字典排序**默认第一位。
- **更新的字段名称重命名**可能导致文档中字段的重新排序

### 数组更新操作符

当集合文档中的属性值是 Array 数组时，可采用 MongoDB 提供了 数组操作符来对数组进行处理。

#### $push

作用：向指定的数组添加一个新元素。若数组已存在要添加的元素，依然推入该数组队列中。【元素可重复】

> 假设文档结构如下：
>
> hobby:{movies:["A Chinese Odyssey","King of comedy"]}

```mysql
db.user.update({username : 'tangseng'}, {$push : {"hobby.movies" : "Interstellar"}});
```

> "hobby" : {
>         "movies" : [
>             "A Chinese Odyssey", 
>             "King of comedy", 
>             "Interstellar"
>         ]
> }

#### $addToSet

作用：向指定的数组添加一个新元素。若数组已存在要添加的元素，则不会添加该新元素。【元素不可重复】

> 假设文档结构如下：
>
> hobby:{movies:["A Chinese Odyssey","King of comedy"]}

```mysql
db.user.update({username : 'tangseng'}, {$addToSet : {"hobby.movies" : "Interstellar"}});
```

> WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 0 })

### 聚合管道更新

使用聚合管道可以实现更强大的更新操作，例如根据当前字段值表达条件更新，亦或使用另一个字段的值更新一个字段。

#### 聚合变量

聚合变量是指 MongoDB 为简化一些操作而预先设定的特定变量，其中含有具体值。

**聚合变量使用 `$$` 开头，并以 `''` 双引号包裹。**

##### $$NOW

取值：当前 ISO 格式时间。

> 等同于 NOW()

> 假设文档结构如下：
>
> {  "_id" : 2.0,  "test1" : 98.0,   "test2" : 100.0,   "test3" : 102.0,  "modified" : ISODate("2020-01-04T16:00:00.000+0000") }

```mysql
db.students.updateOne( { _id: 2 }, [ { $set: { "test3": 98, modified: "$$NOW"} } ] );
```

> 找出 `_id` 属性为 `2` 的文档，将其 `test3` 属性值修改为 `98`，`modified`  属性值修改为 当前时间。

##### $$ROOT

取值：引用正在修改的当前文档。通常配合 `$mergeObjects`  运算符使用。



## 删除数据

### remove()

作用：默认情况下删除多个文档，也可只删除一个文档，由参数指定。

语法：

```mysql
db.collection.remove(<query>,<justOne>);
```

注意：即便文档删除后，`remove()` 操作也不会删除索引。

`justOne` 参数：

- true ：只删除一个文档
- false：删除多个文档【默认】

示例：

> 假设文档结构如下：
>
> db.test.insertMany([
>     {name : 'Alan',age : 11},
>     {name : 'Swith',age : 32},
>     {name : 'Jack',age : 32},
>     {name : 'OpenCV',age : 32},
>     {name : 'Halen',age : 344},
> ]);

#### 删除多个

```mysql
db.test.remove({age : 32});
# 删除所有 age : 32 的文档。
```

> WriteResult({ "nRemoved" : 3 })

#### 删除一个

```mysql
db.test.remove({age : 32},true);
```

> WriteResult({ "nRemoved" : 1 })

注意：若 `remove(,true) ` 匹配到多个文档，但只想删除一个，Mongo **默认会删除匹配到的文档列表第一个**。

#### 删除所有

`remove()` 方法必须传入参数，若想要不指定 `query` 查询条件，可以**传入 `{}` 代表删除所有文档。**

```mysql
db.test.remove({});
```

> WriteResult({ "nRemoved" : 4 })

但是这种方式来清空集合**性能比较差**，**`remove({})` 会先一个个查询出来再删除**，清空过程比较哝余，为避免性能消耗，若想直接清空集合，可直接使用 `db.test.drop()` 来删除 `test` 集合。

#### 删除约定

在真实应用场景中，其实每个业务数据库中的数据并不会真正的删除，一般会将数据保留下来，只是不让用户看到，但是真实用户想删除的数据还在后台里的数据库中，这是为了方便后期用户可能误删、找回、用户可以对某些删除的内容举报、企业检索敏感词等等业务的操作，所以一般数据库中的数据并不会真正的删除，而是通过为文档设定一个字段，用来表示该文档是否被删除，如果被删除则不会显示在用户界面上。

示例：

> 假设文档结构如下：
>
> db.student.insertMany([
>     { name : 'Alan', job : 'Student', isDel : 0 },
>     { name : 'Swith', job : 'Student', isDel : 0 },
>     { name : 'Halen', job : 'Student', isDel : 0 },
>     { name : 'Jack',  job : 'Student', isDel : 0 },
> ]);
>
> 设定 `isDel` 字段表示该文档是否被删除，0 ：未删除， 1 ：已删除

```mysql
db.student.update({name : 'Alan'}, {$set : {isDel : 1}});
# 删除 name: "Alen" 的文档数据，其实就是更新该文档的 `isDel`  字段设置为不显示在用户界面。
```

> 当查询时，通过 设定 `find()` 条件即可对具体的用户显示/不显示相应的内容。
>
> db.student.find({isDel:0});

### deleteOne()

作用：删除一个文档。

语法：

```mysql
db.collection.deleteOne(<filter>,<option>);
```

参数列表：

- `filter` ：查询条件
- `option` 参数：
  - writeConcern ：< document>
  - collation：< document>
    - 排序规则
  - hint：< document | string>
    - 索引规则

示例：

```mysql
db.student.deleteOne({isDel:1});
```

> { 
>     "acknowledged" : true, 
>     "deletedCount" : 1.0
> }

若 `filter` 参数**为 `{}` 则删除该集合中第一个文档**。

```mysql
db.student.deleteOne({});
```

> { 
>     "acknowledged" : true, 
>     "deletedCount" : 1.0
> }

### deleteMany()

作用：删除多个文档。

语法：

```mysql
db.collection.deleteMany(<filter>,<option>);
```

`option` 参数：

- `writeConcern` ：< document> 
- `collation `：< document>

示例：

```mysql
db.student.deleteMany({ job : 'Student' });
```

> { 
>     "acknowledged" : true, 
>     "deletedCount" : 4.0
> }

若 `filter` 参数为 `{}` ，则删除该集合中的所有文档。

```mysql
db.student.deleteMany({});
```

> { 
>     "acknowledged" : true, 
>     "deletedCount" : 4.0
> }

## 查询数据

集合通过调用 API 的形式来查找当前集合下存储的所有 键值对数据【文档对象】。

### find()

> **查询所有数据**

作用：**查找给定集合下的所有文档数据。**

```mysql
db.students.find()

# { "_id" : ObjectId("5d5cafe4741278b4fac0ecd1"), "name" : "jack" }
# { "_id" : ObjectId("5d5cb29d741278b4fac0ecd2"), "age" : 19 }
```

调用 find() 方法后，会输出集合下插入存储的所有对象数据，包括 **唯一主键名 `_id`** ，{ key : value} 键值对数据。

若 `find()` 函数调用后，没有使用变量接收返回的**游标**，则默认**最多迭代 20 个文档对象**出来，**使用 `it` 可以再次迭代 20次**。

#### `it` 扩展数据展示页

```mysql
it
```

```mysql
> db.c.find().size();
22
> db.c.find();
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcc9"), "age" : 2131, "posts" : 213 }
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcca"), "age" : 213, "posts" : 2131 }
{ "_id" : ObjectId("5fc7a8544b4e07fd893efccb"), "age" : 2123, "posts" : 489 }
{ "_id" : ObjectId("5fc7ae2f4b4e07fd893efccc"), "age" : 1, "posts" : 2 }
{ "_id" : ObjectId("5fc7ae2f4b4e07fd893efccd"), "age" : 1, "posts" : 2 }
...
# 20 条数据
> it
{ "_id" : ObjectId("5fc7ae2f4b4e07fd893efcdd"), "age" : 1, "posts" : 2 }
{ "_id" : ObjectId("5fc7ae2f4b4e07fd893efcde"), "age" : 1, "posts" : 2 }
```

### find(query)

#### 条件查询

作用：通过对集合中现有文档的某个/多个属性 `query` 进行筛选，输出满足 `query ` 中属性及属性值条件的所有文档。

```mysql
> db.emp.find({ job : '职员' });
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ac"), "empno" : 7369, "ename" : "林冲", "job" : "职员", "mgr" : 7902, "hiredate" : ISODate("1980-12-16T16:00:00Z"), "sal" : 800, "depno" : 20 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b6"), "empno" : 7876, "ename" : "李逵", "job" : "职员", "mgr" : 7902, "hiredate" : ISODate("1987-07-12T16:00:00Z"), "sal" : 1100, "depno" : 20 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b7"), "empno" : 7900, "ename" : "武松", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1981-12-02T16:00:00Z"), "sal" : 950, "depno" : 10 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b9"), "empno" : 7934, "ename" : "鲁智深", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1982-01-22T16:00:00Z"), "sal" : 1300, "depno" : 10 }
```

> 筛选出 `emp` 集合中的 `job` 属性值为 `职员` 的所有文档。== select * from emp where job = '职员';

当 `query` 为 **`{}`** 时，表示为**查询所有文档**：

```mysql
> db.dept.find({});
{ "_id" : ObjectId("5941f2bac1bc86928f4de49a"), "deptno" : 10, "dname" : "财务部", "loc" : "北京" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49b"), "deptno" : 20, "dname" : "办公室", "loc" : "上海" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49c"), "deptno" : 30, "dname" : "销售部", "loc" : "广州" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49d"), "deptno" : 40, "dname" : "运营部", "loc" : "深圳" }
```

#### 复合查询

复合查询可以为集合文档中的多个字段指定条件。

逻辑运算符 AND 隐式地连接复合查询的子句，以便查询筛选集合中匹配条件的文档。

即**当对 `find()` 方法提供了多个条件时，默认引用了 `AND` 运算符来进行复合查询**。

```mysql
> db.emp.find( { job : '职员', depno : 10 } ); ;
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b7"), "empno" : 7900, "ename" : "武松", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1981-12-02T16:00:00Z"), "sal" : 950, "depno" : 10 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b9"), "empno" : 7934, "ename" : "鲁智深", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1982-01-22T16:00:00Z"), "sal" : 1300, "depno" : 10 }

#等同于 select * from emp where job = '职员' and depno = 10;
```

> 查询出 `emp` 集合中 `job` 职位是职员，`depno` 部门号是 10 的所有员工。

#### 嵌套字段查询

> 向文档对象中的某个具体属性作出查询

**使用 `.` 运算符来指定文档的`嵌入/嵌套`文档作为查询对象。**

> 假设 `test` 集合文档结构如下：
>
> country : {
> 		name : '中国',
> 		province : {
> 			name : '湖南省',
> 			city : {
> 				name : '郴州市',
> 				county : {
> 					name : '嘉禾县'
> 				}
> 			}
> 		}
> 	}
>
> 查询出 `province` 是湖南省的文档数据来，即可使用对象结构的使用方式通过 `.` 运算符来操作。

```mysql
db.test.find({
    "country.province.name" : '湖南省'
});
```

#### 模糊查询

> **等同于 like '%'**

##### /^/

作用：筛选出文档中某个属性值包含有某个 `param` 值的若干文档。

```mysql
> db.emp.find( { job : /^销/ } ););
{ "empno" : 7499, "ename" : "孙二娘", "job" : "销售", "mgr" : 7698}
{ "empno" : 7521, "ename" : "扈三娘", "job" : "销售", "mgr" : 7698}
{ "empno" : 7654, "ename" : "潘金莲", "job" : "销售", "mgr" : 7698}
{ "empno" : 7844, "ename" : "阎婆惜", "job" : "销售", "mgr" : 7698}

# 等同于 select * from emp where job like '销%';
```

> 查询出 `emp ` 集合中 `job` 属性值前以 `销` 字开头的文档。



### findOne(query);

> **查询单个数据**

作用：通过对集合中现有文档的某个属性 `query` 进行筛选，输出拥有该 `query ` 属性的单个文档。

- **若符合 `query` 条件的文档有多个，则仅返回第一个。否则应当使用 `find(query)`**。

```mysql
> db.c.findOne({age : 1});
{ "_id" : ObjectId("5fc7ae2f4b4e07fd893efccc"), "age" : 1, "posts" : 2 }
```

若没有传入 `query` 查询条件，则取集合中**第一个文档**。

```mysql
> db.dept.findOne();
{
        "_id" : ObjectId("5941f2bac1bc86928f4de49a"),
        "deptno" : 10,
        "dname" : "财务部",
        "loc" : "北京"
}
```

### 查询运算符

#### 比较运算符

##### $eq

> 等同于 = 

语法：

```mysql
db.collection.find({ <field> : { $eq : <value> } });
```

查询 `collection` 集合中 `field` 字段的属性值 **等于** `value` 值的所有文档。

> 若 `value` 是一个数组，则完全匹配 `value` 数组中的所有元素，包括元素顺序。

示例：

```mysql
> db.student.find({ name : {$eq : "Swith"} });
{ "_id" : ObjectId("5fd5c06643d7413870b94fd8"), "name" : "Swith", "job" : "Student", "isDel" : 0 }
```

> 等价于 db.studeng.find({ name : 'Swith' });

##### $lt

> 等同于 **<** （less than）

语法：

```mysql
db.collection.find( { <field> : { $lt : <value>} } );
```

查询 `collection` 集合中`field` 字段的属性值 **小于** `value` 值的所有文档。

```mysql
> db.emp.find({ job : '职员', depno : {$lt : 20} });
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b7"), "empno" : 7900, "ename" : "武松", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1981-12-02T16:00:00Z"), "sal" : 950, "depno" : 10 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b9"), "empno" : 7934, "ename" : "鲁智深", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1982-01-22T16:00:00Z"), "sal" : 1300, "depno" : 10 }
```

> 等同于 select * from emp where job = '职员' and depno < 20;

and + or + < 示例

```mysql
> db.emp.find( { empno : { $lt : 7788 } }, { $or : [ { job : '职员'}, {mgr : { lt : 77} } ] });
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ac") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ad") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ae") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4af") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b0") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b1") }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b2") }
```

> 等同于 select * from emp where empno < 7788 and (job = '职员'  or mgr < 77);

##### $lte

> 等同于 **<=** （less than or equal to）

语法：

```mysql
db.collection.find( { <field> : { $lte : <value>} } );
```

查询 `collection` 集合中`field` 字段的属性值 **小于等于** `value` 值的所有文档。

##### $gt

> 等同于 **>** （greater than）

语法：

```mysql
db.collection.find( { <field> : { $gt : <value>} } );
```

查询 `collection` 集合中`field` 字段的属性值 **大于** `value` 值的所有文档。

##### $gte

> 等同于 **>=** （greater than or equal to）

语法：

```mysql
db.collection.find( { <field> : { $gte : <value>} } );
```

查询 `collection` 集合中`field` 字段的属性值 **大于等于** `value` 值的所有文档。

##### $ne

> 等同于 **!=**（not equal to）

语法：

```mysql
db.collection.find( { <field> : { $ne : <value>} } );
```

查询 `collection` 集合中`field` 字段的属性值 **不等于** `value` 值的所有文档。

##### $in

> 等同于 in

语法：

```mysql
db.collection.find({  <field> : { $in : [value1,value2...] } })
```

查询`collection` 集合中 `field`属性的**取值是 `value1`、`value2` ... 该范围内**的文档。

```mysql
> db.dept.find( {deptno : {$in : [10,20]}} );
{ "_id" : ObjectId("5941f2bac1bc86928f4de49a"), "deptno" : 10, "dname" : "财务部", "loc" : "北京" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49b"), "deptno" : 20, "dname" : "办公室", "loc" : "上海" }
# 等同于 select * from dept where deptno in 10,20;
```

> 查询 `dept` 集合中 `deptno` 属性值是 `10`、`20`的文档。

##### $nin

> 等同于 **not in** 

语法：

```mysql
db.collection.find({  <field> : { $nin : [value1,value2...] } })
```

查询`collection` 集合中 `field`属性的**取值不是 `value1`、`value2` ... 该范围内**的文档。

#### 逻辑运算符

##### $and

> 等同于 and 

语法：

```mysql
db.collection.find({ $and : [{<expre1>},{<expre2>}...] });
```

作用：**`$and` 运算符对一个或多个表达式(<expre1 ,expre2>...)的数组执行逻辑 AND 操作，然后选择满足数组中所有表达式的文档**。

> 若第一个表达式为 false，将不计算其他的表达式。

示例：

> 假设文档结构如下：
>
> { "empno" : 7369, "ename" : "林冲", "mgr" : 7902, "sal" : 1200, "depno" : 20 }
> { "empno" : 7499, "ename" : "孙二娘", "mgr" : 7698, "sal" : 1600, "comm" : 300, "depno" : 30 }
> { "empno" : 7521, "ename" : "扈三娘", "mgr" : 7698, "sal" : 1250, "comm" : 500, "depno" : 30 }
> { "empno" : 7566, "ename" : "卢俊义", "mgr" : 7839, "sal" : 2975, "depno" : 20 }
> { "empno" : 7654, "ename" : "潘金莲", "mgr" : 7698, "sal" : 1250, "comm" : 1400, "depno" : 30 }
> { "empno" : 7698, "ename" : "西门庆", "mgr" : 7839, "sal" : 2850, "depno" : 30 }
> { "empno" : 7782, "ename" : "柴进", "mgr" : 7839, "sal" : 2450, "depno" : 10 }

可使用隐式 AND 操作：

```mysql
> db.emp.find({ $and : [{ sal : { $lt : 2500 }} , { sal : { $exists : true } } ] });
{ "empno" : 7369, "ename" : "林冲", "mgr" : 7902, "sal" : 1200, "depno" : 20 }
{ "empno" : 7499, "ename" : "孙二娘", "mgr" : 7698, "sal" : 1600, "comm" : 300, "depno" : 30 }
{ "empno" : 7521, "ename" : "扈三娘", "mgr" : 7698, "sal" : 1250, "comm" : 500, "depno" : 30 }
{ "empno" : 7654, "ename" : "潘金莲", "mgr" : 7698, "sal" : 1250, "comm" : 1400, "depno" : 30 }
{ "empno" : 7782, "ename" : "柴进", "mgr" : 7839, "sal" : 2450, "depno" : 10 }
{ "empno" : 7844, "ename" : "阎婆惜", "mgr" : 7698, "sal" : 1500, "comm" : 0, "depno" : 30 }
{ "empno" : 7876, "ename" : "李逵", "mgr" : 7902, "sal" : 1100, "depno" : 20 }
{ "empno" : 7900, "ename" : "武松", "mgr" : 7782, "sal" : 1350, "depno" : 10 }
{ "empno" : 7934, "ename" : "鲁智深", "mgr" : 7782, "sal" : 1300, "depno" : 10 }
```

> 查询出 `emp` 集合中 `sal` 字段小于 2500 且 `sal` 存在的若干文档。
>
> 等价于 db.emp.find({ sal : { $lt : 2500,$exists : true } }); 【使用了隐式 AND 操作】

只能使用显式 AND 操作

```mysql
db.emp.find({ 
    $and : [
        { $or : [{sal : {$lt : 2500}},{sal : { $exists : true }}]},
        { $or : [{ job : '销售' }]}
    ]
});
```

> 查询出 `emp` 集合中  `sal` 字段小于 2500 且 `sal` 存在的若干文档 或者 `job` 为 `销售` 的若干文档。
>
> 该语句不能只能使用显式 `$AND` 运算符，因为使用了两个 `$or` 或运算符。

##### $not

> 等同于  **！**【取反】

语法：

```mysql
db.collection.find({<field> : { $not : { <operator-expression> }}});
```

作用：`$not`  对指定的 `<operator-expression>` 执行 逻辑NOT操作，并选择**与该查询结果不匹配**的文档。

> `<operator-expression>` 是一对 `field : value ` 查询选择器

注意：**`$not`  只能配合其他查询运算符并影响该运算符查询的结果，不能单独作为条件来查询文档。**

示例：

> 假设文档结构如下：
>
> [{ name : 'Jack', job : '销售', dept : '销售部', sal : 6000 },
> { name : 'Swith', job : '销售', dept : '销售部', sal : 6500},
> { name : 'Kalamazoo', job : '销售', dept : '销售部', sal : 5000},
> { name : 'Dawson', job : '部门经理', dept : '销售部', sal : 10000},
> { name : 'Alan', job : '客服', dept : '运营部', sal : 4000},
> { name : 'Gem', job : '客服', dept : '运营部', sal : 4000},
> { name : 'Halen', job : '客服', dept : '运营部', sal : 4000},
> { name : 'Aria', job : '客户经理', dept : '运营部', sal : 9000}]

```mysql
db.test.find({ sal : { $not : { $lt : 6000 } } });
```

> 查询 `test` 集合中 `sal` 字段 不小于 6000 的若干文档 。【`$lt` 是 小于，`$not` 为其查询不匹配该 `$lt` 条件的文档】

##### $nor

语法：

```mysql
db.collection.find({ $nor : [<expression1>,<expression2>...] });
```

作用： `$nor` 运算符**对一个或多个查询运算符的数组做逻辑或 `OR` 运算**，并**选择数组中查询表达式匹配失败的文档**。

示例：

> 假设文档结构如下：
>
> {  "deptno" : 10.0,  "dname" : "财务部",  "loc" : "北京"},
> {  "deptno" : 20.0, "dname" : "办公室",  "loc" : "上海"},
> { "deptno" : 30.0, "dname" : "销售部", "loc" : "广州"},
> { "deptno" : 40.0, "dname" : "运营部", "loc" : "深圳"}

```mysql
db.dept.find({ $nor : [{deptno : 10},{ dname : '办公室' }] });
```

> 以上语句会选择 `dept ` != 10，`dname` != `办公室` 的若干文档。
>
> 输出结果：
>
> > { "deptno" : 30.0, "dname" : "销售部", "loc" : "广州"},
> > { "deptno" : 40.0, "dname" : "运营部", "loc" : "深圳"}

#####  $or

> 等同于 **or**

语法：

```mysql
db.collection.find( { $or [ {}, {}] } );
```

查询 `collection` 集合中符合 `$or` 条件数组中的任一条件的文档。

```mysql
> db.emp.find( { $or : [ { job : '职员' }, { sal : { $lt : 20}} ] });
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ac"), "empno" : 7369, "ename" : "林冲", "job" : "职员", "mgr" : 7902, "hiredate" : ISODate("1980-12-16T16:00:00Z"), "sal" : 800, "depno" : 20 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b6"), "empno" : 7876, "ename" : "李逵", "job" : "职员", "mgr" : 7902, "hiredate" : ISODate("1987-07-12T16:00:00Z"), "sal" : 1100, "depno" : 20 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b7"), "empno" : 7900, "ename" : "武松", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1981-12-02T16:00:00Z"), "sal" : 950, "depno" : 10 }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b9"), "empno" : 7934, "ename" : "鲁智深", "job" : "职员", "mgr" : 7782, "hiredate" : ISODate("1982-01-22T16:00:00Z"), "sal" : 1300, "depno" : 10 }

# select * from emp where job = '职员' or sal < 20;
```

> 查询 `emp` 集合中 `job` 职位是 `职员`   或者    `sal` 薪资小于 `20` 的文档
>
> db.emp.find({ $or : [{sal : {$lt : 1000}, {sal : {$gt : 2500}}}]});
>
> > 查询 `emp` 集合中 `sal` 小于 1000 或 大于 2500  的文档

#### 元素运算符

##### $exists

> 等同于 **exists**，判断**是否存在**

取值：

- **true ：存在**
- **false：不存在**

> 假设集合文档结构如下：
>
> db.inventory.insert([
> { name : 'haung', age : 13, city : '湖南' },
> { name : 'kai', age : 14 },
> { name : 'jun', age : 15 },
> ]);

```mysql
db.inventory.find({ city : { $exists : false } });
```

> 输出不存在 `city` 字段的文档

##### $type

> **类型判断**

MongoDB 将**每个 BSON 类型都划分了编号**，以便于在查询时，直接给定编号即可指定要检查的类型。

- **int ：1**
- **string ：2**
- **Object：3**
- **Array：4**
- **undefined ：6**
- **ObjectId ：7**
- **true / false ：8**
- **Date：9**
- **null ：10**

> 假设有下列结构：
>
> db.inventory.insertMany([
> { _id: 1, item: null },
> { _id: 2 }
> ]);

```mysql
> db.inventory.find({item : { $type : 10 }});
{ "_id" : 1, "item" : null }
```

> 查询 null 值。

#### 求值运算符

##### $expr

语法：

```mysql
db.collection.find({ $expr : {<operator> : [ <field1>,<field2> ]	} });
```

作用：**`$expr` 运算符运用 `operator` 表达式对每份文档中 `<field1>,<field2>` 两个字段值或基本值进行运算来筛选文档。**

参数 ：

- `operator` ：可以是任何一种表达式
- `field` ：
  - 字段值：**使用 `$field` 的格式对字段引用**
    - 若取值是字段，则`field1 ` 字段对 `field2` 字段进行 `operator` 表达式运算。
  - 基本值：直接填入即可

示例：

> 假设文档结构如下：
>
> { "_id" : 1, "category" : "food", "budget": 400, "spent": 450 }
> { "_id" : 2, "category" : "drinks", "budget": 100, "spent": 150 }
> { "_id" : 3, "category" : "clothes", "budget": 100, "spent": 50 }
> { "_id" : 4, "category" : "misc", "budget": 500, "spent": 300 }
> { "_id" : 5, "category" : "travel", "budget": 200, "spent": 650 }

字段：

```mysql
db.expr.find({ $expr : { $lt : ["$budget","$spent"] } });
```

> 查询出 `expr` 集合中 `budget` 字段值 小于 `spent` 字段值的所有文档。

基本值：

```mysql
db.expr.find({ $expr : { $ne : ["$category","food"] } });
```

> 查询出 `expr` 集合中 `category` 字段 不等于 `food`  的所有文档。



##### $text

作用：对**使用文本建立索引的字段**中的内容进行文本检索，以此匹配出相应的文档。

语法：

```mysql
{
	$text : {
		$search : <string>,
		$language : <string>,
		$caseSensitive : <boolean>,
		$diacritSensitive : <boolean>
	}
}
```

属性

###### $search

作用：传入用于查询文本索引的字符串内容。

注：**若传入的检索字符串是含空格的，除非指定为一体的短语，否则MongoDB 会对其做 逻辑或 Or 处理**。

> 例如： $search : "Coffee Script" 
>
> > MongoDB 会对 `Coffee Script` 进行 Or 处理，对 `Coffee`  和 `Script`  拆分开来分别检索。
>
> **若要匹配一个短语，而不是单个术语，则使用 `\` 转义字符，通过 `""` 双引号括起来**
>
> > **$search : "\\" Coffee Script \\""**
>
> 注：**若 `$search`  字符串同时包含短语 和 术语，则仅匹配包含该 短语  的文档。**

###### $language

作用：规定文本检索时采用的语言解释器，其中包含停用词列表、词干分析器等。

>  若设置为 `none` 则仅采用简单的标记化。

语言选择

| Language Name | ISO 639-1 (Two letter codes) |
| :------------ | :--------------------------- |
| `danish`      | `da`                         |
| `dutch`       | `nl`                         |
| `english`     | `en`                         |
| `finnish`     | `fi`                         |
| `french`      | `fr`                         |
| `german`      | `de`                         |
| `hungarian`   | `hu`                         |
| `italian`     | `it`                         |
| `norwegian`   | `nb`                         |
| `portuguese`  | `pt`                         |
| `romanian`    | `ro`                         |
| `russian`     | `ru`                         |
| `spanish`     | `es`                         |
| `swedish`     | `sv`                         |
| `turkish`     | `tr`                         |

###### $caseSensitive

作用：在检索文本过程中，是否 启用/禁用 **区分大小写。**

> **默认为 false，即忽略大小写**

###### $diacriticSensitive

作用：是否对文本中的变音字符进行敏感检索

> 默认为 false，即不开启对变音字符敏感搜索

###### 使用限制

- **一个查询最多只能有一个 `$text` 表达式**
- `$text`  表达式不能出现在 `$nor` 、`$elemMatch`  表达式中
- 若要在 `$or` 表达式中使用 `$text` 表达式，则必须将 `$or` 数组中的每个子句都建立索引
- 若查询包含 `$text`  表达式，则不能使用 `hint()`、也不能指定 `$natura` 排序
- 不能将需要特殊文本索引的$ text表达式与需要不同类型特殊索引的查询运算符组合在一起，例如 `$near`
- **视图不支持 `$text` 文本检索**

在聚合管道中：

- **`$text` 表达式在阶段中只能出现一次**
- **`text` 表达式不能出现在 `$or `、`$nor`  表达式中**
- 包含 `$text` 的 `$match`  阶段必须是管道中的第一阶段

###### 否定词 -

MongoDB  中，将 `-` 连字符视为 `$text` 文本检索的否定词，即无效。

- **使用 `-` 连字符前缀的单词会否定一个单词**
  - 例如 `-app` ，在文本检索中，不会匹配包含 `app` 字符的文档。
- 否定词会从结果集中排除包含否定词的文档
- **传递仅包含否定词 `-` 的检索字符串时， `$text` 将不检索任何文档。**
  - 即  `$search : "-" `，否定所有。
- **有些组合单词 `pre-market` 本身带有 `-` 连字符，在这种情况下，可使用 `(-)` 以表示将 `-` 否定词转移为 普通的连字符。**
  - 即 `$search : "pre(-)market"`。
  - 若仅想否定 `market` 这个单词，则直接中间加个空格 ，如 `pre  -market` 。

###### 停用词

`$text` 会忽略特定于语言的停用词，例如 `and` 、`English` 等。

###### 示例

> 假设在 `article` 集合中 为 `subject` 字段创建了一个文本索引，即可对  `subject` 字段进行文本检索。

```mysql
db.article.createIndex({ subject : 'text' });
```

> `article ` 集合文档结构如下：
>
> > db.articles.insert(
> >    [
> >      { _id: 1, subject: "coffee", author: "xyz", views: 50 },
> >      { _id: 2, subject: "Coffee Shopping", author: "efg", views: 5 },
> >      { _id: 3, subject: "Baking a cake", author: "abc", views: 90  },
> >      { _id: 4, subject: "baking", author: "xyz", views: 100 },
> >      { _id: 5, subject: "Café Con Leche", author: "abc", views: 200 },
> >      { _id: 6, subject: "Сырники", author: "jkl", views: 80 },
> >      { _id: 7, subject: "coffee and cream", author: "efg", views: 10 },
> >      { _id: 8, subject: "Cafe con Leche", author: "xyz", views: 10 }
> >    ]
> > )

```mysql
db.articles.find({ $text : { $search : 'coffee' } });
```

> 查询所有`subject` 字段包含 `coffee` 文本内容的文档



##### $mod

作用：执行**取模 % 运算**以选择文档。

语法：

```mysql
db.collection.find({ field : { $mod : [<divisor>,<remainder>] } });
```

- **`divisor` 除数**
- **`remainder` 余数**

> 注： `$mod`  运算符必须传入两个参数，不多不少，否则会发生错误。

描述： **`$mod`  运算符会遍历每个文档中的 `field`  字段值与 `divisor`  参数进行取模运算，看余数是否等于 `remiander`  参数，若等于，则选中输出，否则不选择**。即 **`field % divisor = remiander`**。

示例：

> 假设文档结构如下：
>
> { "id" : 1, "age" : 1 }_
>
> { "id" : 2, "age" : 2 }
> { "id" : 3, "age" : 3 }
> { "id" : 4, "age" : 4 }
> { "id" : 5, "age" : 5 }

```mysql
> db.person.find({ age : { $mod : [2,0] } });
{ "_id" : 2, "name" : "b", "sex" : "女", "age" : 2 }
{ "_id" : 4, "name" : "d", "sex" : "女", "age" : 4 }
```

> 求出 `age` 字段值 取模 `2` 为 0 的若干文档。即 `age % 2 = 0 `。

##### $regex

语法：

> 下列语法任选其一：

```mysql
{ <field> : { $regex : /pattern/, $options : <option> } }
{ <field> : { $regex : 'pattern', $options : <option> } }
{ <field> : { $regex : /pattern/<option>} } 
```

作用：为查询操作提供正则表达式规则

###### option

正则表达式匹配模式，可选择指定的规则来匹配相应的字符串：

- **i**：**忽略大小写**
- **m**：对于包含锚点的正则表达式（以 ^ 开头，$ 结尾），可在 `^` 开头和 `$`结尾  **匹配多行字符串**
  - 若正则表达式不包含 `^ ` 和 `$` 锚点，则 该模式 无效
- **x**：**忽略所有空白字符**，除非转义。此外，它会**忽略 未转义的 `#` 字符 、  `\n` 换行符、空格**。
- **s**：**允许 . 字符匹配所有字符**，包括换行符

> 注： `$regex` 不能在 `$in` 运算符中使用，只能使用 JavaScript 提供的 `/pattern/`  格式。
>
> > { name: { $in: [ /^acme/i, /^ack/ ] } }

##### $where

语法：

```mysql
{ $where : <string | JavaScript code> }
```

作用：使用 `$where` 运算符可以将包含有 JavaScript 表达式的 `string` 字符串或 完整的 JavaScript 函数传递给查询系统。即**使用 JavaScript  语言来完成查询功能。**

> **在 `$where` 提供的 JavaScript  函数中， `this` 或 `obj` 代表 `find()` 迭代到的当前文档**
>
> > `$where` 运算符只能用于顶层文档，**不能应用于 嵌套文档 中**。

###### 属性/函数

Map-Reduce  操作和  `$where`  运算符无法访问 MongoDB Shell 中 某些可用的的全局成员或变量，如 `db`。

以下 JavaScript 属性、函数均可用于 Map-Reduce 操作 和 `$where` 运算符：

| 可用属性 | 可用函数    |                    |
| -------- | :---------- | :----------------- |
| args     | assert()    | Map()              |
| MaxKey   | BinData()   | MD5()              |
| MinKey   | DBPointer() | NumberInt()        |
|          | DBRef()     | NumberLong()       |
|          | doassert()  | ObjectId()         |
|          | emit()      | print()            |
|          | gc()        | printjson()        |
|          | HexData()   | printjsononeline() |
|          | hex_md5()   | sleep()            |
|          | isNumber()  | Timestamp()        |
|          | isObject()  | tojson()           |
|          | ISODate()   | tojsononeline()    |
|          | isString()  | tojsonObject()     |
|          | UUID()      | version()          |

###### 注意事项

- 不要使用全局变量，如 `db` 
- `$where` 不能使用索引，因此可以使用 `$lt`、`$gt` 等运算符来提高查询性能
- 通常，仅当无法使用其他查询运算符时，才会使用 `$where` 。若使用 `$where` ，则至少包含一个查询运算符来过滤结果集。

非 `$where`  组件优势：

- MongoDB 会在 `$where` 语句之前执行普通的非 `$where` 查询组件，若非 `$where` 查询语句不匹配任何文档，则 MongoDB 将不会使用任何 `$where` 运算符。

###### 示例

> 假设 `articles` 集合文档结构如下：
>
> db.articles.insert(
>    [
>      { _id: 1, subject: "coffee", author: "xyz", views: 50 },
>      { _id: 2, subject: "Coffee Shopping", author: "efg", views: 5 },
>      { _id: 3, subject: "Baking a cake", author: "abc", views: 90  },
>      { _id: 4, subject: "baking", author: "xyz", views: 100 },
>      { _id: 5, subject: "Café Con Leche", author: "abc", views: 200 },
>      { _id: 6, subject: "Сырники", author: "jkl", views: 80 },
>      { _id: 7, subject: "coffee and cream", author: "efg", views: 10 },
>      { _id: 8, subject: "Cafe con Leche", author: "xyz", views: 10 },
> 	{ _id: 2, name: "Anya", username: "anya", first_login: "2001-02-02" }
> 	]
> )

> 返回 articles 集合中 subject 字段值为 string 的文档
>
> ```mysql
> db.articles.find({ $where : function (){
>     return isString(this.subject); 
> } });
> ```

> 返回 与指定哈希值匹配的文档
>
> ```mysql
> db.players.find({ $where : function (){
>     return (hex_md5(this.name) == "9b53e667f30cd329dca1ec9e6a83e994");
> } });
> ```
>
> > 执行结果：
> >
> > > { _id: 2, name: "Anya", username: "anya", first_login: "2001-02-02" }



### 数组查询

#### 简介

当文档对象中含有数组字段时，可以使用 `[]`  操作符来进行操作。要在数组上指定相等条件，使用 `field : value` 的格式 ，其中 `value` 是要匹配的确切数组，**包含元素的顺序**。

> 假设 `test`集合文档结构如下：
>
> db.test.insertMany([
>  {
>      name : ['Alan','Swith','Kalary','Alex','Daniel']
>  },
>  {
>      name : ['Alan','Claire','Cafe','Coffee','Aliez']
>  },
>  {
>      name : ['Alan','Swith','Kalary','Alex','Daniel']
>  }
> ]);
>
> 查询 `name` 属性值为` ['Alan','Claire','Cafe','Coffee','Aliez'] `的文档

```mysql
db.test.find({
    name : ['Alan','Claire','Cafe','Coffee','Aliez']
});
```

以上语句是判断数组的所有元素是否都匹配，匹配则返回，如果想要只对数组中某个元素进行匹配，可使用 `$all` 运算符。

#### 数组查询运算符

##### $all 

作用：查询集合中数组属性含有 `$all` 运算符指定的元素值的若干文档。

 ```mysql
db.test.find({
    name : { $all : ['Claire'] }
});

# 查询 test 集合中有数组`name` 包含有 `Claire` 元素的所有文档
 ```

> 作用与下例一致：

```mysql
db.test.find({
    name : 'Claire'
});
```

以上例子，作用也与 `$all` 运算符一致。

##### $elemMatch

作用：查询满足多个条件的数组元素。`$elemMatch` 可以为数组的元素同时设定多个条件 `{check1,check2}`，以便于至少有一个数组元素满足所有指定的条件。

> 假设 `test` 集合文档结构如下：
>
> db.test.insert([
>  {  price : [50,60,70,80,90] },
>  { price : [55,65,75,85,95] },
>  { price : [105,115,125,135,145] }
> ]);

```mysql
> db.test.find({
    price : {
        $elemMatch : {
            $gt : 90,
            $lt : 145
        }
    }
});

#输出结果
{ "_id" : ObjectId("5fd0c04069026956ca4f1a7e"), "price" : [ 55, 65, 75, 85, 95 ] }
{ "_id" : ObjectId("5fd0c04069026956ca4f1a7f"), "price" : [ 105, 115, 125, 135, 145 ] }
```

> 查询出 `test` 集合中所有文档的数组元素中是否有包含 大于 90，小于 145 的数组项。
>
> 由以上 文档结构可以得知：
>
> price[0] 数组中所有的数组项值是 `50-90`，而 `price[1]`  中最后一个数组项是 `90` ，刚好符合 `$elemMatch` 设定的 是否大于 90 该条件，即符合条件，而 price[2] 数组中的数组项的值全都符合条件。

##### $size

作用：使用 `$size` 运算符按元素个数来查询数组。

注：**一定是 等于 `$size` 个数才符合条件，若大于/小于该 `$size`个数则无效**。

> 下例查询数组元素个数为 5 个的文档。

```mysql
> db.test.find({ price : { $size : 5 } });

{ "_id" : ObjectId("5fd0c04069026956ca4f1a7d"), "price" : [ 50, 60, 70, 80, 90 ] }
{ "_id" : ObjectId("5fd0c04069026956ca4f1a7e"), "price" : [ 55, 65, 75, 85, 95 ] }
{ "_id" : ObjectId("5fd0c04069026956ca4f1a7f"), "price" : [ 105, 115, 125, 135, 145 ] }
```

#### 按数组索引查询

##### 数组.索引

使用 `数组.索引` 的格式指向文档中数组属性的某个具体元素，数组索引 从 `0` 开始。

> 假设集合的文档结构如下：
>
> db.test.insert([
> {price : [1,2,34,5,6,7]},
> {price : [11,564,8914,989,981]}
> ]);
>
> 查询集合中的 `price` 数组中第 `1 ` 个索引的元素小于 50 的文档

```mysql
db.test.find({
    'price.1' : { $lt : 50}
});

# price.1 == price[1]
```

#### 查询嵌入文档数组

即在数组中嵌入的是文档，而非基本值。

例如下例插入数据：

> db.test.insert([
>  {
>      dept: '项目组',
>      member : [
>          {   name : 'Alan', job : '项目组长'  },
>          {  name : 'Swith',  job : '测试工程师' },
>          {  name : 'Banam',  job : '系统运维工程师' },
>          { name : 'Jack', job : '视觉体验设计师' }
>      ]
>  }
> ]);

```mysql
> db.test.find({ 'member' : { name : 'Alan',job : '项目组长' } });

{ "_id" : ObjectId("5fd0d11c69026956ca4f1a80"), "dept" : "项目组", "member" : [ { "name" : "Alan", "job" : "项目组长" }, { "name" : "Swith", "job" : "测试工程师" }, { "name" : "Banam", "job" : "系统运维工程师" }, { "name" : "Jack", "job" : "视觉体验设计师" } ] }
```

> 查询集合中所有文档的 `member` 数组中包含有 `{ name : 'Alan',job : '项目组长' }` 文档数据的文档。



### 投影查询

投影：**只返回查询结果表中的某列**。

MongDB 中的投影查询是在设定条件的同时，为要投影的字段给定特殊值 `1` ，即代表要投影该列显示。

投影参数：

- **1 ：显示该列**
- **0 ：隐藏该列**

语法：

```mysql
find(<条件>,<列1 : 1，列2 : 2>);
```

> find() 如果只有一个单独的 `{}` 即代表 Where 条件，若有第二个 单独的`{}`  即代表投影列。

示例：

> 只返回 `emp` 集合的 `job` 为 `职员` 的`empno` 和 `ename` 列。

```mysql
> db.emp.find({job : '职员'},{empno : 1,ename : 1});
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4ac"), "empno" : 7369, "ename" : "林冲" }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b6"), "empno" : 7876, "ename" : "李逵" }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b7"), "empno" : 7900, "ename" : "武松" }
{ "_id" : ObjectId("5941f5bfc1bc86928f4de4b9"), "empno" : 7934, "ename" : "鲁智深" }
```

> 由于 `_id` 字段默认显示，可以为 `_id` 字段设 0 ，表示输出结果集时隐藏该列。

#### 隐藏结果列

```mysql
> db.emp.find({job : '职员'},{empno : 1,ename : 1,_id : 0});
{ "empno" : 7369, "ename" : "林冲" }
{ "empno" : 7876, "ename" : "李逵" }
{ "empno" : 7900, "ename" : "武松" }
{ "empno" : 7934, "ename" : "鲁智深" }
```

> 上列语句 等同于 select empno,ename from emp where job = '职员';

0 可以隐藏列，所以若在**输出结果集时想排除某些列**，则可以**对该列设 0** 。

```mysql
> db.emp.find({job : '职员'}, { _id : 0,mgr : 0,hiredate : 0});
{ "empno" : 7369, "ename" : "林冲", "job" : "职员", "sal" : 800, "depno" : 20 }
{ "empno" : 7876, "ename" : "李逵", "job" : "职员", "sal" : 1100, "depno" : 20 }
{ "empno" : 7900, "ename" : "武松", "job" : "职员", "sal" : 950, "depno" : 10 }
{ "empno" : 7934, "ename" : "鲁智深", "job" : "职员", "sal" : 1300, "depno" : 10 }
```

> 输出时隐藏 `_id`、`mgr`、`hiredate` 列。

#### 嵌入字段投影

即指定投影嵌入文档中的特定字段。`xx.xx`。

> 假设集合中文档结构如下：
>
> db.test.insert([
> {
>   dept: '项目组',
>   member : [
>       {   name : 'Alan', job : '项目组长'  },
>       {  name : 'Swith',  job : '测试工程师' },
>       {  name : 'Banam',  job : '系统运维工程师' },
>       { name : 'Jack', job : '视觉体验设计师' }
>   ],
>
> ​	product : { name : '自行车商城' }
>
> }
> ]);

```mysql
> db.test.find( {dept : '项目组'}, { 'product.name' : 0 , _id : 0});
{ "dept" : "项目组", "member" : [ { "name" : "Alan", "job" : "项目组长" }, { "name" : "Swith", "job" : "测试工程师" }, { "name" : "Banam", "job" : "系统运维工程师" }, { "name" : "Jack", "job" : "视觉体验设计师" } ] }
```

注：**数组的索引不能计算入投影列**。

#### 投影数组

MongoDB 中提供了为数组提供了 **`$elemMatch、$slice、$` **三个投影运算符。 `$elemMatch、$slice、$`是**投影数组中某个特定元素的唯一方法**，即**不能直接投影数组索引下的元素**，需要借用`$elemMatch、$slice、$` 这三个投影运算符才可以实现。

##### $slice

- **取值：`1`  表示返回数组的第一个元素。**
- **取值：`-1` 表示返回数组的最后一个元素**。

> 假设 `inventory` 集合文档结构如下：
>
> db.inventory.insertMany( [
> { item: "journal", status: "A", instock: [ { warehouse: "A", qty: 5 },{ warehouse: "B", qty: 6 } ] },
> { item: "notebook", status: "A", instock: [ { warehouse: "C", qty: 5 },{ warehouse: "D", qty: 8 } ] },
> { item: "paper", status: "D", instock: [ { warehouse: "A", qty: 60 } ] },
> { item: "planner", status: "D", instock: [ { warehouse: "A", qty: 40 } ] },
> { item: "postcard", status: "A", instock: [ { warehouse: "B", qty: 15 }, { warehouse: "C", qty: 35 } ] }
> ]);

> 投影最后一个元素

```mysql
# $slice : -1 : 只投影 instock 数组的最后一个元素
> db.inventory.find({ status : 'A' },{_id : 0,item : 1,status : 1,instock : {$slice : -1}});
{ "item" : "journal", "status" : "A", "instock" : [ { "warehouse" : "B", "qty" : 6 } ] }
{ "item" : "notebook", "status" : "A", "instock" : [ { "warehouse" : "D", "qty" : 8 } ] }
{ "item" : "postcard", "status" : "A", "instock" : [ { "warehouse" : "C", "qty" : 35 } ] }
```

> 投影第一个元素

```mysql
# $slice : 1 : 只投影 instock 数组的第一个元素
> db.inventory.find({ status : 'A' },{_id : 0,item : 1,status : 1,instock : {$slice : 1}});
{ "item" : "journal", "status" : "A", "instock" : [ { "warehouse" : "A", "qty" : 5 } ] }
{ "item" : "notebook", "status" : "A", "instock" : [ { "warehouse" : "C", "qty" : 5 } ] }
{ "item" : "postcard", "status" : "A", "instock" : [ { "warehouse" : "B", "qty" : 15 } ] }
```

### 游标 Cursor 

由 `db.<集合名>.find()` 检索数据后，会返回一个游标 Cursor 对象，用于遍历 collection 集合. `find()` 出来的文档列表并作出处理。

当 MongoDB服务端 批量返回查询结果时，**`find()` 操作每批最多返回 16 m字节大小**，`batchSize()` 可以执行较小的限制，但不能执行较大的限制。4

默认情况下，`find()` 和 `aggregate()`  操作的**批处理大小为 101 个文档**，针对结果游标发出的后续 getMore 操作没有默认的批处理大小，因此它只受 16MB 字节大小的限制。

#### 注意事项

1. 当调用 `find()` 函数时，Shell 并不立即查询数据库，而是等真正开始获取结果时才发送查询请求。

2. 游标对象的每个方法几乎都会返回游标对象本身，这样可以方便进行**链式函数的调用**

3. 在 MongoDB Shell 中使用游标输出文档包含两种情况：

   1. 如果不将 `find()` 函数返回的游标赋值给一个局部变量进行保存，在默认情况下，**游标会自动迭代 20 次**。

      - 可以通过在 MongoDB Shell 中输入 **`DBQuery.shellBatchSize = 10`** 来改变每次迭代的次数。

      - ```mysql
        > DBQuery.shellBatchSize = 20;
        20
        ```

   2. 如果将 `find()` 函数返回的游标赋值给一个局部变量，则可以使用游标对象提供的函数进行手动迭代。

4. 使用清空后的游标，进行迭代输出时，显示的内容为空。

#### 生命周期

游标从创建到被销毁的整个过程存在的时间，被称为游标的生命周期，包括游标的创建、使用、销毁三个阶段。当客户端调用 `find()` 函数向服务器发送一个查询请求时，会在服务端创建一个游标，然后就可以使用游标函数来操作查询结果。

以下三种情况会让游标销毁：

+ 客户端保存的游标变量不在作用域内
+ 游标遍历完成后，或者客户端主动发送终止消息 ，即调用 `close()` 方法
+ 在服务端 10 分钟内未对游标进行操作

#### 其他方法

##### .help()

作用：获取游标对象的所有方法帮助。

```mysql
db.<集合名>.find().help();
```

如图：

![](MongoDB-media/游标method.png)

##### .comment(str)

作用：与 `find()` 操作相关联，执行 `find()` 后为该次查询添加一段 `comment` 注释。

以便于日后，在以下三种情况跟踪特定的查询：

- system.profile 文件【用于存储数据库概要信息】
- Query log 组件 【MongoDB 日志组件】
- db.currentOp() 【返回一个包含有正在运行的数据库实例的操作信息】

```mysql
> db.c.find().comment("Find All Document");
```



#### 服务器方法

##### .noCursorTimeout()

作用：默认情况下，服务器将在 10 分钟不活动后或者客户端使用完了光标，则自动关闭光标，若想取消此行为可使用 `noCursorTimeout()` 方法。设置了 `noCursorTimeout` 选项后，必须自己手动 `close()` 来关闭光标。

```mysql
> db.c.find().noCursorTimeout();
```

##### .close()

作用：指示服务端关闭当前游标并释放关联的服务端资源。同时自动关闭没有剩余结果的游标，以及闲置了一段时间且没有调用 `noCursorTimeout()` 方法的游标。

```mysql
db.con.find().close();
```

##### .isClosed()

作用：若服务已关闭游标，则返回 true。

> 注：每次遍历完 MongoDB 服务实例返回的查询结果后，游标都会自动关闭。
>
> **关闭后的游标还可能具有查询剩余结果的文档的权限**，可使用 `isExhausted()` 或 `.hasNext()` 检查是否还有剩余文档。

```mysql
> db.c.find().isClosed();
true
```

##### .addOption(option)

作用：为 `OP_QUERY` 有线协议添加标志，用于更改查询的行为。

> OP_QUERY：查询线程，负责对 MongoDB 服务端发送查询请求及相关处理

- option 参数：该参数负责接收指定常量，作为`OP_QUERY` 的标识符，对之后的查询行为进行约束、修改

  - DBQuery.Option.tailable

    - 设置游标在接收到最后一个数据后不关闭，从而允许继续查询初始结果之后添加的数据

  - DBQuery.Option.slaveOk

    - 设置查询副本从属

  - DBQuery.Option.noTimeout

    - 防止服务器超时，从而空闲游标【会关闭游标】

  - DBQuery.Option.awaitData

    - 与 DBQuery.Option.tailable 一起使用。将游标设置为阻塞并等待一段时间，而不返回任何数据。一旦超时过期，游标将不返回任何数据。

  - DBQuery.Option.exhaust

    - 设置游标一次性查询并返回所有数据，而不是将结果分批次。

      - > 默认情况下，游标每次只查询 20 个文档。

  - DBQuery.Option.partial

    - 设置游标以从针对分片群集的查询中返回部分数据，在分片群集中，某些分片不响应而不是抛出错误。

```mysql
db.c.find().addOption(DBQuery.Option.exhaust);
```

##### .batchSize(size)

作用：指定 MongoDB 实例服务每次查询要返回的 `size` 文档数。

```mysql
> db.c.find().batchSize(10);
```

##### .isExhausted()

作用：若当前游标处于关闭状态或没有剩余的文档对象，则返回 true。

```mysql
> db.c.find().isExhausted();
false
```

> 该游标还有剩余的结果，因为默认游标每次遍历20次，而 c 集合有 22 个文档，还有剩余 2 个文档，即返回 false。

#### 排序/计算方法

##### .sort({...})

作用：对集合的查询结果进行排序，可按照文档对象中单个或某些共有的属性进行排序。

参数 {...} ：在sort参数中指定要排序的字段，并指定属性值 **1 为升序，-1 为降序**。

> 文档默认情况下按照 `_id` 的值大小来字典排序。

```mysql
> db.c.find().sort({age : -1,posts: 1});
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcc9"), "age" : 2131, "posts" : 213 }
{ "_id" : ObjectId("5fc7a8544b4e07fd893efccb"), "age" : 2123, "posts" : 489 }
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcca"), "age" : 213, "posts" : 2131 }
```

> 查询结果按照文档对象的属性 age 降序，posts 升序。
>
> **排序时，MongoDB 将每个文档对象的属性视为列，每列可以有自己的排序方式**。
>
> 若同时指定多个字段的排序，则按照一个字段值相同的同时，其他字段的值排序。

##### .skip([n])

作用：跳过指定个数 n 的文档，返回后面剩余的文档。

```mysql
> db.c.find().skip(1);
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcca"), "age" : 213, "posts" : 2131 }
{ "_id" : ObjectId("5fc7a8544b4e07fd893efccb"), "age" : 2123, "posts" : 489 }
```

> c 集合有三个文档，则跳过第一个，返回后两个文档。

##### .limit([n])

作用：用于限制查询结果的个数。若结果数不够限制个数，则直接返回全部结果。

```mysql
> db.c.find().limit(1);
{ "_id" : ObjectId("5fc7a8544b4e07fd893efcc9"), "age" : 2131, "posts" : 213 }
```

> 只返回 1 个文档，即 第一个。

**区间** ：使用 `skip()` 和 `limit()` 方法组合可以查询在一定区间内的数量的文档。

示例：

```mysql
# 25.查看numbers集合中的第21条到30条数据，区间
db.numbers.find().skip(20).limit(10);
```

> MongoDB 会自动为 skip 与 limit 方法的组合进行合理的排列，就算用户将这两个方法的调用顺序调换了，MongoDB 也会改回来。

##### .size()

作用：返回当前集合的所有文档个数。

```mysql
> db.c.size();
3
```

##### .count()

作用：计算出查询结果个数。该方法的计算结果受 `skip`、`sort` 、`find()` 等的影响。即最后真正查询出的结果个数。

```mysql
# 查询全部
> db.c.find().count();
22

# 过滤查询
> db.c.find({age : 2131,posts:213}).count();
1
```

##### .length()

作用：计算机查询结果个数。内部是返回 `toArray()` 方法的结果个数。

```mysql
> db.dept.find().length();
4

> db.dept.find().length;
function() {
    return this.toArray().length;
}
```

##### .objsLeftInBatch()

作用：返回当前批中剩余的文档数（用完时，将发出新的getMore）

```mysql
> var sor = db.con.find();
> sor.objsLeftInBatch();
0
```



#### 迭代方法

##### .toArray()

作用：将该集合所有的文档装入一个数组输出。

```mysql
> db.myCollection.find().toArray();
# [ { "_id" : ObjectId("5fc7489ae6b575e98a1fa793"), "x" : 1 } ]
```

##### .itcount()

作用：返回当前集合存储的文档个数。

```mysql
> db.con.find().itcount();
10
```

##### .hasNext()

作用：用于检测当前光标是否还有下一个文档可以迭代。返回 true / false

```mysql
> db.con.find().hasNext();
true
```

##### .next()

作用：返回下一个文档，并将光标位置向前移动一个。

```mysql
> db.con.find().next()
{ "_id" : ObjectId("5fc75064e6b575e98a1fa796"), "name" : 1 }
```

##### .forEach(<fuc()>)

作用：迭代每个光标【文档】并传入 `func` 回调函数应用于每个迭代到的文档对象。

- `func(item)` 回调函数：
  - 接收一个 `item `参数表示每次迭代到的文档对象【BSON 类型】

```mysql
> db.con.find().forEach(function (item){ print(item);});
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
[object BSON]
```

##### .pretty()

作用：格式化执行 `find()` 后的输出结果，使得更具有可读性。

> 未格式化前 `find()` 

```mysql
> db.dept.find();
{ "_id" : ObjectId("5941f2bac1bc86928f4de49a"), "deptno" : 10, "dname" : "财务部", "loc" : "北京" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49b"), "deptno" : 20, "dname" : "办公室", "loc" : "上海" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49c"), "deptno" : 30, "dname" : "销售部", "loc" : "广州" }
{ "_id" : ObjectId("5941f2bac1bc86928f4de49d"), "deptno" : 40, "dname" : "运营部", "loc" : "深圳" }
```

> 格式化后 `find().pretty()`

```mysql
> db.dept.find().pretty();
{
        "_id" : ObjectId("5941f2bac1bc86928f4de49a"),
        "deptno" : 10,
        "dname" : "财务部",
        "loc" : "北京"
}
{
        "_id" : ObjectId("5941f2bac1bc86928f4de49b"),
        "deptno" : 20,
        "dname" : "办公室",
        "loc" : "上海"
}
{
        "_id" : ObjectId("5941f2bac1bc86928f4de49c"),
        "deptno" : 30,
        "dname" : "销售部",
        "loc" : "广州"
}
{
        "_id" : ObjectId("5941f2bac1bc86928f4de49d"),
        "deptno" : 40,
        "dname" : "运营部",
        "loc" : "深圳"
}
```

> 以更友好的 Json 格式输出结果。

##### .map(<fun()>)

作用：迭代集合中的文档对象列表，并对迭代到的每个文档对象进行解析处理。

- `fun(item)` 回调函数：
  - 接收一个 `item` 参数，该参数是 `map()` 函数解析到的文档对象。

```mysql
#{ "_id" : ObjectId("5fc75064e6b575e98a1fa796"), "name" : 1 }
#{ "_id" : ObjectId("5fc75295e6b575e98a1fa797"), "name" : 1 }
#...
#{ "_id" : ObjectId("5fc75a40e6b575e98a1fa79e"), "a" : 1 }
#{ "_id" : ObjectId("5fc75a40e6b575e98a1fa79f"), "b" : 2 }

> db.con.find().map(function (item){ return item.name;}) # 迭代 con 集合中的文档对象列表，并返回每个文档的 name 属性
[ 1, 1, 1, 2, 23, 1, 1, 2, undefined, undefined ]
# 最后两个没有 name 属性，则返回 undefined
```

#### 获取游标信息

##### db.serverStatus().metrics.cursor

```mysql
> db.serverStatus().metrics.cursor;
{
        "timedOut" : NumberLong(0),
        "open" : {
                "noTimeout" : NumberLong(0),
                "pinned" : NumberLong(0),
                "total" : NumberLong(0)
        }
}
```

> timedOut : 自上次服务器重启后超时的游标数
>
> open :
>
> ​	noTimeout : 设置了选项 `DBQuery.Option.noTimeout` 的打开游标的数量，以防止一段时间不活动后发生超时
>
> ​	pinned : “固定” 打开的游标数
>
> ​	total : 打开的游标总数

# 文档结构

## $jsonSchema

语法：

```mysql
{ $jsonSchema : <schema>}
```

作用：在文档验证器中使用 `$jsonSchema` 对插入/更新文档操作强制执行指定的架构。

> **schema ：模式/架构。指一个文档的架构组成，schema 规定文档中有多少个字段、字段取什么值，字段的插入顺序等结构。**

**`$jsonSchema`  运算符可以在多种情况下与其他方法组合使用，以匹配指定架构的文档。**

> 注：要想使用 `$jsonSchema`  ，` [featureCompatibilityVersion] ` 【特性兼容性版本】属性必须设置为 "3.6" 或以上。
>
> > ` db.adminCommand( { setFeatureCompatibilityVersion: "3.6" } )`

### schema

语法：

```mysql
{
	$jsonSchema : {
		bsonType : <string>, # 文档 bson 类型
		required : <fields>, # 必填字段
		properties : <document> # 文档字段列表
	}
}
```

#### 属性

##### bsonType

作用：规定该集合 Schema 的数据类型。一般为 `object`。

##### required

作用：规定在插入文档时的必填字段。必须为 `properties`  属性中的预设成员。

语法：

```mysql
required : [<field>,<field>...]
```

##### title

作用：没有什么意义的字段标题属性

语法：

```mysql
title : <string>
```

##### properties

作用：编写集合中的文档字段列表。

语法：

```mysql
properties : {
	<字段名> : {
		bsonType : <string>,
		description : <string>
	}
}
```

###### bsonType

作用：字段类型

--- 当 `bsonType` 为 `int` 时，可以为其规定 `minimum` 最小值 ，`maximum` 最大值

- **minimum**：最小值
- **maximum** ：最大值

示例：

```mysql
year: {
  bsonType: "int",
  minimum: 2017,
  maximum: 3017,
  description: "must be an integer in [ 2017, 3017 ] and is required"
}
```

> 规定 `year` 字段只能输入 `2017 - 3017` 之间的 `int` 值

--- 当 `bsonType` 为 `array` 时，可以为其设定 `maxItems` 、`minItems` 、`uniqueItems` 等属性。

- **maxItems**：数组最大长度
- **minItems**：数组最小长度
- **uniqueItems**：如果为 true，则数组中的每个项都必须唯一。否则，将不执行强制唯一性约束

示例：

```mysql
db.createCollection('StorageArr',{
    validator : {
        $jsonSchema : {
            bsonType : 'object',
            required: ['address'],
            properties : {
                address : {
                    bsonType : 'array', 
                    title : '地址',
                    description : '这个是学生的地址',
                    maxItems : 5, # 该字段的最大数组长度
                    minItems : 1, # 该字段的最小数组长度
                    uniqueItems : true # 规定数组中每个项都必须唯一
                }
            }
        }
    }
})
```

> 规定 `address` 字段插入的数组元素只能有 1 - 5 个，且唯一

###### description

作用：字段描述

###### pattern

作用：检查约束，规定 `string` 字符串字段的**输入范围**，会在插入时验证

语法：

```mysql
pattern : <Regexp>
```

示例：

> pattern : "@mongodb\.com$"

###### enum

作用：检查约束，规定字段只能插入哪些完整值

语法：

```mysql
enum : [<value>,<value>...]
```

示例：

> enum: [ "Unknown", "Incomplete" ]。在插入时只能选 `Unknown`， `Incomplete` 其一



#### 嵌套字段规定

注：以上 `schema` 的属性都可以互相嵌套，以此表示嵌套文档的字段规则。

示例：

```mysql
address: {
  bsonType: "object",
  required: [ "city" ], # address 字段的必填嵌套字段
  properties: { # address 的嵌套字段列表
     street: {
       bsonType: "string",
       description: "must be a string if the field exists"
     },
     city: {
       bsonType: "string",
       "description": "must be a string and is required"
     }
   }
}
```

### CRUD 验证操作

该文档验证器，可以在查询/更新/删除文档时，对集合中某些文档进行匹配验证。

在对某集合查询时，以某种 `Schema` 架构进行匹配集合中的文档

假设文档结构如下：

> db.inventory.insertMany([
>    { item: "journal", qty: NumberInt(25), size: { h: 14, w: 21, uom: "cm" }, instock: true },
>    { item: "notebook", qty: NumberInt(50), size: { h: 8.5, w: 11, uom: "in" }, instock: true },
>    { item: "paper", qty: NumberInt(100), size: { h: 8.5, w: 11, uom: "in" }, instock: 1 },
>    { item: "planner", qty: NumberInt(75), size: { h: 22.85, w: 30, uom: "cm" }, instock: 1 },
>    { item: "postcard", qty: NumberInt(45), size: { h: 10, w: 15.25, uom: "cm" }, instock: true },
>    { item: "apple", qty: NumberInt(45), status: "A", instock: true },
>    { item: "pears", qty: NumberInt(50), status: "A", instock: true }
> ])
>
> 定义 Schema 架构 ，用于匹配查询
>
> > let myschema =  {
> >       required: [ "item", "qty", "instock" ],
> >       properties: {
> >          item: { bsonType: "string" },
> >          qty: { bsonType: "int" },
> >          size: {
> >             bsonType: "object",
> >             required: [ "uom" ],
> >             properties: {
> >                uom: { bsonType: "string" },
> >                h: { bsonType: "double" },
> >                w: { bsonType: "double" }
> >             }
> >           },
> >           instock: { bsonType: "bool" }
> >       }
> >  }

#### 查询验证

示例：

`find()`

```mysql
db.inventory.find( { $jsonSchema: myschema } )
```

管道：

```mysql
db.inventory.aggregate( [ { $match: { $jsonSchema: myschema } } ] )
```

> 执行结果：
>
> { item: "journal", qty: NumberInt(25), size: { h: 14, w: 21, uom: "cm" }, instock: true },
> { item: "notebook", qty: NumberInt(50), size: { h: 8.5, w: 11, uom: "in" }, instock: true },
> { item: "postcard", qty: NumberInt(45), size: { h: 10, w: 15.25, uom: "cm" }, instock: true },
> { item: "apple", qty: NumberInt(45), status: "A", instock: true },
> { item: "pears", qty: NumberInt(50), status: "A", instock: true }
>
> > 由查询结果可以看出，`myschema` 过滤了 `instock` 不为`boolean` 类型值的文档



#### 更新验证

示例：

```mysql
db.inventory.updateMany( { $nor: [ { $jsonSchema: myschema } ] }, { $set: { isValid: false } } )
```

> 对 `inventory` 集合中不匹配该 `myschema` 架构的文档进行更新，将 `isValid` 字段设为 false

#### 删除验证

示例：

```mysql
db.inventory.deleteMany( { $nor: [ { $jsonSchema: myschema } ] } )
```

> 删除 `inventory` 集合中不匹配该 `myschema`  架构的若干文档



# 聚合

聚合查询是将所有文档聚合在一起，统计的查询手段。运用了**聚合变量**、**聚合函数**来完成。

MongoDB 的聚合框架采用**数据处理管道**的概念为模型。文档会进入一个多级管道，该管道将文档转换为聚合结果。

## 聚合管道

MongoDB 聚合管道包括**阶段**。当文档通过管道时，每个阶段都会对其进行转换。流水线管道不需要为每个输入文档都生成一个输出文档。例如：某些阶段可能会生成新文档或过滤掉文档。

**MongoDB 提供了 `db.collection.aggregate()` 方法来表示管道操作，该方法内部传入一个数组，数组中包含若干个聚合表达式，聚合表达式定义了要过滤该 `collection` 集合中文档的转换规则。**

### 管道 (Pipeline)

#### db.collection.aggregate()

作用：**充当管道（Pipeline），通过传入聚合表达式来转换文档，经过聚合表达式的统计、过滤，最终生成一个新文档返回**。

语法：

```mysql
db.collection.aggregate([{<stage> : { <field> : <value>}},{...},...]);
```

> **stage：聚合表达式，用来转换文档。**
>
> **< field> : < value> ：用于查询出要聚合处理的若干文档。**

注：**在管道中，集合有 n 份文档就会迭代 n 次，其中聚合表达式也会相应执行 n 次，管道中的当前文档即指集合中迭代到的文档**。

### 管道框架

在管道框架中，每个聚合表达式是一种 `$` 运算符形式的变量，专门用于在聚合管道中对文档进行聚合处理。

表达式具有文档结构，即使用 `{}` 的形式来定义管道中的转换规则，每个聚合表达式内部也可嵌入其他聚合表达式。

**每个表达式代表一个阶段，多表达式即代表多阶段管道，每个阶段都代表会对管道中的当前文档进行一次聚合操作**。

聚合表达式包含**字段路径[`$xx`]、文字、系统变量、表达式对象和表达式运算符**，也可以嵌套。

#### 字段路径

当想要使用聚合变量对文档中**某个字段进行引用**时，需要对字段采用 **`"$xxx" `** 的格式。

#### 阶段 (stage)

阶段即指**在管道中转换文档的某个过程**，在此过程中主要对文档进行初次处理，例如分组、统计、计数等等针对于整个文档的操作。

语法：

```mysql
db.collection.aggregate([{<stage>},....]);
```

###### 阶段执行顺序

在 `aggregate()` 管道中，若多个阶段，则按照**由上往下**的执行顺序进行传递聚合结果，第一个即为顶层阶段。

```mysql
db.collction.aggregate([
    {<stage1>}, # 顶层阶段     ∨ 
    {<stage2>}, # 第二阶段     ∨ 
    {<stage3>}, # 第三阶段     ∨
    ... 
]);
```

> 顶层阶段经过聚合处理后，将得到的聚合结果文档传递给第二阶段，第二阶段再传递给第三阶段...以此类推。

##### $group

作用：按照文档的**指定字段**索引进行**分组**。该表达式会返回一个新文档，同时需要对返回的新文档的字段进行命名。

**注：分组的索引字段使用 `$xxx` 的格式**。**`$group` 表达式默认规定以每份文档的 `_id` 作为分组字段。**

语法：

```mysql
db.collection.aggregate([
    {
    	$group : {
    		_id : "$<field>",
    		<returnField> : {
    			$<aggreField> : "$<docField>"
    		}
    	}
    }
]);
```

说明：

> **$< field> ：要分组的字段**
>
> **< returnField> ：返回的新文档字段名称。【自定义命名】**
>
> **$< aggreField> ：聚合表达式 【对文档的某个字段进行聚合、统计处理】**
>
> **$< docField>：对每个分组后的文档进行聚合处理的字段**

###### 示例

> 假设文档结构如下：
>
> db.person.insert([
>     {_id : 1,name : 'a',sex : '男',age : 1},
>     {_id : 2,name : 'b',sex : '女',age : 2},
>     {_id : 3,name : 'c',sex : '男',age : 3},
>     {_id : 4,name : 'd',sex : '女',age : 4},
>     {_id : 5,name : 'e',sex : '男',age : 5}
> ]);

> 统计出男、女的总年龄

```mysql
/*
    思路：统计出男、女 -> 按照性别进行分组 $group ，列出男、女性别两条数据
    然后对分组之后的每份文档的 `age` 字段进行 $sum 总和统计，按照 sex 性别字段分别进行统计。
*/

db.person.aggregate([
    {
        $group : {
            _id : '$sex',
            totalAge : {
                $sum : "$age"
            }
    		#返回新文档结果的`总年龄`字段命名为 `totalAge`。
        }
    }
]);

# { "_id" : "男", "totalAge" : 9 }
# { "_id" : "女", "totalAge" : 6 }
```

##### $match

作用：**筛选文档并将指定符合条件的文档传递到下一个管道阶段**。

语法：

```mysql
{
	$match : { <query> }
}
```

###### 注意事项

- `$match` 不接受聚合表达式，相反，应使用 `$expr` 运算符在 `$match` 中包含聚合表达式。

  - > ```mysql
    > { $match : { $expr : { <aggregate expresion> } } }
    > ```

- 将 `$match` 查询设为管道阶段时，`$match` 查询不能使用 `$where` 、`$near`、`$nearSphere` 运算符，或者也可以使用 `$geoner` 阶段而非 `$match` 阶段。 

- 在$match stage中将$geotwithin查询运算符与$center或$centerSphere一起使用。

- 要在 `$match` 阶段中使用 `$text` 运算符，`$match` 阶段必须是管道的第一阶段。视图不支持 `$text` 文本检索。

###### 示例

> 假设文档结构如下：
>
> db.article.insert([
> { "_id" : ObjectId("512bc95fe835e68f199c8686"), "author" : "dave", "score" : 80, "views" : 100 },
> { "_id" : ObjectId("512bc962e835e68f199c8687"), "author" : "dave", "score" : 85, "views" : 521 },
> { "_id" : ObjectId("55f5a192d4bede9ac365b257"), "author" : "ahn", "score" : 60, "views" : 1000 },
> { "_id" : ObjectId("55f5a192d4bede9ac365b258"), "author" : "li", "score" : 55, "views" : 5000 },
> { "_id" : ObjectId("55f5a1d3d4bede9ac365b259"), "author" : "annT", "score" : 60, "views" : 50 },
> { "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"), "author" : "li", "score" : 94, "views" : 999 },
> { "_id" : ObjectId("55f5a1d3d4bede9ac365b25b"), "author" : "ty", "score" : 95, "views" : 1000 }
> ]);

> 在`$match` 阶段中过滤出  `author` 为 `dave` 的若干文档。

```mysql
db.article.aggregate([
    { $match : { author : 'dave'} }
]);
```

> 执行结果：
>
> > ```json
> > { "_id" : ObjectId("512bc95fe835e68f199c8686"), "author" : "dave", "score" : 80, "views" : 100 }
> > { "_id" : ObjectId("512bc962e835e68f199c8687"), "author" : "dave", "score" : 85, "views" : 521 }
> > ```

组合使用：

> 由 `$match` 阶段筛选出 `score` 字段值 在 70 - 90 之间，或 `views` 字段值大于等于 1000 的所有文档。
> 将聚合结果传递给 `$group` 阶段进行聚合统计，统计出 `$match` 阶段的结果文档个数。
>
> > 分析：结果文档个数：意味着不需要对某个字段进行分组来查询文档，即 `_id`  字段为 `null`、
> >
> > 若统计个数的话 ，使用到 `$sum` 运算符，设置为 `1` ，代表计算文档个数总和，若为字段路径 “ $xx”，则表示统计某个字段总和。

```mysql
db.article.aggregate([
    { $match : { $or : [ { score : { $gt : 70, $lt : 90 } }, { views : { $gte : 1000 } } ] }},
    { $group : { _id : null, count : { $sum : 1 } } }
])
```

> 执行结果：【共统计文档 5 个】
>
> > ```json
> > { "_id" : null, "count" : 5 }
> > ```

##### $project

语法：

```mysql
{ $project : { <specification(s)> } }
```

作用：将带有请求字段的文档传递给下一阶段。指定的字段可以是管道中输入文档的现有字段，也可以是新计算出的字段。

**`$project` 接受一个文档，该文档可以投影字段、禁止显示 `_id` 字段、添加新字段、重置现有字段值、排除现有字段等等。**

###### 规范

`specification` 参数具有如下取值，分别对应不同的功能：

###### 投影

```mysql
{ $project : { <field> : <1 || true> } }
```

> **指定 `field` 字段取值 `1 ` or `true` ，代表投影该 `field` 字段显示**

###### 禁止显示

```mysql
{ $project : { <field> : <0 || false> } }
```

> **指定 `field` 字段取值 `0` or`false`，代表禁止输出该字段。**
>
> **默认情况下，`$project` 不会输出当前输入文档中的其他现有字段，除了 `_id` 字段，所以要额外对 `_id` 字段做禁止显示处理。**

示例：

```mysql
db.score.aggregate([{
    $project : {
        _id : 0,
        student : 0,
        extraCredit : 0
    }
}]);
```

> 禁止显示 `_id` 、`student` 、`extraCredit` 字段，输出其余字段。

###### 添加/重置字段

```mysql
{ $project : <expression> }
```

> 通过为当前文档设定不同的管道表达式 `expression` 来为该文档添加新字段 、重置字段值等等操作。
>
> MongoDB 添加了变量 REMOVE，若表达式的计算结果为 `$$REMOVE` ，则排除该字段输出。

###### 指定输出文档

```mysql
{ $project : { <newField> : <value> } } 
```

`$project` 可以通过设置新字段 `newField` 作为输出文档的临时字段存在。

>  相当于 `$addFields`



##### $addFields

语法：

```mysql
{ $addFields : { <newField> : <aggregate expression> } }
```

作用：

- 在使用管道对文档操作时，**可向原文档中添加临时新字段 `newField` 以表示某种额外的输出结果**
  - 新字段 `newField` 的值可以是基本值也可以是聚合表达式的统计结果值
    - 添加的临时新字段仅针对输出结果而言，不会真实记录到原文档的字段结构中

------

###### 输出结果

包含所有现有字段 + 新添加字段 的 文档。

注：**如果 `newField` 新字段名与现有字段名相同，则` $addFields` 将用 `newField`的聚合表达式值 覆盖现有字段的原有值。**

------

###### 注意事项

- 可以在管道 `aggragate()` 中同时使用多个 `$addFields` 来添加多个新字段
- 要向嵌入文档添加新字段，需使用 `.` 点表示法来指定嵌入对象
- 要向数组字段添加新元素，需要与 `$concatarray` 运算符一起使用

> **MongoDB 新增了一个 `$set` 聚合表达式，与其作用一致。**

------

###### 示例

指定添加新字段输出：

> 通过 `$addFields` 对某个输出的文档添加新字段表示额外的输出结果

> 假设文档结构如下：
>
> db.score.insert([
>     { _id: 1, student: "Maya", homework: [ 10, 5, 10 ], quiz: [ 10, 8 ], extraCredit: 0 },
>     { _id: 2, student: "Ryan", homework: [ 5, 6, 5 ], quiz: [ 8, 8 ], extraCredit: 8 }
> ]);

> 输出该文档时，为其添加以下新字段：
>
> > totalHomeWork ：表示 `homework` 数组元素值的总和
> > totalQuiz : 表示 `quiz` 数组元素值的总和
> > totalScore ：表示 `homework` 、`quiz`、`extraCredit` 字段的值总和

```mysql
db.score.aggregate( [
   {
     $addFields: {
       totalHomework: { $sum: "$homework" },
       totalQuiz: { $sum: "$quiz" }
     }
   },
   {
     $addFields: { 
    	totalScore: { 
    		$add: [ "$totalHomework", "$totalQuiz", "$extraCredit" ] 
     	} 
     }
   }
] );

# 注：之所以使用两个 `$addFields` 阶段是因为第二个 `$addFields` 阶段的 `totalScore` 新字段引用了第一个 `$addFields` 阶段的 `totalHomeWork` 和 `totalQuiz` 新字段做聚合统计，所以要等第一个 `$addFields` 阶段统计完毕后将含有这两个新字段的统计结果传递给第二个阶段才能进行引用，否则报错。
```

> 执行结果：
>
> > {   "\_id" : 1.0,  "student" : "Maya",   "homework" : [ 10.0,  5.0,  10.0  ],  "quiz" : [ 10.0,  8.0],  "extraCredit" : 0.0,    "totalHomework" : 25.0,  "totalQuiz" : 18.0,  "totalScore" : 43.0 },
> > {  "_id" : 2.0,  "student" : "Ryan",  "homework" : [ 5.0,  6.0,  5.0 ],  "quiz" : [ 8.0,  8.0],  "extraCredit" : 8.0, "totalHomework" : 16.0 ,"totalQuiz" : 16.0, "totalScore" : 40.0 }

向嵌套字段添加新字段：

> 使用 `.` 表示法引用嵌套字段，并向其插入新字段输出。

> 假设文档结构如下：
>
> db.cars.insert([
>     { _id: 1, type: "car", specs: { doors: 4, wheels: 4 } },
>     { _id: 2, type: "motorcycle", specs: { doors: 0, wheels: 2 } },
>     { _id: 3, type: "jet ski" }
> ]);

> - 将 `_id` 字段的值替换为 `type` 字段的原有值。
> - 向 `specs` 字段插入一个新字段 `fuel_type` 并取值 `unleaded`。
> - 覆盖 `type` 字段的值为 `casss`

```mysql
db.cars.aggregate([
    {
        $addFields : {
    		_id : "$type",
            "specs.fuel_type" : "unleaded",
            "type" : "casss"
        }
    }
]);
```

> 执行结果：
>
> > {  "\_id" : "car",  "type" : "casss",  "specs" : {"doors" : 4.0,  "wheels" : 4.0, "fuel_type" : "unleaded"}},
> > {  "\_id" : "motorcycle",  "type" : "casss", "specs" : {"doors" : 0.0, "wheels" : 2.0, "fuel_type" : "unleaded"}},
> > { "_id" : "jet ski",  "type" : "casss", "specs" : {"fuel_type" : "unleaded"}}

##### $count

语法：

```mysql
{ $count : <string> }
```

作用：将文档传递给下一阶段，`$count` 可统计当前阶段的文档剩余个数。

`string` 参数：用于表示 `$count` 统计文档个数值的临时字段

###### 示例

> 假设文档结构如下：
> db.scores.insert([
>     { "\_id" : 1, "subject" : "History", "score" : 88 },
>     { "\_id" : 2, "subject" : "History", "score" : 92 },
>     { "\_id" : 3, "subject" : "History", "score" : 97 },
>     { "\_id" : 4, "subject" : "History", "score" : 71 },
>     { "\_id" : 5, "subject" : "History", "score" : 79 },
>     { "_id" : 6, "subject" : "History", "score" : 83 }
> ]);

> 筛选出 `score` 字段值大于 80 的若干文档，传递给 `$count` 阶段统计出剩余文档个数，使用 `count` 为输出字段命名。

```mysql
db.scores.aggregate([
    {
        $match : {
            score : { $gt : 80 }
        }
    },
    {
        $count : "count"
    }
]);
```

> 执行结果：
>
> { "count" : NumberInt(4) }

##### $sort

语法：

```mysql
{ $sort : { <field> : <sort order>,... } }
```

作用：**对所有输入文档进行排序，指定文档中要排序的字段 `field`，并为其取值 `sort order` 表示进行升/降序排列**。

最终将排序结果返回给管道，可将结果文档传递给下一个阶段。

>  若对多个字段进行排序，则从左到右计算，**文档会先按 `field1`  排序，然后 `field1` 值相同的文档按 `field2 ` 进一步排序**。

`sort order` ：

- **1 ： 正序**
- **-1 ：降序**

> 排序使用字典排序，数字从大到小，英文从 a- z。

###### 排序稳定性

一般情况下，排序是稳定的，除非在具有重复值的多个字段上排序：

- 稳定排序是指每次执行排序都返回相同排序的顺序
- 不稳定排序是指执行多次排序都可能会返回不同排序的顺序

要保证稳定的排序，则在每次排序查询操作返回的文档都至少包含一个具有唯一性约束的字段，例如 `_id` 。

###### 示例

> 假设文档结构如下：
>
> db.restaurants.insertMany( [
>    { "\_id" : 1, "name" : "Central Park Cafe", "borough" : "Manhattan"},
>    { "\_id" : 2, "name" : "Rock A Feller Bar and Grill", "borough" : "Queens"},
>    { "\_id" : 3, "name" : "Empire State Pub", "borough" : "Brooklyn"},
>    { "\_id" : 4, "name" : "Stan's Pizzaria", "borough" : "Manhattan"},
>    { "_id" : 5, "name" : "Jane's Deli", "borough" : "Brooklyn"},
> ] );

> 按照 `borough` 字段正序排序，为保证排序稳定性，为每份排序操作带上一个 `_id`  唯一性字段。

```mysql
db.restaurants.aggregate([{ $sort : { "borough" : 1 ,_id : 1 } }]);
```

> 执行结果：
>
> { "\_id" : 3.0, "name" : "Empire State Pub", "borough" : "Brooklyn"}
> { "\_id" : 5.0, "name" : "Jane's Deli", "borough" : "Brooklyn"}
> { "\_id" : 1.0, "name" : "Central Park Cafe", "borough" : "Manhattan"}
> {  "\_id" : 4.0, "name" : "Stan's Pizzaria", "borough" : "Manhattan"}
> { "_id" : 2.0, "name" : "Rock A Feller Bar and Grill", "borough" : "Queens"}

##### $limit

语法：

```mysql
{ $limit : <integer> }
```

作用：限制管道中传递到下一个阶段的文档数量

示例：

> 假设文档结构如下：
>
> {  "\_id" : ObjectId("512bc95fe835e68f199c8686"),  "author" : "dave",  "score" : 80.0,  "views" : 100.0}
> { "\_id" : ObjectId("512bc962e835e68f199c8687"),  "author" : "dave",  "score" : 85.0,  "views" : 521.0}
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b257"),  "author" : "ahn",  "score" : 60.0,  "views" : 1000.0}
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b258"),  "author" : "li",  "score" : 55.0,  "views" : 5000.0}
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b259"),  "author" : "annT",  "score" : 60.0,  "views" : 50.0}
> {  "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"),  "author" : "li",  "score" : 94.0,  "views" : 999.0 }
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b25b"),  "author" : "ty",  "score" : 95.0,  "views" : 1000.0}

> 对文档按照 `score` 字段进行正序排序，之后只输出排序后前 5  个文档
>
> > 在使用排序 `$sort` 与限制输出 `$limit` 时，首先要保证 `$sort` 排序阶段的稳定性，即排序时包含一个 `_id` 字段

```mysql
db.article.aggregate([
    { $sort : {score : 1 , _id :1}}, # 先排序
    { $limit : 5 } # 然后只输出结果文档集中前 5 个文档
]);
```

> 执行结果：
>
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b258"),  "author" : "li",  "score" : 55.0,  "views" : 5000.0}
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b257"),  "author" : "ahn",  "score" : 60.0,  "views" : 1000.0}
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b259"),  "author" : "annT",  "score" : 60.0,  "views" : 50.0}
> {  "\_id" : ObjectId("512bc95fe835e68f199c8686"),  "author" : "dave",  "score" : 80.0,  "views" : 100.0}
> { "\_id" : ObjectId("512bc962e835e68f199c8687"),  "author" : "dave",  "score" : 85.0,  "views" : 521.0}

##### $skip

语法：

```mysql
{ $skip : <integer> }
```

作用：跳过当前阶段中指定数量 `integer` 的文档，并将剩余文档传递到管道中的下一阶段。

示例：

> 假设文档结构如下：
>
> {  "\_id" : ObjectId("512bc95fe835e68f199c8686"),  "author" : "dave",  "score" : 80.0,  "views" : 100.0}
> { "\_id" : ObjectId("512bc962e835e68f199c8687"),  "author" : "dave",  "score" : 85.0,  "views" : 521.0}
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b257"),  "author" : "ahn",  "score" : 60.0,  "views" : 1000.0}
> {  "\_id" : ObjectId("55f5a192d4bede9ac365b258"),  "author" : "li",  "score" : 55.0,  "views" : 5000.0}
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b259"),  "author" : "annT",  "score" : 60.0,  "views" : 50.0}
> {  "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"),  "author" : "li",  "score" : 94.0,  "views" : 999.0 }
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b25b"),  "author" : "ty",  "score" : 95.0,  "views" : 1000.0}

> 对文档按照 `score` 字段进行正序排序，之后跳过文档顺序的前 5 个文档，输出剩余文档给下一个阶段
>
> > 在使用排序 `$sort` 与跳过文档输出 `$skip`时，首先要保证 `$sort` 排序阶段的稳定性，即排序时包含一个 `_id` 字段

```mysql
db.article.aggregate([
    { $sort : {score : 1 , _id :1}}, # 先排序
    { $skip : 5 } # 然后对排序结果文档集中，跳过前 5 个文档，只输出剩余文档
]);
```

> 执行结果：
>
> {  "_id" : ObjectId("55f5a1d3d4bede9ac365b25a"),  "author" : "li",  "score" : 94.0,  "views" : 999.0 }
> {  "\_id" : ObjectId("55f5a1d3d4bede9ac365b25b"),  "author" : "ty",  "score" : 95.0,  "views" : 1000.0}

##### $unwind

语法：

```mysql
{ $unwind : <array field> }
```

作用：**解构当前输入文档的指定数组字段 `array field`，并依次遍历出来**。

示例：

> 假设文档结构如下：
>
> db.inven.insertOne({ name : 'huang',size : ['S','M','L','XL']});

```mysql
db.inven.aggregate([{
    $unwind : "$size"
}]);
```

> 执行结果：
>
> db.inven.insertOne({ name : 'huang',size : 'S'});
> db.inven.insertOne({ name : 'huang',size : 'M'});
> db.inven.insertOne({ name : 'huang',size : 'L'});
> db.inven.insertOne({ name : 'huang',size : 'XL'});



### 聚合变量

聚合变量包含一定的 BSON 类型的数据，通过调用变量可获取该值。

变量分为系统变量和用户变量：

#### 系统变量

MongoDB 提供了一系列聚合系统变量供表达式使用。

**在变量名前加 `$$` 表示引用定义的变量。**

变量也可以看做是一个对象，若聚合变量引用了一个对象，则使用 `.` 表达式来完成引用 `$$< variable>.< field>`。

##### NOW

作用：获取当前时间。

管道中使用：

```mysql
db.Storage.aggregate([{
    $addFields : {
        nowTime : "$$NOW" # 引用 NOW 系统变量，输出 当前时间
    }
}]);
```

更新时使用：

```mysql
db.person.update({ name : 'a' },[{ $set : { size : 2, now : '$$NOW'} }]);
```

> {  "_id" : 1.0,  "name" : "a",  "size" : 2.0,  "now" : ISODate("2020-12-23T05:45:11.294+0000")}
>
> 注意：**更新时使用 `$$NOW` 变量，第二个参数即更新的内容要  作为数组`[]`传入。**

##### ROOT

作用：引用当前在管道中处理的顶层文档。

**aggregate 会迭代每份文档，当迭代到一个文档时，ROOT 变量会指向该文档，用户可引用 ROOT 变量直接使用当前文档**。

```mysql
db.person.aggregate([
    {
        $addFields : {
            _id : '$id',
            date : "$$ROOT" # 引用ROOT 变量，输出当前文档。
        }
    }
]);
```

> 执行结果：
>
> { 
>     "name" : "a", 
>     "sex" : "女", 
>     "date" : {
>         "_id" : 1.0, 
>         "name" : "a", 
>         "sex" : "女"
>     }
> }

#### 用户变量

用户变量即指**在 `aggregate()`  阶段处理过程中，使用某些表达式可以为集合中的文档定义变量表示引用某个文档/字段**。

同理，用户变量也使用 `$$` 来引用。

### 聚合表达式

#### 算术表达式

##### $add

作用：**将多个字段的值加在一起并返回，若其中一个值参为 日期，则将其他参数视为毫秒进行计算**。

```mysql
{ $add : [<expression1>,<expression2>,...] }
```

>假设文档结构如下：
>
>db.inven.insertMany([
>   { name : 'a', width : 100,height : 450 },
>    { name : 'b', width : 70,height : 50 },
>    { name : 'c', width : 50,height : 10 }
>]);

```mysql
db.inven.aggregate([{
    $project : {
        _id : 0,
        sum : {
            $add : ["$width","$height"]
        }
    }
}])
```

> 执行结果：
> {  "sum" : 550.0}
> { "sum" : 120.0}
> { "sum" : 60.0}

##### $subtract

语法：

```mysql
{ $subtract : [<expression1>,<expression2>] }
```

作用：**返回 `expression1`  减去 `expression2`  的差值**。

- 若两个参数是数字，则返回它们之间的差值
- 若两个参数是日期，则返回它们之间的时间戳差值，以 `ms` 毫秒为单位
- 若一个数字、一个日期，则日期减去数字，返回结果日期。【日期必须是第一个参数】

示例：

> 假设文档结构如下：
>
> { "ename" : "林冲", "mgr" : 7902, "sal" : 1200, "depno" : 20 }
> { "ename" : "孙二娘", "mgr" : 7698, "sal" : 1600, "comm" : 300, "depno" : 30 }
> { "ename" : "扈三娘", "mgr" : 7698, "sal" : 1250, "comm" : 500, "depno" : 30 }
> { "ename" : "卢俊义", "mgr" : 7839, "sal" : 2975, "depno" : 20 }
> { "ename" : "潘金莲", "mgr" : 7698, "sal" : 1250, "comm" : 1400, "depno" : 30 }
> { "ename" : "西门庆", "mgr" : 7839, "sal" : 2850, "depno" : 30 }
> { "ename" : "柴进", "mgr" : 7839, "sal" : 2450, "depno" : 10 }
> { "ename" : "公孙胜", "mgr" : 7566, "sal" : 3000, "depno" : 20 }
> { "ename" : "宋江", "sal" : 5000, "depno" : 10 }
> { "ename" : "阎婆惜", "mgr" : 7698, "sal" : 1500, "comm" : 0, "depno" : 30 }
> { "ename" : "李逵", "mgr" : 7902, "sal" : 1100, "depno" : 20 }
> { "ename" : "武松", "mgr" : 7782, "sal" : 1350, "depno" : 10 }
> { "ename" : "吴用", "mgr" : 7566, "sal" : 3000, "depno" : 20 }
> { "ename" : "鲁智深", "mgr" : 7782, "sal" : 1300, "depno" : 10 }

> 要求获得 `mgr` 工资字段值 减去 `sal` 奖金字段值 的结果，并只返回前 5 个文档。

```mysql
db.emp.aggregate([{
    $project : {
        total : {
            $subtract : [ "$mgr","$sal" ]
        }
    }
},{
        $limit : 5
}]);
```

> 执行结果：
>
> { "_id" : ObjectId("5941f5bfc1bc86928f4de4ac"), "total" : 6702 }
> { "_id" : ObjectId("5941f5bfc1bc86928f4de4ad"), "total" : 6098 }
> { "_id" : ObjectId("5941f5bfc1bc86928f4de4ae"), "total" : 6448 }
> { "_id" : ObjectId("5941f5bfc1bc86928f4de4af"), "total" : 4864 }
> { "_id" : ObjectId("5941f5bfc1bc86928f4de4b0"), "total" : 6448 }

##### $multiply

语法：

```mysql
{ $multiply : [ <expression1>, <expression2>,... ] }
```

作用：**将数字相乘并返回结果**。参数 `expression` 可以是任意类型的表达式，只要最后计算结果为数字即可。

示例：

> 假设文档结构如下：
>
> db.multi.insert([
>     { a : 2, b : 3 },
>     { a : 57, b : 21 },
>     { a : 7, b : 313 },
> ]);

> 得出 `a*b` 的结果

```mysql
db.multi.aggregate([
    { $project : {
        mulSum : {
            $multiply : ["$a","$b"]
        }
    } }
]);
```

> 执行结果：
>
> {"mulSum" : 6.0},
> {"mulSum" : 1197.0},
> {"mulSum" : 2191.0}

##### $divide

语法：

```mysql
{ $divide : [ <expression1>, <expression2>] }
```

作用：**将第一个数字除以第二个数字并返回结果**。参数 `expression` 可以是任意类型的表达式，只要最后计算结果为数字即可。

示例：

> 假设文档结构如下：
>
> db.multi.insert([
>     { a : 2, b : 3 },
>     { a : 57, b : 21 },
>     { a : 7, b : 313 },
> ]);

> 得出 `a / b` 的结果，并向上取整

```mysql
db.multi.aggregate([{ 
    $project : {
        mulSum : {
            $ceil : {$divide : ["$a","$b"]}
        }
    } 
}]);
```

> 执行结果：
>
> {"mulSum" : 1.0},
> {"mulSum" : 3.0},
> {"mulSum" : 1.0}

##### $abs

作用：返回数字的绝对值。

```mysql
{ $abs : <field | integer> }
```

示例：

> 假设文档结构如下：
>
> db.inven.insertMany([
>    { name : 'a', width : 100,height : 450 },
>     { name : 'b', width : 70,height : 50 },
>     { name : 'c', width : 50,height : 10 }
> ]);

> 计算出， `width` 字段 减去 `height` 字段所得差值的绝对值

```mysql
db.inven.aggregate([{
    $project : {
        _id : 0, # 禁止显示 _id 字段
        difValue : {
            $subtract : ["$width","$height"]
        },
        abs : {
            $abs : {
                $subtract : ["$width","$height"]
            }
        }
    }
}]);
```

> 执行结果：
>
> { "difValue" : -350.0, "abs" : 350.0}
> { "difValue" : 20.0,  "abs" : 20.0}
> { "difValue" : 40.0, "abs" : 40.0}

##### $ceil

作用：返回大于或等于数字的最小整数。即**向上取整**。

```mysql
{ $ceil : <integer> }
```

示例：

```mysql
{ $ceil: 1 }	# 1
{ $ceil: 7.80 }	# 8
{ $ceil: -2.8 }	# -2
```

##### $floor

作用：返回小于或等于数字的最大整数。即**向下取整**。

```mysql
{ $floor : <integer> }
```

示例：

```mysql
{ $floor: 1 }	# 1
{ $floor: 7.80 }	# 7
{ $floor: -2.8 }	# -3
```

##### $sqrt

语法：

```mysql
{ $sqrt : <number> }
```

作用：计算正数 `number` 的平方根并返回结果，`number` 不可为负数。

示例：

```mysql
db.multi.aggregate([{
    $project : {
        sqrt : {
            $sqrt : 9 # 计算 9 的平方根
        }
    }
}]);

#结果 : 3
```

##### $trunc

语法：

```mysql
{ $trunc : <decimal integer> }
```

作用：**将浮点数截断为整数**。

示例：

```mysql
db.deliveries.aggregate([{
    $project : {
        _id : 0,
        Integer : {
            $trunc : 16.8
        }
    }
}])
```

> 执行结果：
> {  "Integer" : 16.0 }

#### 数组表达式

##### $arrayElemAt

语法：

```mysql
{ $arrayElemAt : [ <array> , <index> ] }
```

作用：返回**指定数组 `array` 索引处 `index` 的元素**。

参数：

- `array` ：数组
- `index` ：数字，数组中指定索引处。
  - 若 `index` 为**正数**，则从 `array` 数组开始处开始检索
  - 若 `index` 为**负数**，则从 `array` 数组**结尾处**开始检索
  - 若 `index` **超出数组范围**，则**不返回**任何结果

示例：

> 假设文档结构如下：
>
> db.array.insert([
>     { name : ['Jack','Swith','ALan','Kalary','Bao'] }
> ]);

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        first : { $arrayElemAt : ["$name",2] }, # 从 0 开始检索，第 2 个元素
        last : { $arrayElemAt : ["$name",-2] }, # 从 数组末尾开始检索，倒数第 2 个元素
        none : { $arrayElemAt : ["$name",6] } # 超过数组范围，不返回任何结果
    }
}]);
```

> 执行结果：
> {   "first" : "ALan", "last" : "Kalary"}

##### $arrayToObject

作用：将具有键值对元素的数组转换为 JSON 文档。

语法：

语法：

```mysql
{ $arrayToObject : <expression> }
```

要转换的数组必须是以下两种形式之一：

- ```mysql
  [ [<key> , <value>],... ]
  ```

二维数组，内部数组必须是由两个元素组成的一维数组，**第一个元素是字段名，第二个元素是字段值**。

- ```mysql
  [ { "k" : <key>, "v" : <value> },... ]
  ```

一维数组，其中**包含有 `k` 、`v` 属性分别表示 ` 字段名` 、`字段值` 的 JSON 文档对象**。

注：若数组中有重复的 `key ` 键，则最后一个转换的覆盖前面的 `key`。

###### 示例

> 假设文档结构如下：
> db.array.insert([
>     { "_id" : 1, "item" : "ABC1",  dimensions: [ { "k": "l", "v": 25} , { "k": "w", "v": 10 }, { "k": "uom", "v": "cm" } ] },
>     { "_id" : 2, "item" : "ABC2",  dimensions: [ [ "l", 50 ], [ "w",  25 ], [ "uom", "cm" ] ] },
>     { "_id" : 3, "item" : "ABC3",  dimensions: [ [ "l", 25 ], [ "l",  "cm" ], [ "l", 50 ] ] }
> ]);

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        dimension : {
            $arrayToObject : "$dimensions"
        }
    }
}])
```

> 执行结果：
> {   "dimension" : {  "l" : 25.0,  "w" : 10.0,   "uom" : "cm" }}
> {   "dimension" : { "l" : 50.0,   "w" : 25.0,  "uom" : "cm" }}
> {  "dimension" : {  "l" : 50.0 }}

##### $objectToArray

语法：

```mysql
{ $objectToArray : <object> }
```

作用：**将文档 `object` 转换为数组**。转换后的数组中每一个元素都是包含有 `k` 、`v` 字段的文档。

- `K` ：原文档的字段名
- `V`：原文档的字段值

注：**`objectToArray` 只适用于顶层文档，若传入的  `object` 是嵌套文档，则不会递归地应用于嵌入的文档字段。**

示例：

> 假设文档结构如下：
> db.array.insert([
>     { name : 'Jack', dept : '财务部' },
>     { name : 'Swith', dept : '销售部' }
> ]);

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        Array : {
            $objectToArray : "$items"
        }
    }
}])
```

> 执行结果：
> {  "Array" : [ { "k" : "name",  "v" : "Jack" },  { "k" : "dept",  "v" : "财务部" } ] }
> {  "Array" : [ { "k" : "name",  "v" : "Swith" },  { "k" : "dept",  "v" : "销售部" } ]}

##### $concatArrays

语法：

```mysql
{ $concatArrays : [<array1> , <array2>,....] }
```

作用：合并传入的数组并返回。

>  若传入的参数为 null，则 `$concatArrays` 也返回 null

示例：

> 假设文档结构如下：
> db.array.insert([
>     { item : ["香蕉","苹果"],instock : ["菠萝","西瓜"] },
>     { item : ["",["西红柿"]],instock : ["橘子","桔子"] }
> ]);

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        array : {
            $concatArrays : ["$item","$instock"]
        }
    }
}]);
```

> 执行结果：
> { "array" : ["香蕉", "苹果", "菠萝", "西瓜" ]}
> { "array" : [ "",   [ "西红柿" ],  "橘子",  "桔子" ]}

##### $filter

语法：

```mysql
{ $filter : input : <array> , as : <string> , cond : <expression> }
```

作用：根据传入的条件 `expression`  筛选符合条件的数组元素。

参数：

- `input` ： 数组
- `as` ：代表输入数组 `input` 的命名引用，用于 `cond` 中引用该数组。若不指定命名，则默认为 `this`。
- `cond` ：设定筛选条件，匹配符合条件的数组元素会进行输出。

> **filter： input 		 >>>>					     as  							>>> 					cond**
>
> ​			**输入数组 >> [迭代] >> 迭代到的单个数组子集命名 >> [引用] >> 筛选子集中的元素**

示例：

> 假设文档结构如下：
> db.array.insert([
>     {_id : 1, items : [{price : 200},{price : 70},{price : 20}]},
>     {_id : 2, items : [{price : 2100},{price : 20},{price : 20}]},
>     {_id : 3, items : [{price : 160},{price : 50},{price : 750}]}
> ]);

> 筛选出 `price` 字段值 >= 100 的数组元素

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        items : {
            $filter : {
                input : "$items", # 向管道中 输入数组
                as : "item", # 迭代到的当前数组元素，以 item 命名引用
                cond : { $gte : ["$$item.price", 100] } # 对当前数组元素进行条件筛选，以 `$$item` 作为数组元素引用
            }
        }
    }
}]);
```

##### $first

语法：

```mysql
{ $first : <array> }
```

作用：返回数组中第一个元素。

注意：

- 若数组非空，则返回数组中的第一个元素
- 若数组为空数组 []，则不返回任何值
- 若数组为 null，则返回 null

示例：

> 假设文档结构如下：
> {  "items" : [ 1.0,  2.0,  3.0,  54.0,  5.0 ]}

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        firstElem : { $first : "$items" }
    }
}])
```

> 执行结果：
> { "firstElem" : 1.0 }

##### $last

语法：

```mysql
{ $last : <array> }
```

作用：返回数组中最后一个元素。

示例：

> 假设文档结构如下：
> {  "items" : [ 1.0,  2.0,  3.0,  54.0,  5.0 ]}

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        lastElem : { $last : "$items" }
    }
}])
```

> 执行结果：
> {"lastElem" : 5.0}

##### $in

语法：

```mysql
{ $in : [ <expression>, <array> ] }
```

作用：返回一个布尔值，判断指定值 `expression` 是否在 `array` 数组中。

注：与 `$in` 查询运算符不同， `$in`  聚合数组运算符不支持 `expression`  表达式包含正则表达式。

示例：

> 假设文档结构如下：
>
> "items" : [ 1.0, 2.0,  3.0,  54.0,  5.0 ]

```mysql
db.array.aggregate([{
    $project : {
        containsElem : {
            $in : [1,"$items"] # 判断值 1 是否在 `items` 数组中
        }
    }
}]);
```

> 执行结果：
>
> { "containsElem" : true }

##### $isArray

语法：

```mysql
{ $isArray : <expression> }
```

作用：返回一个布尔值，判断传入的 `expression` 是否是一个数组。

示例：

> 假设文档结构如下：
> {  "items" : [ 1.0,  2.0,  3.0,  54.0,  5.0 ]}

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        isArray : {
            $isArray : "$items" # 判断 items 是否是一个数组
        }
    }
}])
```

> 执行结果：
> { "isArray" : true }

##### $indexOfArray

语法：

```mysql
{ $indexOfArray : [<array>, <search expression>, <start>, <end> ] }
```

作用：在数组`array` 中搜索匹配项 `search expression` ，并返回第一次出现在该数组中的索引， 若未匹配到，则返回 -1。

注：可指定数组起始位置 `start`  ~ `end` 的索引检索范围。

> 若 `array` 为 null，则返回 null
>
> 若未指定 `end` 结束检索位置，则以 `array` 数组末尾处为标准

示例：

> 假设文档结构如下：
> db.array.insert([
>     {items : [1,3,'Jack',true,5668,"Swith"]}
> ])

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        findElem : {
            $indexOfArray : ["$items","Jack",0,5]
             				# 从 0 - 5 的范围检索 `Jack` 字符串在 `items` 数组中的位置
        }
    }
}])
```

> 执行结果：
> {  "findElem" : NumberInt(2) }

##### $map

语法：

```mysql
{ $map : { input : <array>, as : <string> , in : <expression> } }
```

作用：迭代传入的 `array` 数组，引用数组中每个指定的项 `as`  做出应用处理，最终返回一个结果数组。

参数：

- `input` ：传入数组
- `as` ：表示输入数组中每个元素项的变量名称，用于 `in` 中引用并处理该数组项，若未指定，则变量名称默认为 `this` 。
- `in`：应用于每个输入数组项的表达式，该数组项为 `as` 指向。

示例：

> 假设文档结构如下：
> db.deliveries.insertMany([
>   { "_id" : 1, "city" : "Bakersfield", "distances" : [ 34.57, 81.96, 44.24 ] },
>   { "_id" : 2, "city" : "Barstow", "distances" : [ 73.28, 9.67, 124.36 ] },
>   { "_id" : 3, "city" : "San Bernadino", "distances" : [ 16.04, 3.25, 6.82 ] }
> ])

> 将 `distances` 数组中的所有数组元素值转为整数

```mysql
db.deliveries.aggregate([{
    $project : {
        _id : 0,
        resultArray : {
            $map : {
                input : "$distances",
                as : "this",
                in : { $trunc : "$$this" }
            }
        }
    }
}])
```

> 执行结果：
> {  "resultArray" : [ 34.0, 81.0, 44.0 ]}
> { "resultArray" : [ 73.0,  9.0,  124.0 ] }
> {  "resultArray" : [ 16.0,  3.0,  6.0 ]}

##### $range

语法：

```mysql
{ $range : [ <start> , <end> , <step> ] }
```

作用：生成一个数字序列，传入序列 `start` 起始位置，`end`  结束位置，并可选择每次生成时跳过 `step`  段，默认为 1 。

示例：

```mysql
db.deliveries.aggregate([{
    $project : {
        _id : 0,
        rangeValue : {
            $range : [0,20,2]
        }
    }
}])
```

> 执行结果：
> { rangeValue : [2,4,6,8,10,12,14,16,18] }

##### $reverseArray

语法：

```mysql
{ $reverseArray : <array> }
```

作用：返回颠倒顺序的数组。

注：如果传入数组 `array` 包含子数组，则只对顶层数组应用， `$reverseArray` 不会应用于子数组的内容。

示例：

>  假设文档结构如下：
> db.array.insert([
>     { "_id" : 1, "name" : "dave123", "favorites" : [ "chocolate", "cake", "butter", "apples" ] },
>     { "_id" : 2, "name" : "li", "favorites" : [ "apples", "pudding", "pie" ] },
>     { "_id" : 3, "name" : "ahn", "favorites" : [ ] },
>     { "_id" : 4, "name" : "ty" }
> ])

```mysql
db.array.aggregate([
   {
     $project:
      {
         name: 1,
         reverseFavorites: { $reverseArray: "$favorites" }
      }
   }
])
```

> 执行结果：
>
> { "\_id" : 1, "name" : "dave123", "reverseFavorites" : [ "apples", "butter", "cake", "chocolate" ] }
> { "\_id" : 2, "name" : "li", "reverseFavorites" : [ "pie", "pudding", "apples" ] }
> { "\_id" : 3, "name" : "ahn", "reverseFavorites" : [ ] }
> { "_id" : 4, "name" : "ty", "reverseFavorites" : null }

##### $size

语法：

```mysql
{ $size : <array> }
```

作用：返回传入数组 `array` 的大小。

示例：

> 假设文档结构如下：
> db.array.insert([
>     { "_id" : 1, "item" : "ABC1", "description" : "product 1", colors: [ "blue", "black", "red" ] },
>     { "_id" : 2, "item" : "ABC2", "description" : "product 2", colors: [ "purple" ] },
>     { "_id" : 3, "item" : "XYZ1", "description" : "product 3", colors: [ ] },
>     { "_id" : 4, "item" : "ZZZ1", "description" : "product 4 - missing colors" },
>     { "_id" : 5, "item" : "ZZZ2", "description" : "product 5 - colors is string", colors: "blue,red" }
> ])

```mysql
db.array.aggregate([
   {
      $project: {
         item: 1,
         numberOfColors: { $cond: { if: { $isArray: "$colors" }, then: { $size: "$colors" }, else: "NA"} }
      }
   }
] )
```

> 执行结果：
> { "\_id" : 1, "item" : "ABC1", "numberOfColors" : 3 }
> { "\_id" : 2, "item" : "ABC2", "numberOfColors" : 1 }
> { "\_id" : 3, "item" : "XYZ1", "numberOfColors" : 0 }
> { "\_id" : 4, "item" : "ZZZ1", "numberOfColors" : "NA" }
> { "_id" : 5, "item" : "ZZZ2", "numberOfColors" : "NA" }

##### $slice

作用：返回数组子元素。

语法：

> `$slice`  有两种语法，以下语法选择其一：

- ```mysql
  { $slice : [ <array> , <n> ] }
  ```

  从数组的开头或末尾返回子元素。

- ```mysql
  { $slice : [ <array> , <position> , <n> ] }
  ```

  从数组的指定位置开始返回子元素。

参数：

- `array` ：传入数组
- `position`：确定开始返回的位置。
  - 若为正数，则从数组开始处作为起始位置
  - 若为负数，则从数组末尾处作为起始位置
  - 若 `positon`  大于 数组元素数，则返回 空数组
- `n`：用于指定返回 `n` 个子元素
  - 若指定了 `position` ，就必须指定 `n`
  - 若为正数，则返回数组前 `n` 个 子元素
  - 若为负数，则返回数组后 `n` 个子元素

示例：

> 假设文档结构如下：
> db.array.insert([
>     {items : [1,2,3,4,5,6]},
>     {items : [15,4,894,9,4,9]},
>     {items : null},
>     {items : []}
> ])

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        BeforeChildElem : {
            $slice : ["$items",1,5]   # 从 1 索引处开始返回 前 5 个元素
        },
        AfterChildELem : {
            $slice : ["$items",-1,5] # 从 -1 的位置上开始返回截去前 5 个元素。
        }
    }
}]);
```

> 执行结果：
> { "BeforeChildElem" : [2.0, 3.0, 4.0, 5.0, 6.0],  "AfterChildELem" : [6.0]}
> { "BeforeChildElem" : [4.0, 894.0, 9.0, 4.0, 9.0],  "AfterChildELem" : [9.0]}

#### 条件表达式

##### $cond

一个三元运算符，等同于 `if ..  else ..` 。

`$cond` 有以下两种语法：

- ```mysql
  { $cond : { if : <boolean-expression> ,then : <true-case> , else : <false-case> } }
  ```

  如果 `boolean-expression`  表达式为  true，则执行 `true-case`，否则执行 `false-case`。

- ```mysql
  { $cond : [<boolean-expression> , <true-case> , <false-case> ] }
  ```

  简写形式。

示例：

> 假设文档结构如下：
> db.inventory.insert([
>     {name : 'a',sal : 1500},
>     {name : 'b',sal : 2400},
>     {name : 'c',sal : 3200},
>     {name : 'd',sal : 900}
> ])

```mysql
db.inventory.aggregate([{
    $project : {
        _id : 0,
        discount : {
            $cond : {
                if : { $gte : ["$sal",2400] },
                then : "sal 大于 2400",
                else : "sal 小于 2400"
            }
        }
    }
}]);
```

> 执行结果：
> { "discount" : "sal 小于 2400" }
> { "discount" : "sal 大于 2400" }
> { "discount" : "sal 大于 2400" }
> { "discount" : "sal 小于 2400" }

##### $ifNull

语法：

```mysql
{ ifNull : [ <expression> , <replacement-expression> ] }
```

作用：计算表达式 `expression`，若结果为非空值，则返回该表达式的值，若结果为空值，则返回替换表达式 `replacement-expression` 的值。

示例：

> 假设文档结构如下：
> db.inventory.insert([
>     {name : 'Jack'},
>     {name : 'Swith'},
>     {name : null},
>     {name : []}
> ]);

```mysql
db.inventory.aggregate([{
    $project : {
        _id : 0,
        description : {
            $ifNull : ["$name","The expression is null"]
        } 
    }
}]);
```

> 执行结果：
> {  "description" : "Jack" }
> {  "description" : "Swith" }
> {  "description" : "The expression is null" }
> {  "description" : [] }

##### $switch

作用：计算一系列 `case` 表达式，当找到一个计算结果为 true 的表达式时，`$swtch` 则执行并返回通过 `case` 表达式的 `then`  结果。

> 等同于 `swith(n) { case : ... , case : ... , default : ... }`

语法：

```mysql
$switch : {
	branches : [ 
		{ case : <expression>,then : <expression> },
        ...
    ],
    default : <expression>
}
```

参数：

- `branches` ：控件分支数组，仅包含 `case-then` 表达式。若结果不是布尔值，则将其强制转为布尔值。
  - `case`：相当于 `if` 。
  - `then`：通过 `case` 表达式后执行的结果，用于返回。
- `default`：若 `branches` 中所有 `case` 表达式结果都为 `false`，则采用 `default` 的结果。

示例：

> 假设文档结构如下：
>
> { "\_id" : 1, "name" : "Susan Wilkes", "scores" : [ 87, 86, 78 ] }
> { "\_id" : 2, "name" : "Bob Hanna", "scores" : [ 71, 64, 81 ] }
> { "_id" : 3, "name" : "James Torrelio", "scores" : [ 91, 84, 97 ] }

```mysql
db.grades.aggregate([{
    $project : {
        _id : 0,
        summary : {
            $switch : {
                branches : [
                    { 
                        case : { $gte : [{$avg : "$scores"},90] },
                        then : "平均分大于 90"
                    },
                    {
                        case : { $lte : [{$avg : "$scores"},60] },
                        then : "平均分小于 60"
                    },
                    {
                        case : { $or : [
                                {$gt : [{$avg : "$scores"},60]},
                                {$lt : [{$avg : "$scores"},80]}
                            ]
                        },
                        then : "平均分在 60 - 80 之间"
                    }
                ],
                default : "未登记分数"
            }
        }
    }
}]);
```

> 执行结果：
> {   "summary" : "平均分在 60 - 80 之间" }
> {  "summary" : "平均分在 60 - 80 之间" }
> { "summary" : "平均分大于 90" }

#### 自定义聚合表达式

##### $function

描述：

MongoDB 4.4 新出的新功能。用于在 JavaScript 中定义一个函数，以实现MongoDB 无法实现的功能，不过，这样比较消耗性能，只有当 MongoDB 内部支持的查询运算符无法实现某个功能时，才能用到  `$function`  来自定义实现。

语法：

```mysql
{
	$function : {
		body : <code>,
		args : <array expression>,
		lang : 'js'
	}
}
```

作用：自定义一个函数实现某种想要的功能。

注意：**`code` 中定义的函数参数不能使用关键字，例如 `class` ，否则会报错。**

参数：

- `body`：JavaScript 代码
- `args` ：函数参数列表，可传入数组。若 `body` 函数不需要参数，则传入空数组 `[]`。
- `lang` ：`code` 的实现语言，默认为 `js`

###### 注意事项

- `$function` 运算符不能被用于文档架构验证表达式 `$jsonSchema` 中。

###### 示例

> 假设文档结构如下：
> db.inventory.insert([
>     { name : '李明',age : 28,course : '语文', class : ['高一(1)班','高一(3)班'] },
>     { name : '云中骏',age : 33,course : '英语', class : ['高一(2)班','高一(3)班'] },
>     { name : '花无缺',age : 28,course : '英语', class : ['高一(2)班','高一(4)班'] }
> ]);

```mysql
db.inventory.aggregate([{
    $project : {
        _id : 0,
        Description : {
            $function : {
                body : function (name,age,course,classes){
                    return `${name}老师，今年${age}岁，负责${[...classes]}的${course}教学工作。`
                },
                args : ["$name","$age","$course","$class"],
                lang : 'js'
            }
        }
    }
}]);
```

> 执行结果：
> {  "Description" : "李明老师，今年28岁，负责高一(1)班,高一(3)班的语文教学工作。" }
> {  "Description" : "云中骏老师，今年33岁，负责高一(2)班,高一(3)班的英语教学工作。" }
> { "Description" : "花无缺老师，今年28岁，负责高一(2)班,高一(4)班的英语教学工作。" }

#### 数据大小表达式

##### $binarySize

语法：

```mysql
{ $binarySize : <string || binData> }
```

作用：返回给定字符串 `string` 或 二进制数据 `binData` 的字节大小。

注：`$binarySize`  只允许传入三种值 ： `string` 、`binData` 、`null`。

示例：

> 假设文档结构如下：
> db.binary.insert([
>     { name : 'cat.jpg', binary : new BinData(0,"OEJTfmD8twzaj/LPKLIVkA==") },
>    { name : 'big_ben.jpg', binary : new BinData(0,"aGVsZmRqYWZqYmxhaGJsYXJnYWZkYXJlcTU1NDE1Z2FmZCBmZGFmZGE=") },
>     { name : 'tea_set.jpg', binary : new BinData(0,"") }
> ]);

```mysql
db.binary.aggregate([{
    $project : {
        _id : 0,
        name : '$name',
        size : {
            $binarySize : "$binary"
        }
    }
}]);
```

> 执行结果：
> { "name" : "cat.jpg", "size" : NumberInt(16) }
> {  "name" : "big_ben.jpg",   "size" : NumberInt(41) }
> {  "name" : "tea_set.jpg",  "size" : NumberInt(0) }

##### $bsonSize

语法：

```mysql
{ $bsonSize : <document> }
```

作用：返回给定的文档 `document` 的 BSON 二进制数据大小。

> 效果等同于 document.bsonSize() 方法。

示例：

```mysql
db.binary.aggregate([{
    $project : {
        _id : 0,
        name : '$name',
        size : {
            $bsonSize : "$$ROOT"
        }
    }
}]);
```

> 执行结果：
> {  "name" : "cat.jpg",  "size" : NumberInt(69) }
> {  "name" : "big_ben.jpg", "size" : NumberInt(98) }
> {   "name" : "tea_set.jpg",  "size" : NumberInt(57) }

#### 日期表达式

##### 日期格式

MongoDB 中的字符串日期格式如下：

```mysql
年-月-日T时:分:秒.毫秒Z
```

例如：

```mysql
"2020-12-08T12:08:52.996Z"
```

##### $dayOfYear

语法：

```mysql
{ $dayOfYear : { date : <date>, timezone : <format> } }
```

作用：从 `1-366` 之间的数字返回日期 `date` 中在一年中的某天。

参数：

- `date` ：一个日期对象、时间戳或 ObjectID表达式。
- `timezone`：可选。**指定返回 `date` 日期解析结果的时区格式**。默认为 UTC 格式。
  - UTC ： `+/-[hh]:[mm]`、`+/-[hh][mm]` 等等。

示例：

```mysql
db.binary.aggregate([{
    $project : {
        _id : 0,
        date : {
            $dayOfYear : new Date("2020-12-28")
        }
    }
}]);

# 363 >> 还有 2 天就第二年了
```

##### $dayOfMonth

语法：

```mysql
{ $dayOfMonth : { date : <date>, timezone : <format> } }
```

作用：返回给定的日期 `date`  中的**月份**，值为 1 - 31。

参数：

- `date` ：一个日期对象、时间戳或 ObjectID表达式。
- `timezone`：可选。**指定返回 `date` 日期解析结果的时区格式**。默认为 UTC 格式。
  - UTC ： `+/-[hh]:[mm]`、`+/-[hh][mm]` 等等。

示例：

```mysql
db.binary.aggregate([{
    $project : {
        _id : 0,
        date : {
            $dayOfMonth : new Date("2020-12-28")
        }
    }
}]);

# 28 >> 28 号
```

##### $dayOfWeek

语法：

```mysql
{ $dayOfWeek : { date : <date>, timezone : <format> } }
```

作用：返回 `1-7` 以表示传入日期 `date`  的星期几。

参数：

- `date` ：一个日期对象、时间戳或 ObjectID表达式。
- `timezone`：可选。**指定返回 `date` 日期解析结果的时区格式**。默认为 UTC 格式。
  - UTC ： `+/-[hh]:[mm]`、`+/-[hh][mm]` 等等。

示例：

```mysql
db.binary.aggregate([{
    $project : {
        _id : 0,
        date : {
            $dayOfWeek : new Date("2020-12-28")
        }
    }
}]);

# 2 >> 星期二
```

##### $year

语法：

```mysql
{ $year : <date> }
```

作用：返回 `date` 日期的**年份**。

##### $month

语法：

```mysql
{ $year : <date> }1
```

作用：返回 `date` 日期的**月份**，范围 : `1-12`。

##### $week

语法：

```mysql
{ $week : <date> }
```

作用：返回 `date` 日期的**星期**，范围 ： `0-6`。

##### $hour

语法：

```mysql
{ $hour : <date> }
```

作用：返回 `date` 日期中的**小时**，范围 ： `0-23`。

##### $minute

语法：

```mysql
{ $minute : <date> }
```

作用：返回 `date` 日期中的**分钟数**，范围 ： `0 - 59`。

##### $second

语法：

``` mysql
{ $second : <date> }
```

作用：返回 `date` 日期中的 **秒数**，范围 ： `0 - 60`。

##### $millisecond

语法：

```mysql
{ $millisecond : <date> }
```

作用：返回 `date` 日期中的 **毫秒数**，范围 ： `0 - 999`。

综合示例

> 假设文档结构如下：
> db.dates.insert([
>     { date : new Date('2020-12-28T16:34:35.39369Z') },
> ]);

```mysql
db.dates.aggregate([{
    $project : {
        addFields : {
           year: { $year: "$date" },					# 年
           month: { $month: "$date" },					# 月
           day: { $dayOfMonth: "$date" },				#日
           hour: { $hour: "$date" },					# 时
           minutes: { $minute: "$date" },				# 分
           seconds: { $second: "$date" },				# 秒
           milliseconds: { $millisecond: "$date" },		# 毫秒
           week: { $week: "$date" }						# 周
        }
    }
}]);
```

> 执行结果：
> { 
>     "_id" : ObjectId("5fe998aa3f6a4550fe2fa44a"), 
>     "addFields" : {
>         "year" : NumberInt(2020), 
>         "month" : NumberInt(12), 
>         "day" : NumberInt(28), 
>         "hour" : NumberInt(16), 
>         "minutes" : NumberInt(34), 
>         "seconds" : NumberInt(35), 
>         "milliseconds" : NumberInt(393), 
>         "week" : NumberInt(52)
>     }
> }

##### $toDate

语法：

```mysql
{ $toDate : <expression> }
```

作用：将传入值 `expression` 转换为日期。

> `expression` 参数可以是 NumberDecimal、NumberLong、String 等类型的值。

示例：

```mysql
db.dates.aggregate([{
    $project : {
        _id : 0,
        ToDateValue : { $toDate : "2020-12-08T16:42:49.568Z" }
    }
}]);

#{ "ToDateValue" : ISODate("2020-12-08T16:42:49.568+0000") }
```



#### 对象表达式

##### $replaceBoot

语法：

```mysql
{ $replaceBoot : { newRoot : <replaceDocument> } }
```

作用：将指定的文档提升到顶层，并丢弃掉当前顶层的所有字段。即**将嵌套文档提取出来**。

示例：

> 假设文档结构如下：
> db.replaceB.insert([
>     { name : 'Jack', form : { name : '湖南',city : '郴州' } },
>     { name : 'Swith', form : { name : '湖南',city : '资兴' } }
> ])

> 提取出 `form` 嵌套文档返回：

```mysql
db.replaceB.aggregate([{
    $replaceRoot : {
        newRoot : "$form"
    }
}]);

# 将 form 嵌套文档提升到顶层，替换掉顶层文档后返回。
```

> 执行结果：
> {  "name" : "湖南",  "city" : "郴州" }
> { "name" : "湖南",   "city" : "资兴" }

##### $mergeObjects

作用：**将多个文档合并为一个文档**。

语法：

- 当在 `$group`  分组阶段作为累加器使用时：

```mysql
{ $mergeObjects : <document> }
```

- 当在其他阶段。包括 `$group` 阶段，但是不作为 累加器 使用时：

```mysql
{ $mergeObjects : [<document1>,<document2>...] }
```

注：**`$mergeObjects` 在合并文档时会覆盖字段值**，若多个文档之间有相同的字段，则返回的结果文档中相同的字段会包含最后一次覆盖的值。

示例：

> 假设文档结构如下：
> db.replaceB.insert([
>     { name : 'Jack', form : { name : '湖南',city : '郴州' } },
>     { name : 'Swith', form : { name : '湖南',city : '资兴' } }
> ])

```mysql
db.replaceB.aggregate([{
    $replaceRoot : {
        newRoot : {
            $mergeObjects : ["$form",{village : '石田村'}]
        }
    }
}]);
```

> 执行结果：
> {  "name" : "湖南", "city" : "郴州",  "village" : "石田村" }
> {   "name" : "湖南",  "city" : "资兴",  "village" : "石田村" }

#### 转义表达式

##### $literal

语法：

```mysql
{ $literal : <value> }
```

描述：在聚合操作阶段中， `$` 被视为用于引用字段的符号，若遇到某个字符串开头包含有 `$` ，通常 MongoDB 会视为要引用某个字段/变量，这可以使用 `$literal` 对字符串中的`$` 转移为普通字符，而非聚合引用符号。

作用：将 `$` 符号转义为普通字符，不解析。

示例：

> 假设文档结构如下：
> db.literal.insert([
>     { name : '苹果', price : "$15.6" },
>     { name : '香蕉', price : "$16.5" }
> ]);

```mysql
db.literal.aggregate([{
    $project : {
        _id : 0,
        EqPrice : {
            $eq : ["$price", { $literal : "$15.6" } ] # 对比 price 字段值是否等于 $15.6
        }
    }
}]);
```

> 执行结果：
> {  "EqPrice" : true }
> {  "EqPrice" : false }

#### 字符串表达式

##### $concat

语法：

```mysql
{ $concat : [<string1>,<string2>,...] }
```

作用：连接任意熟练的字符串。

示例：

```mysql
db.literal.aggregate([{
    $project : {
        _id : 0,
        strings : {
            $concat : ['123','456','789']
        }
    }
}])

# 结果： '123456789'
```

##### $ltrim

语法：

```mysql
{ $ltrim : { input : <string>, chars : <string> } }
```

作用：从字符串 `input`  **结尾**删除空白字符（包括 null） 或 指定的字符 `chars`。

> 注意：**该函数会从字符串开头开始匹配，若开头处匹配失败，则后面的就不会继续匹配了。**

参数：

- `input`：传入字符串
- `chars`：可选。要选择删除的字符串。若未指定，则仅删除 `input` 中的空白字符。

###### 删除空白字符

默认情况下， `$ltrim`  运算符不传入 `chars` 属性值则表明从字符串开头删除空白字符。【换行符 \n、制表符 \t 都是空白字符】。

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        StartDel : {
            $ltrim : { input : ' \n string' }
        }
    }
}]);
```

> 执行结果：
> { StartDel : "string" }

##### $rtrim

语法：

```mysql
{ $ltrim : { input : <string>, chars : <string> } }
```

作用：从字符串 `input`  **结尾**删除空白字符（包括 null） 或 指定的字符 `chars`。

> 注意：**该函数会从字符串结尾结尾匹配，若结尾处匹配失败，则后面的就不会继续匹配了。**

参数：

- `input`：传入字符串
- `chars`：可选。要选择删除的字符串。若未指定，则仅删除 `input` 中的空白字符。

##### $trim

语法：

```mysql
{ $ltrim : { input : <string>, chars : <string> } }
```

作用：从字符串 `input`  **开头 & 结尾**删除空白字符（包括 null） 或 指定的字符 `chars`。

> 注意：**该函数会从字符串结尾开头 & 结尾匹配，若开头 & 结尾处匹配失败，则后面的就不会继续匹配了。**

参数：

- `input`：传入字符串
- `chars`：可选。要选择删除的字符串。若未指定，则仅删除 `input` 中的空白字符。

##### $split

语法：

```mysql
{ $split : [<string>,<delimiter>] }
```

作用：**将传入字符串 `string` 按 `delimiter` 切割，并返回字符串数组**。

示例：

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        SplitValue : { $split : ['Alan is a brong man','is a'] },
        SplitValue2 : { $split : ['banama river','a'] }
    }
}])
```

> 执行结果：
> { "SplitValue" : [ "Alan ",  " brong man" ],  "SplitValue2" : [ "b",  "n",  "m",  " river" ] }

##### $indexOfBytes / $indexOfCP

语法：

```mysql
{ [$indexOfBytes || $indexOfBytes] : [<string>, <substring>, <start>, <end>] }
```

作用：从指定字符串 `string`  中搜索子字符串 `substring`  第一次出现的字节索引位置。若未找到，则返回 -1。

参数：

- `string` ：字符串
- `substring` ：子字符串
- `start`：检索起始位置
- `end`：检索结束位置

###### 注意事项

- 若 `string` 或 `substring` 为 null，则返回 null
- 若 `start` 和 `end` 都为负数，则返回错误
- 若 `start`  大于 `end`  ，则返回 -1 
- 若 `start` 或 `end` 的值不是整数，则返回错误。

示例

```mysql
db.array.aggregate([{ 
  $project : { 
      _id : 0 , 
      subStringValue : { 
            $indexOfBytes : ['qwertyu','ty',0,7] 
                  # 从下标 0 开始找出 ty 在 `qwertyu` 字符串的位置
            $indexOfCP : ['qwertyu','ty',0,7] 
                  # 从下标 0 开始找出 ty 在 `qwertyu` 字符串的位置
      } 
  } 
}]);
```

> 执行结果：
> { "subStringValue" : 4 }
> { "subStringValue" : 4 }

##### $strLenBytes / $strLenCP

语法：

```mysql
{ [$strLenBytes || $steLenCP] : <string> }
```

作用：返回传入字符串 `string ` 的长度。

###### 区别

- **`$strLenBytes` ：会按照字符的字节来计算长度大小。**
  - US-ASCII字符使用 1 个字节进行编码。
  - 带有音调符号的字符和附加的拉丁字母字符（即英语字母表以外的拉丁字符）使用 2 个字节进行编码。
  - 中文、日文和韩文字符通常需要 3 个字节
  - 而unicode的其他平面（表情符号、数学符号等）则需要 4 个字节

- **`$strLenCP`：只看字符串中字符的个数，不计算字节。**

示例：

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        LenStringBytes : { $strLenBytes : "寿司12cafétéria" }, # 返回 19
        LenStringCP : { $strLenCP : "寿司12cafétéria" } # 返回 13
    }
}])
```

##### $substrBytes / $substrCP

语法：

```mysql
{ [$substrBytes || $substrCP] : [<string>, <index>, <count>] }
```

作用：**从传入的字符串 `string`  中的指定位置处 `index` 截取对应个数 `count` 的子字符串并返回**。

示例：

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        SubStrBytes : { $substrBytes : ['The apple is so wonderful',4,25] },
        SubStrCP : { $substrCP : ['The apple is so wonderful',4,25] }
    }
}])
```

> 执行结果：
> { 
>     "SubStrBytes" : "apple is so wonderful", 
>     "SubStrCP" : "apple is so wonderful"
> }

##### $strcasecmp

语法：

```mysql
{ $strcasecmp : [<str1>, <str2>] }
```

作用：执行一个表达式，并返回一个比较结果。

- **0 ： 表示 `str1` 和 `str2` 相等**
- **1： 表示 `str1` 大于 `str2`**
- **-1：表示 `str2` 大于 `str1`**

注：**字符串的值比较按照字典排序来比较**，越往前的字符越大。例如： a > b。

示例：

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        CaseCmpValue : { $strcasecmp : ['a','b'] }
    }
}])

# { "CaseCmpValue" : -1 }
```

##### $replaceOne

语法：

```mysql
{ 
	$replaceOne : {
		input : <string>,
		find : <regexp>,
		replacement : <string>
	} 
}
```

作用：从输入字符串 `string` 中匹配到指定子字符串 `regexp` 并将**第一个匹配到的子字符串**替换为其他字符串 `replecement`  。

注：若 `find` 找不到匹配项，则直接返回 `input` 输入的字符串值。

示例：

> 假设文档结构如下：
> db.desc.insert([
>     { name : 'apple',desc : 'The apple is so wonderful' }
> ]);

```mysql
db.desc.aggregate([{
    $project : {
        _id : 0,
        Replace : { $replaceOne : { input: "$desc", find : 'apple',replacement : 'banana' } }
    }
}]);

# 替换结果： {  "Replace" : "The banana is so wonderful" }
```

##### $replaceAll

语法：

```mysql
{ 
	$replaceAll : {
		input : <string>,
		find : <regexp>,
		replacement : <string>
	} 
}
```

作用：从输入字符串 `string` 中匹配到指定子字符串 `regexp` 并将**所有匹配到的子字符串**替换为其他字符串 `replecement`  。

注：若 `find` 找不到匹配项，则直接返回 `input` 输入的字符串值。

示例：

> 假设文档结构如下：
> db.desc.insert([
>     { name : 'apple',desc : 'You can kill me ,but you can not fuck me !' }
> ]);

```mysql
db.desc.aggregate([{
    $project : {
        _id : 0,
        Replace : { $replaceAll : { input: "$desc", find : 'can',replacement : 'wanna' } }
    }
}]);

# 替换结果： { "Replace" : "You wanna kill me ,but you wanna not fuck me !" }
```

##### $toUpper

语法：

```mysql
{ $toUpper : <string> }
```

作用：将字符串转换为**大写**字符。

示例：

```mysql
db.array.aggregate([{ 
   $project : { 
        _id : 0, 
        UpperValue : { $toUpper : "huang" } } 
}]);

# { "UpperValue" : "HUANG" }
```

##### $toLower

语法：

```mysql
{ $toLower : <string> }
```

作用：将字符串转化为**小写**字符。

示例：

```mysql
db.array.aggregate([{
    $project : {
        _id : 0,
        LowerValue : { $toLower : "HUANG" }
    }
}])

# { "UpperValue" : "huang" }
```



#### 变量表达式

##### $let

语法：

```mysql
{
	$let : {
		vars : { <var1> : <expression>,... },
		in : <expression>
	}
}
```

描述：**`$let`  运算符可以在 `vars`  块中初始化自定义变量， `vars` 块中定义的变量，用于在 `in ` 块中通过 `$$`  访问并计算表达式，最终 `$let` 将在 `in` 块中计算结果返回给外部**。

作用：自定义变量，并将计算结果返回给外部引用。

参数：

- `vars` ：用于定义变量并赋值，为其分配变量名 `var1`  以及 变量值 `expression` 。
  - 注：变量赋值在 `in` 块之外没有意义，即 `in` 中不可赋值，只可引用。
- `in`：引用 `vars` 块定义的变量，并返回计算结果

举例：

```mysql
{
  $let:
    {
      vars: { low: 1, high: "$$low" },
      in: { $gt: [ "$$low", "$$high" ] }
    }
}
```

在上面这个例子中，`vars` 块有一个自定义变量 `low` ，和一个访问的系统变量`$$low`，到 `in `块中，`$$low` 访问的则是第一个 `vars` 块自定义的变量。

###### 注意事项

 `$let` 运算符可以访问外部的系统变量、用户变量。**若在 `vars` 块中对引用的外部变量修改了值，那么该变量的新值仅在 `in` 块中有效，在 `in` 块之外还是保留先前的值**。

在 `vars` 赋值块中，赋值的顺序无关紧要，变量赋值只在 `in` 块中有效。若在 `vars` 块中定义的某个变量与外部变量同名，那么 `$$` 形式访问的变量拿到的值是同名外部变量的值，而非内部定义的变量值。

###### 示例

> 假设文档结构如下：
> db.let.insert([
> { _id: 1, price: 10, tax: 0.50, applyDiscount: true },
> { _id: 2, price: 10, tax: 0.25, applyDiscount: false }
> ])

```mysql
db.let.aggregate( [
   {
      $project: {
    	 _id : 0,
         finalTotal: {
            $let: {
               vars: {
                  total: { $add: [ '$price', '$tax' ] }, # 得到 price + tax 字段值的总和
                  discounted: { $cond: { if: '$applyDiscount', then: 0.9, else: 1 } }
    			  # 如果 appltDiscount 为 true，则赋值 0.9，否则赋值 1
               },
               in: { $multiply: [ "$$total", "$$discounted" ] }
    			# 最终返回结果 total  * discounted 的相乘值
    			# 10.5 * 0.9 >>> 9.45...
    			# 10.25 * 1 >>> 10.25
            }
         }
      }
   }
] );
```

> 执行结果：
> { "finalTotal" : 9.450000000000001 }
> {  "finalTotal" : 10.25 }

#### 类型转换表达式

##### $isNumber

语法：

```mysql
{ $isNumber : <Integer> }
```

作用：判断传入的值是否为 `Number`  数字类型。

该表达式接收以下 BSON 类型的值：

- `Integer`：短整型
- `Decimal`：十进制数字
- `Double` ：双精度浮点数
- `Long`：长整型

若传入的值为 `null` 或 非数字类型，则该表达式返回 false。

示例：

> 假设文档结构如下：
> db.grade.insert([
>     { student_id : 2018922408 , class_id : 20189224 , class_desc : '吉首大学张家界学院-理工农学院-软件(4)班',grade : 'A' },
>     { student_id : 20189224012 , class_id : 20189224 , class_desc : '吉首大学张家界学院-理工农学院-软件(4)班',grade : 3.0 },
>     { student_id : 20189224011 , class_id : 20189224 , class_desc : '吉首大学张家界学院-理工农学院-软件(4)班',grade : 'C' },
>     { student_id : 20189224035 , class_id : 20189224 , class_desc : '吉首大学张家界学院-理工农学院-软件(4)班',grade : 5.5 }
> ]);

```mysql
db.grade.aggregate([
    {
        $addFields : {
            "points" : {
                $cond : {
                    if : { $isNumber : '$grade' }, # 判断 grade 字段值是否为 Number 类型
                    then : "$grade",
                    else : {
                        $switch : {
                            branches : [
                                { case : { $eq : ["$grade","A"] }, then : 4.0 },
                                { case : { $eq : ["$grade","B"] }, then : 3.0 },
                                { case : { $eq : ["$grade","C"] }, then : 2.0 },
                                { case : { $eq : ["$grade","D"] }, then : 1.0 }
                            ],
                            default : "$grade"
                        }
                    }
                }
            }
        }
    },
    {
      $group : {
         _id : "$student_id",
         Grade : {
             $avg : "$points"
         }
      }
    }
]);
```

> 执行结果：
> {  "\_id" : 20189224035.0, "Grade" : 5.5 }
> { "\_id" : 20189224012.0,  "Grade" : 3.0 }
> { "\_id" : 20189224011.0,  "Grade" : 2.0 }
> {  "_id" : 2018922408.0,   "Grade" : 4.0 }

##### $toBool

语法：

```mysql
{ $toBool : <expression> }
```

作用：将值转换为 `boolean` 布尔值。

类型取值转换如下表：

| 类型                              | 转换值                  |
| --------------------------------- | ----------------------- |
| Boolean                           | 直接返回 boolean 值     |
| Double / Decimal / Integer / Long | true : 非0 ，false : 0  |
| ObjectId                          | true                    |
| String                            | true（包括空字符串 “”） |
| Date                              | true                    |
| Null                              | false                   |

示例：

> 假设文档结构如下：
> db.orders.insert([
>     {_id:1,item : 'apple',price : 5699.0, isSaled : true, order_id : new ObjectId(),saleTime : new Date()},
>     {_id:2,item : 'apple',price : 0.0, isSaled : false, order_id : new ObjectId(),saleTime : ""}
> ]);

```mysql
db.orders.aggregate([{
    $project : {
        _id : "$_id",
        item : { $toBool : "$item" },
        price : { $toBool : "$price" },
        isSaled : { $toBool : "$isSaled" },
        order_id : { $toBool : "$order_id" },
        saleTime : { $toBool : "$saleTime" }
    }
}]);
```

> 执行结果：
> {  "\_id" : 1.0, "item" : true, "price" : true, "isSaled" : true, "order_id" : true, "saleTime" : true }
> { "_id" : 2.0, "item" : true, "price" : false, "isSaled" : false, "order_id" : true, "saleTime" : true }

##### $toDate

语法：

```mysql
{ $toDate : <expression> }
```

作用：将值转换为日期。

类型取值转换如下表：

| 类型     | 说明                                           | 转换值                                                       |
| -------- | ---------------------------------------------- | ------------------------------------------------------------ |
| Double   | 返回双精度数值表示的毫秒数相对应的日期         | 正数-- 对应1970年1月1日之后的毫秒数<br />负数-- 对应1970年1月1日之前的毫秒数 |
| Decimal  | 返回十进制数值表示的毫秒数相对应的日期         | 正数-- 对应1970年1月1日之后的毫秒数<br />负数-- 对应1970年1月1日之前的毫秒数 |
| Long     | 返回长整型数值表示的毫秒数相对应的日期         | 正数-- 对应1970年1月1日之后的毫秒数<br />负数-- 对应1970年1月1日之前的毫秒数 |
| String   | 返回与日期字符串对应格式的日期                 | 例如：“2018-03-18”、“2018-03-18T12:00:00.12Z”                |
| ObjectId | 返回与 ObjectId 表示的时间戳毫秒数相对应的日期 |                                                              |

示例：

> 假设文档结构如下：
> db.orders.insert([
>     {_id:1,item : '2018-03-18',price : 16519561891, price2 : -15618948919,isSaled : new ObjectId(), date : new Date()}
> ]);

```mysql
db.orders.aggregate([{
    $project : {
        _id : 0,
        item : { $toDate : "$item" },
        price : { $toDate : "$price" },
        price2 : { $toDate : "$price2" },
        isSaled : { $toDate : "$isSaled" },
        date : { $toDate : "$date" }
    }
}]);
```

> 执行结果：
> { 
>     "item" : ISODate("2018-03-18T00:00:00.000+0000"), 
>     "price" : ISODate("1970-07-11T04:46:01.891+0000"), 
>     "price2" : ISODate("1969-07-04T05:24:11.081+0000"), 
>     "isSaled" : ISODate("2021-01-03T06:48:19.000+0000"), 
>     "date" : ISODate("2021-01-03T06:48:19.542+0000")
> }

##### $toDecimal

语法：

```mysql
{ $toDecimal : <expression> }
```

作用：将值转换为十进制数值。

类型取值转换如下表：

| 类型                              | 转换值                                                      |
| --------------------------------- | ----------------------------------------------------------- |
| Boolean                           | true ： 1，false：0                                         |
| Double / Decimal / Integer / Long | 以十进制格式返回相应数值                                    |
| String                            | 以十进制格式转换字符串为数字，不能转换 base16 即 十六进制。 |
| Date                              | 返回与日期值对应的毫秒数                                    |

示例：

> 假设文档关系如下：
> db.orders.insert([
>     { price : '148489.22',isConnection : false, time : new Date() }
> ]);

```mysql
db.orders.aggregate([{
    $project : {
        _id : 0,
        price : { $toDecimal : "$price" },
        isConnection : { $toDecimal : "$isConnection" },
        time : { $toDecimal : "$time" }
    }
}]);
```

> 执行结果：
> { 
>     "price" : NumberDecimal("148489.22"), 
>     "isConnection" : NumberDecimal("0"), 
>     "time" : NumberDecimal("1609657137979")
> }

##### $toDouble

语法：

```mysql
{ $toDouble : <expression> }
```

作用：将值转换为双精度值。

注：该运算符不可以转换 ObjectId 类型。

示例：

```mysql
db.orders.aggregate([{
    $project : {
        _id : 0,
        BoolTrue : { $toDouble : true },
        BoolFalse : { $toDouble : false },
        Decimal : { $toDouble : new NumberDecimal(1561.5) },
        Integer : { $toDouble : new NumberInt(15960) },
        Long : { $toDouble : new NumberLong(1009956) },
        String : { $toDouble : "15961891.5" },
        Date : { $toDate : new Date() }
    }
}]);
```

> 执行结果：
> { 
>     "BoolTrue" : 1.0, 
>     "BoolFalse" : 0.0, 
>     "Decimal" : 1561.5, 
>     "Integer" : 15960.0, 
>     "Long" : 1009956.0, 
>     "String" : 15961891.5, 
>     "Date" : ISODate("2021-01-03T07:09:52.367+0000")
> }

##### $toInt

语法：

```mysql
{ $toInt : <expression> }
```

作用：将值转换为 int 值。

注：该运算符不可以转换 ObjectId 类型 和 浮点数。

示例：

```mysql
db.orders.aggregate([{
    $project : {
        _id : 0,
        BoolTrue : { $toInt : true },
        BoolFalse : { $toInt : false },
        Integer : { $toInt : new NumberInt(15960) },
        Long : { $toInt : new NumberLong(1009956) },
        String : { $toInt : "1596189" }
    }
}]);
```

> 执行结果：
> { 
>     "BoolTrue" : NumberInt(1), 
>     "BoolFalse" : NumberInt(0), 
>     "Integer" : NumberInt(15960), 
>     "Long" : NumberInt(1009956), 
>     "String" : NumberInt(1596189)
> }

##### $toLong

语法：

```mysql
{ $toLong : <expression> }
```

作用：将值转换为 Long 值。

注：该运算符不可以转换 ObjectId 类型 和 浮点数值。

示例：

```mysql
db.orders.aggregate([{
    $project : {
        _id : 0,
        BoolTrue : { $toLong : true },
        BoolFalse : { $toLong : false },
        Decimal : { $toLong : new NumberDecimal(15615) },
        Integer : { $toLong : new NumberInt(15960) },
        Long : { $toLong : new NumberLong(1009956) },
        String : { $toLong : "159618915" },
        Date : { $toLong : new Date() }
    }
}]);
```

> 执行结果：
> { 
>     "BoolTrue" : NumberLong(1), 
>     "BoolFalse" : NumberLong(0), 
>     "Decimal" : NumberLong(15615), 
>     "Integer" : NumberLong(15960), 
>     "Long" : NumberLong(1009956), 
>     "String" : NumberLong(159618915), 
>     "Date" : NumberLong(1609657983909)
> }

##### $toString

语法：

```mysql
{ $toString : <expression> }
```

作用：将值转换为字符串值。

> 注：该运算符可以接受任何类型的值。

示例：

```mysql
db.orders.aggregate([{
    $project : {
        _id : { $toString : "$_id" },
        BoolTrue : { $toString : true },
        BoolFalse : { $toString : false },
        Decimal : { $toString : new NumberDecimal(1561.5) },
        Integer : { $toString : new NumberInt(15960) },
        Long : { $toString : new NumberLong(1009956) },
        String : { $toString : "159618915" },
        Date : { $toString : new Date() }
    }
}]);
```

> 执行结果：
> { 
>     "_id" : "5ff16b319aff54bb0ae59c2e", 
>     "BoolTrue" : "true", 
>     "BoolFalse" : "false", 
>     "Decimal" : "1561.50000000000", 
>     "Integer" : "15960", 
>     "Long" : "1009956", 
>     "String" : "159618915", 
>     "Date" : "2021-01-03T07:15:13.346Z"
> }

##### $convert

语法：

```mysql
{
	$convert : {
		input : <expression>,
		to : <type>,
		onError : <expression>, # 可选
		onNull : <expression> # 可选
	}
}
```

作用：将输入值 `input`  转换为指定类型 `type`。

参数：

- `input`： 输入值
- `to` ：要转换的类型。

可选定以下形式指定：

| 字符串形式 | 数值形式 |
| ---------- | -------- |
| "double"   | 1        |
| "string"   | 2        |
| "objectId" | 7        |
| "bool"     | 8        |
| "date"     | 9        |
| "int"      | 16       |
| "long"     | 18       |
| "decimal"  | 19       |

- `onError`：可选。指定在 `$convert`  转换过程中遇到错误返回的值。若未指定则抛出错误并停止。
- `onNull`：可选。指定当 `input` 参数为 `null` 或未指定 `input` 参数时返回的值。若未指定则 `$convert` 运算符返回 null。

示例：

> 假设文档结构如下：
> db.orders.insert([
>     { price : '148489.22',isConnection : false, time : new Date() }
> ]);

```mysql
db.orders.aggregate([
    {
        $addFields : {
            convertBool : { $convert : { input : 1 , to : 'bool' } },
            convertDecimal : { $convert : { input : 1566.4 , to : 'decimal' } },
            convertDouble : { $convert : { input : '156' , to : 'double' } },
            convertInt : { $convert : { input : '156' , to : 'int' } },
            convertLong : { $convert : { input : '1561989' , to : 'long' } },
            convertObjectId : { $convert : { input : '5ff16b319aff54bb0ae59c2e' , to : 'objectId' } },
            convertString : { $convert : { input : new Date() , to : 'string' } },
            convertDate : { $convert : { input : '2018-09-19' , to : 'date' } },
            GroupConvert : {
                $convert : {
                    input : "$price",
                    to : 'date',
                    onError : {
                        $concat : ['不能转换', { $toString : '$price' }, ' 为 Date 类型']
                    },
                    onNull : "空值"
                }
            }
        }
    }
]);
```

> 执行结果：
> { 
>     "_id" : ObjectId("5ff16b319aff54bb0ae59c2e"), 
>     "price" : "148489.22", 
>     "isConnection" : false, 
>     "time" : ISODate("2021-01-03T06:58:57.979+0000"), 
>     "convertBool" : true, 
>     "convertDecimal" : NumberDecimal("1566.40000000000"), 
>     "convertDouble" : 156.0, 
>     "convertInt" : NumberInt(156), 
>     "convertLong" : NumberLong(1561989), 
>     "convertObjectId" : ObjectId("5ff16b319aff54bb0ae59c2e"), 
>     "convertString" : "2021-01-03T07:34:35.999Z", 
>     "convertDate" : ISODate("2018-09-19T00:00:00.000+0000"), 
>     "GroupConvert" : "不能转换148489.22 为 Date 类型"
> }

# 索引

## 简述

随着业务的处理时间越长，存取的数据越来越多、越来越复杂。当数据库中存储的数据达到一定的量级时，由于过大的数据条数，导致普通的SQL查询已经无法满足业务所需的性能要求了；于是便出现了 `索引 [index]`  这一数据结构用来解决当拥有大量数据时查询性能降低的问题。 

### 生活中的索引

索引在生活中就像是一种排列好的编号，用来第一时间明确、清晰的将一段复杂的内容简单排列出主题，引导人们能够在第一时间就了解到某些内容的相关信息。例如：公交车牌

![](MongoDB-media/bus.jpg)

## 概念

在数据库中，索引的主要目的是用来提高查询效率，降低数据库的 I/O成本。

索引是一种特殊的 B-Tree 【B树】数据结构，B-Tree 数据结构是很多数据库采用的数据结构用来处理索引机制。

### B-Tree 结构

B-Tree 数据结构，也叫 B树。它将存储的数据比作节点，每个节点之间存在父子与同胞关系。

定义：当一个节点 B 存下时，首先查找现有节点 A ，若比节点 A 小，则往其下属左边存储，作为其左子节点；若比节点A 大，则往其下属右边存储，作为其右子节点，以此按照**小左大右**的原则进行存储。以此形成倒三角树形结构。

同时，B-Tree 结构会自动为数据项进行排序，以 小左大有的原则。

如图：

![](MongoDB-media/B-Tree树结构.png)

### B-Tree 内部处理过程

当未使用索引时，数据库中存储的结构类似于**数组**，从前到后按照**队列结构**进行排序，而队列结构最大的弊病就是**查询慢、存储快**。

这显然适应当拥有大量数据存储时对应查询的性能优化。

B-Tree 结构则很好的解决了这一问题。**它将所有存储的每份数据【文档】根据默认索引【_id 字段】视为节点，以节点值的大小比较来进行树形排列，当查询数据的时候实行二分查找法来进行查询**。

即**查询某个节点 A 时，在B-Tree 结构中对现有节点B、C 、D 逐个进行比较，首先若节点 A 比现有节点 B 小，则在节点B 中查找【不去比较大的，只比较小的】，然后再从节点 B 的直接子节点中进行二分查找法进行比较，以此类推，直到找到节点 A 为止**。

示例：

未使用索引【队列结构】：

![](MongoDB-media/队列结构.png)

使用索引【B-Tree 结构】：

![](MongoDB-media/B-Tree树结构应用.png)

### 索引的优缺点

- 优点：

> 提高数据查询的效率、降低数据库的I/O成本。
> 通过索引对数据进行排序，降低数据排序的成本，降低CPU的消耗

- 缺点

> 占用磁盘空间
> 大量索引会影响SQL 语句的查询效率，因为每次插入和修改数据都会更新索引。

## 语法

### 介绍

在 MongoDB 中，支持使用索引来执行高效的查询，若没有索引，MongoDB 必须执行集合扫描，即 扫描集合中的每份文档，以选择与查询语句匹配的文档。如果查询存在索引，那么MongoDB 则可以利用该索引来限制它必须检查的文档个数。即减少查询量。

索引是一种特殊的数据结构，它以易于遍历的形式存储集合数据集的一小部分。**索引存储的是一个特定字段或一组字段的值，按该字段的值进行排序**。另外，MongoDB 也支持使用索引的顺序来返回排序的结果。

**MongoDB 支持在文档中的任何一个字段或子字段定义索引**。

#### 默认 _id 字段索引

默认情况下，在创建集合时，**MongoDB 会为插入到集合中的每份文档创建一个 `_id` 字段**，该字段是一个**唯一索引**，用来引导所在的文档，可以防止用户插入两个相同的文档。而在自定义创建索引时， `_id` 字段已不可再叠加索引。

#### 索引名称

在自定义创建索引时，MongoDB 内部会自动为每个创建的索引以 `xxx_x` 的形式为其命名。

### 创建索引

索引根据不同的创建方式以及组合方式也分为不同的类型以及相应的创建语法。

如下：

即指为文档中的单个字段定义索引。

#### db.collection.createIndex()

语法：

```mysql
db.collection.createIndex(keys,options,commitQuorum);
```

作用：在集合中创建某个字段的索引，使用 `keys`  属性来指定，并可为其设定相应的索引参数，以定义不同的索引类型。

##### 参数

###### `keys`

创建索引的字段、指定排序

- 以 `{ field : 1 / -1 } ` 的形式传入。

```mysql
{ field : 1 / -1 }
```

MongoDB 要求在为字段创建索引的时候，需要为该索引指定以 **升/降序** 排列。

取值：

- 1 ： 升序
- -1 ： 降序

##### 索引自命名

- 根据 `{field : 索引名} `的形式为新建的索引命名。若不指定，则系统会默认为其命名。

```mysql
{ field : [1/-1]}, { name : "索引名" }
```

```mysql
> db.inventory.createIndex({age : 1},{name : "ageKey"});
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
```

##### 返回值

`createIndex()` 方法在创建索引成功后会返回一个对象，其中包含着创建结果的参数说明。

```mysql
> db.person.createIndex({ "age" : -1 });
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
```

- `createCollectionAutomatically`：是否自动创建集合
- `numIndexesBefore` ：创建之前的索引个数
- `numIndexesAfter` ：创建之后的索引个数
- `ok`：成功信息

###### 示例

> 为 `person` 集合的 `age` 字段创建索引：

```mysql
> db.person.createIndex({ "age" : -1 });
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
```

### 获取索引

#### db.collection.getIndexes()

作用：获取集合中的全部索引。

返回值：包含索引对象的数组。

```mysql
> db.person.getIndexes();
[
        {
                "v" : 2,
                "key" : {
                        "_id" : 1
                },
                "name" : "_id_"
        },
        {
                "v" : 2,
                "key" : {
                        "age" : -1
                },
                "name" : "age_-1"
        }
]
```

##### 默认自动命名

当使用 `createIndex()` 方法创建索引后，若未指定索引命名，则 MongoDB 默认会自动在创建该索引的过程中为其命名。

命名格式为**`字段名_[1/-1]`，`1/-1` 是取决于`createIndex()` 为字段创建索引时指定的排序方式**。

##### 属性说明

- `v` ：版本
- `key`：索引字段
- `name`： 索引名

### 删除索引

#### db.collection.dropIndex()

作用：删除指定名称的索引。

```mysql
> db.person.dropIndex('name_1');
{ "nIndexesWas" : 3, "ok" : 1 }
```

不传入参数则代表删除全部索引：

```mysql
> db.person.dropIndexes();
{ "nIndexesWas" : 3, "ok" : 1 }
```

注： `_id` 字段的索引不可被删除。

### 索引类型

索引根据 ` createIndex()` 方法不同的创建方式以指定创建不同类型的索引。

#### 组合索引

指同时给集合中的多个字段创建索引。

说明：创建组合索引，是将多个字段分配给一个索引使用，同时系统默认命名也是多个字段名的组合。

语法：

```mysql
db.collection.createIndex({key : sort},{key2 : sort2},...);
```

示例：

```mysql
> db.person.createIndex({ name : 1},{ age : -1 });
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
```

```mysql
> db.person.getIndexes();
[
        {
                "v" : 2,
                "key" : {
                        "_id" : 1
                },
                "name" : "_id_"
        },
        {
                "v" : 2,
                "key" : {
                        "name" : 1,
                        "age" : -1
                },
                "name" : "name_1_age_-1"
        }
]
```



### 索引属性

#### 唯一索引

指的是**某个定义了索引的字段的值唯一，不能插入相同值**。

##### 语法

```mysql
db.colletion.createIndex({ field : sort}, { unique : field});
```

说明：**`unique` : 指定要定义唯一约束的字段**。

示例：

```mysql
> db.inventory.createIndex({ name : 1 },{unique : "name"});
```

设定了唯一约束的索引，在索引列表中也会有体现：

> {
>          "v" : 2,
>         "unique" : true,
>         "key" : {
>                 "name" : 1
>          },
>         "name" : "name_1"
> }

##### 分析索引

MongoDB 为 `find()` 查询语句提供了 `explain()` 方法来为查询过程中所涉及到的数据进行统计，并分析出查询的可优化情况。

###### explain()

语法：

```mysql
> db.person.find({ age : 1 }).explain("executionStats");
```

结果：

```mysql
{
        "queryPlanner" : {
                "plannerVersion" : 1,
                "namespace" : "case.person",
                "indexFilterSet" : false,
                "parsedQuery" : {
                        "age" : {
                                "$eq" : 1
                        }
                },
                "winningPlan" : {
                        "stage" : "COLLSCAN",
                        /*
                        	COLLSCAN ： 全表扫描
                        	IXSCAN：索引扫描
                        	FETCH：根据索引去检索指定 document
                        */
                        "filter" : {
                                "age" : {
                                        "$eq" : 1
                                }
                        },
                        "direction" : "forward"
                },
                "rejectedPlans" : [ ]
        },
        "executionStats" : { # 执行计划相关统计信息
                "executionSuccess" : true, # 执行成功的状态
                "nReturned" : 0, # 返回结果集数目
                "executionTimeMillis" : 4138, # 执行所需的时间。毫秒
                "totalKeysExamined" : 0, # 索引检查的时间
                "totalDocsExamined" : 6, # 检查文档总数
                "executionStages" : { 
                        "stage" : "COLLSCAN", # 索引扫描方式
                        "filter" : { # 过滤条件
                                "age" : {
                                        "$eq" : 1
                                }
                        },
                        "nReturned" : 0, # 返回结果集数目
                        "executionTimeMillisEstimate" : 3345, # 预估的执行时间，毫秒
                        "works" : 8, # 工作单元数，一个查询会被派生为一些小的工作单元
                        "advanced" : 0, # 优先返回的结果数目
                        "needTime" : 7,
                        "needYield" : 0,
                        "saveState" : 1,
                        "restoreState" : 1,
                        "isEOF" : 1,
                        "direction" : "forward", # 方向
                        "docsExamined" : 6 # 文档检查数目
                }
        },
        "serverInfo" : {
                "host" : "HKJ-PC",
                "port" : 27017,
                "version" : "4.4.2",
                "gitVersion" : "15e73dc5738d2278b688f8929aee605fe4279b0e"
        },
        "ok" : 1
}
```

##### 选择索引规则

- 为常作为条件、排序、分组的字段设立索引
- 选择唯一性索引
- 选择较小的数据列，为较长的字符串使用前缀索引。

# 权限机制

## 简介

权限机制：即指让用户通过输入账号密码或其他方式才能使用某个数据库的方式，目的是为了保护数据库的数据库，提高服务安全性。

在未开启权限验证之前，MongoDB 只需要在 DOS 窗口中输入 `mongo` 即可进入 MongoDB 服务查看并操作数据库，这在真实的企业业务开发中是不允许的。为了保证企业数据库中数据的安全，通常会为每个数据库设定若干个用户，不同的用户拥有不同的权限来操作该数据库中的数据，例如只读、读写等。

MongoDB 也设定了这种权限机制来保护数据库的安全性。

## 基本操作

### 创建用户

MongoDB 中规定**一个数据库有若干个用户，用户属于数据库**。

#### 语法

```mysql
db.createUser({
	"user" : "用户名",
    "pwd" : "密码",
    "roles" : [{
     	role : "角色",
        db : "所属数据库"
     }]
});
```

##### 参数

- `user` ：权属于某个数据库之上的用户，专门用户操作该数据库
- `pwd`：该用户的密码
- `roles`：角色数组。可为该权限用户创建多个角色
  - `role`：角色身份，不同的角色身份具有不同的权限功能，应用于具体的某个数据库
  - `db`：该用户所设立的角色，可操作的数据库

#### 角色种类

MongoDB 内部默认设立了多个角色，用于对数据库不同的操作。

| 角色种类       | 角色名               | 权限                                                         |
| -------------- | -------------------- | ------------------------------------------------------------ |
| 超级管理员     | root                 | 具备全部数据库的全部权限                                     |
| 数据库用户角色 | read                 | 对数据库**只读**                                             |
|                | readWrite            | 对数据库**只读写**                                           |
| 数据库管理角色 | dbAdmin              | 允许用户在指定数据库中执行管理函数，如索引创建、删除、查看统计或访问 system.profile |
|                | userAdmin            |                                                              |
| 集群管理角色   | clusterAdmin         |                                                              |
|                | clusterManager       |                                                              |
|                | clusterMonitor       |                                                              |
|                | hostManager          |                                                              |
| 备份恢复角色   | backup               |                                                              |
|                | restore              |                                                              |
| 所有数据库角色 | readAnyDatabase      |                                                              |
|                | readWriteDatabase    |                                                              |
|                | userAdminAnyDatabase |                                                              |
|                | adAdminAnyDatabase   | 只在 admin 数据库中可用，赋予用户所有数据库的 dbAdmin 权限   |

### 修改用户

#### 修改信息

##### 语法

```mysql
db.updateUser(username, update, writeConcern)

db.updateUser(
   "<username>",
   {
     customData : { <any information> },
     roles : [
               { role: "<role>", db: "<database>" } | "<role>",
               ...
             ],
     pwd: "<cleartext password>"
    },
    writeConcern: { <write concern> }
)
```

##### 参数

- `username` ：要查找的用户名

- `update` ：更新后的数据
  - `customData` ：设置用户的自定义数据
  - `roles` ：数组类型，设置用户的角色
  - `pwd`：字符串类型，设置修改的用户名

- `writeConcern` ：对写操作时的异常处理机制

##### 示例

```mysql
db.updateUser(
    "root",{
        customData:{
            create_time:"2016-09-03",
            update_time:"2016-09-04"
        },
        pwd:"123456"
    }
)
```

#### 修改用户密码

##### 语法

```mysql
db.changeUserPassword(username, password,mechanism,digestPassword)
```

作用：修改指定用户的密码

##### 参数

- `username` ：要修改的用户名

- `password` ：要修改的密码

- `mechanism` ：密码验证机制
  - SCRAM-SHA-1
  - MONGODB-CR

- `digestPassword` ：true / false，是否为加密密码

### 查找用户

#### db.system.users.find()

语法：

```mysql
db.system.users.find()

show users
```

作用：查看当前 MongoDB 所有的用户列表。

#### db.getUser(username, args)

语法：

```mysql
db.getUser(username, args)
```

作用：查找当前数据库下的指定用户。

参数详解

- `username` ：要查找的用户名

- `args` ：（查询用户时的附加参数）
  - `showPrivileges` ：布尔值，默认为false。显示用户的权限
  - `showCredentials` ：布尔值，默认为false。显示用户的password hash

#### db.getUsers()

语法：

```mysql
db.getUsers() # []

show users
```

作用：查找当前数据库下的所有用户。

### 修改用户权限

#### 绑定角色

```mysql
db.grantRolesToUser( "<username>", [{ role : '', db : ''}], { <writeConcern> } )
```

作用：修改用户的指定角色权限。

#### 解绑角色

```mysql
db.revokeRolesFromUser( "<username>", [{ role : '', db : ''}], { <writeConcern> } )
```

作用：解除指定用户的角色权限。

### 删除用户

#### 方式一

```mysql
db.system.users.remove(query)
```

- `query`  ：指定用户的 `_id`。

#### 方式二

##### 语法

```mysql
db.removeUser(username)
```

- `username` ：指定用户的 `user`名称。

#### 方式三

##### 语法

```mysql
db.dropUser(username, writeConcern) #从当前数据库删除用户

db.dropAllUsers(writeConcern) #从当前数据库删除所有用户
```

注意：**`db` 必须是被删除用户的数据库**。

## 开启验证机制

MongoDB 默认情况下，第一次安装是没有验证机制的，所以我们可以直接键入 `mongo` 进入MongoDB 服务内部查看并操作数据库，这也意味着想要开启验证机制，需要重装 MongoDB 服务。

### 步骤

#### 添加超级用户

```mysql
db.createUser({
	"user" : "root",
	"pwd" : "123456",
	"roles" : [{
		role : "root",
		db : "admin"
	}]
});
--------------------------------------
# Successfully added user: {
#        "user" : "root",
#        "roles" : [
#                {
#                        "role" : "root",
#                        "db" : "admin"
#                }
#        ]
# }
```

注：所有添加的数据库用户都会保存到 系统数据库 `admin` 的 `systen.users`  集合中。

##### 查看添加的用户信息 

```mysql
> use admin;
> db.system.users.find().pretty();
```

输出结果：

```mysql
{
        "_id" : "case.root", # 数据库.用户，即 某个数据库上的用户
        "userId" : UUID("dd2a1f23-0000-4f98-9ee3-f86a33542382"),
        "user" : "root", # 用户名
        "db" : "case", # 所属数据库
        "credentials" : {
                "SCRAM-SHA-1" : {
                        "iterationCount" : 10000,
                        "salt" : "AmguOYKyjM+1ESrSGGyemA==",
                        "storedKey" : "JrStRKyLIUAf2VBBRnojwqjC5kQ=",
                        "serverKey" : "7MLEtvyEm/aR9EagERfmfYvdZns="
                },
                "SCRAM-SHA-256" : {
                        "iterationCount" : 15000,
                        "salt" : "TmkzOss2r0AFW5EamJ4+Fpj3GQO3I91vNRlVXg==",
                        "storedKey" : "zQa1zmydyGJbYlvGJJ17+BzSdukZfSAq5ZEH6Z5flWE=",
                        "serverKey" : "/9Dc5WHr6zo+Z/LlLvOdWSQpguv1AcC1tVjzmiY+5+c="
                }
        },
        "roles" : [ # 该用户的所属角色
                {
                        "role" : "root", # 角色身份
                        "db" : "admin" # 该角色功能所应用的数据库
                }
        ]
}
```

#### 卸载服务

```mysql
bin\mongod --remove
```

注：DOS 窗口必须使用管理员身份进入。

#### 重装身份验证服务

> cd 到 MongoDB 安装目录 \bin

```mysql
bin\mongod.exe --logpath D:\MongoDB_data\Server\4.2\log\mongodb.log 
--logappend --dbpath D:\MongoDB_data\Server\4.2\data\db --directoryperdb --serviceName MongoDB --auth --install 

#若报错 100，则可以将 `--install` 改成 `--remove` 删除服务，再重新注册服务。
```

- `--auth`  ：表明该 MongoDB 服务需要使用身份验证才能登录。

####  测试

重装成功后，再次进入时，因为没有经过权限验证登录的用户会被 MongoDB 视为 `游客` 用户，无法直接查看和操作数据库。

如图：

![](MongoDB-media/show dbs.png)

### 用户登录

创建好用户之后，若想使用该用户登录 MongoDB 服务并操作数据库，可以有以下两种语法：

#### MongoDB Shell 方式

语法：

```shell
$ mongo <ip地址>:<port端口>/<数据库> -u <用户名> -p <密码>
```

MongoDB 服务默认的端口号为 `27017`。

#### Script Shell 方式

语法：

```shell
$ use admin;
$ db.auth(<用户名>,<密码>);
```

> db.auth('huang','123456');
> 1

1：表示登录成功。

# 备份还原

### 备份 mongodump

#### 语法

```shell
$ mongodump -h <ip地址[可忽略]> -port <端口号> -u <用户名> -p <密码> -d <要备份的数据库> -o <备份目录> 
```

##### 参数 

- `-h`： ip 地址。可忽略，默认本机 ip 地址。
- `-port` ：端口号。
- `-u`： 用户名
- `-p`：密码
- `-d`：要备份的数据库。不写则表示备份全部
- `-o`：备份到指定目录下。

##### 示例

```mysql
> mongodump -h 127.0.0.1 -p 27017 -u huang -p 123456 -d admin -o A:\

2021-01-06T17:17:18.296+0800    writing admin.system.users to A:\admin\system.users.bson
2021-01-06T17:17:18.317+0800    done dumping admin.system.users (2 documents)
2021-01-06T17:17:18.317+0800    writing admin.system.version to A:\admin\system.version.bson
2021-01-06T17:17:18.318+0800    done dumping admin.system.version (2 documents)
...
```



### 还原 mongorestore

#### 语法

```shell
> mongorestore -h <ip地址> -port <端口号> -u <用户名> -p <密码> -d <还原的数据库> --drop <备份数据目录>
```

##### 参数

- `-h`： ip 地址。可忽略，默认本机 ip 地址。
- `-port` ：端口号。
- `-u`： 用户名
- `-p`：密码
- `-d`：要还原的数据库。不写则表示还原全部
- `--drop`：已备份的数据库，先删除该数据库再导入，不写则覆盖。

##### 示例

```mysql
> mongorestore -u root -p 123456 -d case --drop A:\case

2021-01-06T17:28:27.385+0800    the --db and --collection args should only be used when restoring from a BSON file. Other uses are deprecated and will not exist in the future; use --nsInclude instead
2021-01-06T17:28:27.415+0800    building a list of collections to restore from A:\case dir
2021-01-06T17:28:27.465+0800    reading metadata for case.grade from A:\case\grade.metadata.json
....
```



# 文档关系

MongoDB 采用对象的形式来构造文档之间的关系，可以在生活中假设，把我们人看做是一个实体【文档】，我们有很多属性【字段】，某些属性对我们本身来说是唯一的【一对一】，某些属性是可以同时拥有多个【一对多】，以此类推。即可按照这样的对象理念来创建相应的文档与其之间的关系。

### 一对一 (one to one)

一对一关系即指两个文档双方之间是互相唯一的。

例如：夫妻，一个丈夫只能有一个妻子，反之亦然。

```mysql
db.wifeAndHusband.insert([
    {
    	name : 'Jack',
    	husband : {
    		name : 'Swith'
    	}
    },
    {
    	name : 'Alan',
    	husband : {
    		name : 'Token'
    	}
    }
    
]);
```



### 一对多 (one to many)

一对多的关系即指一个文档拥有其他多个文档之间的关联，而其他多个文档同时仅仅只有这一个文档的关联。

前者：一对多 ( one to many )，后者：多对一 (many to one)。

> 例如：用户 -> 订单。
>
> 一个用户可以有多个订单【一对多】，而订单本身都只能属于一个用户【多对一】。

```mysql
# 一对多关系
# 用户【user】 -> 订单【orders】
use case;

show collections;

db.user.insert([
    { name : 'Jack' },
    { name : 'Swith' }
]);

db.user.find();

db.orders.insert([
    { id : 1, name : '苹果', user_id : ObjectId("5fd733b26ce8dbc2e98cbebb") },
    { id : 2, name : '香蕉苹果',  user_id : ObjectId("5fd733b26ce8dbc2e98cbebb") },
    { id : 3, name : '菠萝', user_id : ObjectId("5fd733b26ce8dbc2e98cbebb") },
    { id : 10, name : '笔记本电脑', user_id : ObjectId("5fd733b26ce8dbc2e98cbebc") },
    { id : 20, name : '华为 X10', user_id : ObjectId("5fd733b26ce8dbc2e98cbebc") },
    { id : 30, name : 'Vivo S7e', user_id : ObjectId("5fd733b26ce8dbc2e98cbebc") }
]);

# 查询每个用户的订单列表
var user_id = db.user.findOne({name : 'Jack'})._id;
db.orders.find({ user_id : user_id });
```



### 多对多 (many to many)

多对多的关系即指多个文档之间互相关联，一个文档可以与多个文档关联，而在其他文档内的关联，不仅仅只有这个文档。

> 例如：老师 -> 学生
>
> 一个老师可以有多个学生，而一个学生可以有多个老师。

```javascript
# 多对多关系
# 教师 -> 学生
use case;

db.teachers.insert([
    { name : '黄老师',job : '数学老师' },
    { name : '李老师',job : '语文老师' },
    { name : '何老师',job : '英语老师' }
]);

db.stus.find({});

db.stus.insert([
    { name : '小明', teachers : [{ tea_id : ObjectId("5fd803a4bd93235846ff2391")},{ tea_id : ObjectId("5fd803a4bd93235846ff2392")},{ tea_id : ObjectId("5fd803a4bd93235846ff2393")}] },
    { name : '小兰', teachers : [{ tea_id : ObjectId("5fd803a4bd93235846ff2391")},{ tea_id : ObjectId("5fd803a4bd93235846ff2392")},{ tea_id : ObjectId("5fd803a4bd93235846ff2393")}] }
]);

# 查询出 李老师的 学生
var tea_id = db.teachers.findOne({ name : '李老师' })._id;
db.stus.find({ "teachers.tea_id" : tea_id });
/*
{ 
    "_id" : ObjectId("5fd804c3bd93235846ff2398"), 
    "name" : "小明", 
    "teachers" : [
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2391") }, 
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2392") }, 
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2393") }
    ]
}
{ 
    "_id" : ObjectId("5fd804c3bd93235846ff2399"),  
    "name" : "小兰",  
    "teachers" : [
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2391") }, 
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2392") }, 
        { "tea_id" : ObjectId("5fd803a4bd93235846ff2393") }
    ]
}
*/

// 查询出 小明的 老师
var teacher = db.stus.findOne({ name : '小明' }).teachers;
var teaArr = [];
for(var i = 0; i < teacher.length; i++){
    teaArr.push(db.teachers.findOne({_id : teacher[i].tea_id}));
}
printjson(teaArr)
/*
[
    { "_id" : ObjectId("5fd803a4bd93235846ff2391"),  "name" : "黄老师",  "job" : "数学老师" }, 
    { "_id" : ObjectId("5fd803a4bd93235846ff2392"),  "name" : "李老师",  "job" : "语文老师" }, 
    { "_id" : ObjectId("5fd803a4bd93235846ff2393"),  "name" : "何老师",  "job" : "英语老师" }
]
*/
```

注意：**由于 `find()`  返回的是游标 Cursor对象【数组】，所以要想 .  单独操作一个文档，需要使用 `findOne()`。**

# 开发流程

### 实战开发流程

在一个最简单的项目开发初始，产品经理【PM】会与客户沟通确定客户的需求，完成基本的原型图，交给 UI 设计师美化、然后分别交给后端、前端开发人员，后端开发人员主要负责根据 需求 来设计数据库、确定功能模块、定义数据接口，而前端主要编写静态页面、请求接口、数据动态化。

如图：

![](MongoDB-media/开发流程.png)

### 数据库设计流程

根据UI设计稿：

1、确定功能模块所属集合

2、确定集合字段、关联等

```shell
UI 设计稿中每个展示内容对应一个字段
创建于字段
更新于字段
状态字段
...
```
