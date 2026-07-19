### 数据库简介

#### 分类

文件型数据库：Access、sqlite【常用于前端 app 数据的缓存存储与开发】

​	特点：

- 优点：
  - 将数据存储到文件当中，适合迁移，操作简单，倾向于面对数据量小的应用场景中。
- 缺点：
  - 不适合数据量大的应用场景，数据容易损坏，功能较少。

关系型数据库：SQLServer、Oracle、MySQL

​	特点：

- 优点：
  - 数据字段之间有关联、功能强大。适用于任何场景。
  - 由于数据之间牵扯关联，所以性能并不是最强大的。

分布式数据库：MongoDB【官方称为 文档型数据库】

​	特点：

- 优点：
  - 集群搭建分布式数据库与服务器，每台计算机都可作为服务器，且由于是分工，所以对于每台充当工作人员的服务器要求并不是很高，成本较低。
  - 数据库可以分布部署在多台服务器上。【大型网站的数据库都采用分布式数据库来分别存储不同的数据。】
  - 数据安全性高，数据可以备份在多个服务器上，当服务器奔溃时，安装新服务器可以同步数据备份。
  - 数据执行效率高，每台服务器部署的数据库分工不同，充分调动每台服务器的资源。
- 缺点：
  - 单机性能差。

NoSQL 非关系型数据库：memcache、Redis【自带分布式】

​	特点：

- 优点：
  - 没有复杂的数据关系，不使用 或部分使用 SQL 语法
  - 比较适用于 不需要业务简单的场景，例如缓存。
  - 由于数据结构简单，且支撑高并发，所以性能会很强。
- 缺点：
  - 由于没有强大的数据存储结构，所以不能承担重要的数据存储角色，主要用于边缘化的数据存储。

不同类型的数据库有着其不同的用处，所以通常在整个项目当中都会有以下数据库的使用场景：

主服务器数据库：MySQL、【穷人专属】、Oracle【有钱人专属】

- 存储核心数据

应用缓存、分担主服务器数据库的并发压力：Redis

- 缓存前后台交互临时用的部分边缘化数据，同时分担业务的数据访问，先经过缓存再去访问主服务器数据库，减轻主服务器的压力。

前台应用缓存：sqlite 

- 缓存一些用户临时使用过的边缘化数据，不需要访问主服务器数据库存储。

### MySQL 简介

MySQL数据库是一种小型的关系型数据库，一般用于java语言支持开发，在后期被Oracle 公司收购。

此程序的默认端监听口为 3306。

### SQL语言分类

SQL语言是专用于数据库操作的实现语言，类似于SQLserver ，MySQL，Oracle 等数据库都是使用SQL语言进行开发操作，只不过各自数据库使用的SQL语言有点小区别。

其中SQL语言又大致分类以下三类：

##### DDL

数据定义语言【Data Definition Language】 用来定义数据库结构：数据库：database ，表 table，列column 等。关键字：创建create ，修改alter。删除drop 等。

##### DQL 

数据查询语言【Data Query Language】用来查询数据库中表的记录。关键字：select ，show，from ，where 等。

##### DML 

数据操作语言【Data Manipulation Language】 用来对数据库中表的的记录进行更新。关键字：插入 insert 。删除 delete 。更新 update 等

##### DCL

控制用户权限。grant 授权用户，revoke 收权用户。

### MySQL 常规

#### 安装/卸载 MySQL 服务

cmd 命令下：

```shell
>mysqld --install # 安装 MySQL 服务端
```

```shell
>mysqld --remove # 清除MySQL 服务端
```

```shell
>kill-trem mysqld # 杀死mysql服务端
```

#### 启用/禁用MySQL服务

cmd 命令下：

cd 到 mysql 安装目录。如： C:\Program Files\MySQL\MySQL Server 5.5

```shell
> net start mysql # 启用 mysql服务
```

```shell
> net stop mysql  # 停止 mysql 服务
```

#### 初始化Mysql

第一次登录 Mysql 需要跳过权限验证才能进入 Mysql，从而使用 root 用户初始化密码。

1、跳过身份验证

```shell
>mysqld --user=mysql --skip-grant-tables --skip-networking
```

2、更新 root 密码

```shell
mysql>alter user 'root'@'localhost' identified by 'newpassword';
```

3、刷新权限

```shell
mysql>qflush privileges;
```

4、退出

```shell
mysql>quit
```

5、重启服务

```shell
>mysqld restart
```

6、登录

```shell
mysql -uroot -p"newpassword"
```

#### 登录/退出 MySQL

##### 登录 MySQL

```shell
> mysql -h127.0.0.1 -P3306 -uroot -p
```

参数说明：

- -h ：要连接的 MySQL 所处的域名。【可选】
- -P ：MySQL 应用程序所处的端口号。【可选】
- -u：要登录的 MySQL 用户。
- -p ：指定以输入密码的形式登录。

##### 退出MySQL

```mysql
mysql> quit;
mysql> exit;
```

以上两个命令均可退出 MySQL。

使用 mysql 数据库除了 在 cmd 交互环境下【REPL】输入命令之外。还可以通过链入外部 SQL 文件来执行 mysql 脚本。但是这种操作不能进行命令行的交互模式。

```shell
> mysql -uroot -p < C://1.sql
```

或者直接将 sql 文件拖入到mysql 的 cmd 命令窗口中。

#### MySQL 执行过程

MySQL 的组成主要分为 Server > Client > SQL 脚本。

- Server：mysqld MySQL 本地服务。

- Client：mysql MySQL 本地客户端

- SQL：要交给 MySQL 客户端执行的 SQL 脚本。

过程如图：

![](mysql-media/MySQL执行过程.png)

#### 查看 MySQL 版本

```shell
>mysql --version
# mysql  Ver 14.14 Distrib 5.5.60, for Win64 (AMD64)
```

```mysql
mysql>select version()
# 5.5.60
```

##### 帮助

```shell
>mysql --help
```

#### MySQL 自带系统数据库

MySQL 从 5.7 开始就会开始自带四个系统默认的数据库。可以通过 `show databases;` 命令来查看。如下：

![](mysql-media/系统默认数据库.png)

四个系统自带库为：`information_schema、mysql、performance_schema、sys`；
5.6版本自带的库为：`information_schema、mysql、performance_schema、test`。 

##### information_schema 数据库

​	information_schema提供了访问数据库元数据的方式。(元数据是关于数据的数据，如数据库名或表名，列的数据类型，或访问权限等。有时用于表述该信息的其他术语包括“数据词典”和“系统目录”。)
​	换句换说，information_schema是一个信息数据库，它保存着关于MySQL服务器所维护的所有其他数据库的信息。(如数据库名，数据库的表，表栏的数据类型与访问权 限等。) 在INFORMATION_SCHEMA中，有几张只读表。它们实际上是视图，而不是基本表。

##### mysql 核心数据库

mysql 的核心数据库，类似于 sql server 的master 表，主要负责存储数据库的用户、权限设置、关键字等mysql 自己需要控制和管理的信息。（常用的，例如在 user 表中修改 root 的密码）。

##### performance_schema 数据库

 主要用于收集数据库服务器性能参数。并且库里表的存储引擎均为PERFORMANCE_SCHEMA，而用户是不能创建存储引擎为PERFORMANCE_SCHEMA的表。MySQL5.7默认是开启的。 

##### sys 数据库

sys库所有的数据源来自：performance_schema。目标是把performance_schema的把复杂度降低，让DBA能更好的阅读这个库里的内容。让DBA更快的了解DB的运行情况。 

### 用户管理

MySQL 默认的最高权限用户是 root。当然我们也可以创建其他用户来进行管理其他数据库。

查看数据库用户及其权限：

```mysql
select * from mysql.user;
```

##### 创建用户

```mysql
create user "<用户名>"@"<host>" identified by "<密码>";
```

- host 参数理解：
  - host = 'localhost' 只有本机才能登录此用户。
  - host = 'ip' 只有指定 ip 地址才能登录此用户。
  - host = '%' 不限制 IP 登录。

##### 查看 mysql 初始的密码策略

```mysql
> show variables like 'validate_password%';
```

![](mysql-media/mysql 密码策略.png)

关于 mysql 密码策略相关参数；

- validate_password_check_user_name 　　　　验证用户名；

- validate_password_dictionary_file 　　　　指定密码验证的文件路径；

- validate_password_length  　　　　　　 固定密码的总长度；

- validate_password_mixed_case_count   整个密码中至少要包含大/小写字母的总个数；

- validate_password_number_count  　　 整个密码中至少要包含阿拉伯数字的个数；

- validate_password_policy 　　　　　　　 指定密码的强度验证等级，默认为 MEDIUM；

  -  0/LOW：　　　　只验证长度； 

  -  1/MEDIUM：　　 验证长度、数字、大小写、特殊字符； 

  -  2/STRONG：　　 验证长度、数字、大小写、特殊字符、字典文件； 

  - ```mysql
    set global validate_password_policy = LOW;
    # 设置 mysql 密码校验的强度验证为 只验证长度【最低】。
    ```

- validate_password_special_char_count　　　整个密码中至少要包含特殊字符的个数；

##### 删除用户

```mysql
drop user '<用户名>'@'<ip地址>';
```

##### 修改用户名

```mysql
rename user '<用户名>'@'<IP地址>' to '<用户名>'@'<IP地址>'
```

#### 密码操作

##### 修改密码

1、进入 mysql 

```mysql
set password for  <用户名>@localhost = password('<新密码>');
```

2、未进入 mysql，用 mysqladmin 指令

```shell
> mysqladmin -u<用户名> -p<旧密码> password <新密码>
```

3、用 update 编辑 user 表

```mysql
>use mysql;
>update user set password = password('<新密码>') where user = '<用户名>' and host = 'localhost';
> flush privileges; # 刷新权限（必须步骤）
```

4、通过 alter 关键字修改

```mysql
alter user root@localhost identified by '123456'; 
```

5、通过 update 编辑 user 表

```mysql
UPDATE user SET authentication_string= Password('yourpwd') WHERE User = 'root';
```

##### 忘记密码

1、关闭正在运行的 MySQL 服务。

2、打开 DOS 窗口，转到 mysql\bin 目录。

3、输入 mysqld --skip-grant-tables 回车。--skip-grant-tables 的意思是启动 MySQL 服务时跳过权限表验证。

4、再开一个 DOS 窗口（因为跳过权限验证的窗口已经不能动了），转到 mysql \bin 目录。

5、输入 mysql 回车，如果成功，会显示 mysql shell提示符 mysql>。

6、连接 mysql 数据库 ，use mysql。

7、修改密码：

```mysql
update user set password = password('<新密码>') where user = '<用户名>' and host = 'localhost';
```

8、刷新权限（必须步骤）：

```mysql
> flush privileges;
```

9、注销系统。再进入，使用用户名和刚才设置的新密码重新登录。

###### 跳过权限验证

在登录时，跳过权限验证，可以不用输入密码，从而进入 mysql，一般用于忘记密码操作。

```shell
mysqld --skip-grant-tables
```

###### 刷新权限

在对用户进行操作后，应该及时刷新用户数据。

```mysql
flush privileges;
```

### MySQL 字段类型

#### 数值类型

特性： insert 数据时，引号可加可不加。

##### 整型

| 类型名称     | 说明                              | 存储字节                | 存储范围               | 常用场景             |
| ------------ | --------------------------------- | ----------------------- | ---------------------- | -------------------- |
| TINYINT(3)   | 微整型                            | 占用 1 个字节（8 bit）  | -128~127               | 性别，以个数值判断时 |
| SMALLINT(5)  | 小整型                            | 占用 2 个字节（16 bit） | -32768~32767           |                      |
| MEDIUMINT    | 中整型                            | 占用 3 个字节           |                        |                      |
| INT(11)      | 整型                              | 占用 4 个字节（32 bit） | -2147483648~2147483647 | 编号，常规数值       |
| BIGINT       | 大整型                            | 占用 8 个字节           |                        | 天文数字运算         |
| Bool/Boolean | 布尔型【会被转换为 TINYINT 类型】 | 占用 1 个字节           | 1 / 0                  | true / false         |

##### 浮点数类型

说明：表示 小数点可以左右浮动变化。

| 类型名称     | 说明                                                         | 存储字节           | 存储范围 | 常用场景       |
| ------------ | ------------------------------------------------------------ | ------------------ | -------- | -------------- |
| FLOAT(m,d)   | 单精度浮点型。<br />- m : 表示数字总长度<br />- d ：表示小数位数<br />例如 ： float(5,2) 最大值为 999.99 | 占用 4 个字节      |          | 价格           |
| DOUBLE(m,d)  | 双精度浮点型。<br />- m : 表示数字总长度<br />- d ：表示小数位数<br />例如 ： double(5,2) 最大值为 999.99 | 占用 8 个字节      |          |                |
| DECIMAL(m,d) | 严格定点数型。小数点不可浮动。                               | 占用 m + 2 个 字节 |          | 价格，优惠数值 |

#### 日期类型

特性：必须加引号。

| 类型名称  | 说明                                       | 存储字节       | 存储范围                                        |
| --------- | ------------------------------------------ | -------------- | ----------------------------------------------- |
| year      | 年，YYYY                                   | 占用 1 个字节  | 1901 ~ 2155                                     |
| time      | 时分秒 ，HH:MM:SS                          | 占用 3 个字节  | -838:59:59~838:59:59                            |
| date      | 年月日，YYYY-MM-DD                         | 占用 3 个 字节 | 1000-01-01~9999-12-3                            |
| datetime  | 年月日时分秒，YYYY-MM-DD HH:MM:SS          | 占用 8 个字节  | 1000-0101 00:00:00 ~ 9999-12-31 23:59:59        |
| timestamp | UTC格式的年月日时分秒，YYYY-MM-DD HH:MM:SS | 占用 4 个字节  | 1970-01-01 00:00:01UTC ~ 2038-01-19 03:14:07UTC |

#### 文本类型

注意：一个中文 = 2 个字节。

| 类型名称   | 说明                                                         | 存储字节                   | 存储范围       |
| ---------- | ------------------------------------------------------------ | -------------------------- | -------------- |
| char(m)    | 固定短文本型，m为 0~ 255 的字节，可能产生空间浪费，操作速度相对较快。常用与存储一些固定长度的值。 | 占用 m 个字节              | 0~255          |
| varchar(m) | 可变长文本型，m 为 0~65535 的字节，在 m 的范围内，会随着值的长度而变化空间，不会产生空间浪费，操作速度相对较慢。 | 占用 m + 1   个字节        | 0~65535        |
| tinytext   | 短文本型                                                     | 占用 值的长度 +  2 个 字节 | 0~255          |
| text       | 长文本型                                                     | 占用 值的长度 + 2  个字节  | 0~65535 【2G】 |
| mediumtext | 很长文本型                                                   | 占用  值的长度 + 3 个字节  | 0~167772150    |
| longtext   | 超长文本型                                                   | 占用 值的长度 + 4 个字节   | 0~4294967295   |

#### 字节类型

| 类型名称     | 说明           | 存储字节                   | 存储范围     |
| ------------ | -------------- | -------------------------- | ------------ |
| tinybolb     | 短字节型       | 占用 值的长度 + 1 个字节   | 0~255        |
| bolb         | 字节型         | 占用 指定长度 + 2  个字节  | 0~65535      |
| mediumbolb   | 较大字节型     | 占用 值的长度 + 3 个 字节  | 0~167772150  |
| longbolb     | 长字节型       | 占用 值的长度 +  4  个字节 | 0~4294967295 |
| varbinary(m) | 可变长度字符串 | 占用 值的长度 + 1 个字节   | 0~m 个字节   |
| binary(m)    | 固定长度字符串 |                            | 0~m 个字节   |

### 编码集

编码集的作用：为了兼容各国不同语言在进行转码时【人类可识别字符 > 机器码】 能够互相兼容，避免解码时出现乱码问题。

#### 编码集种类

##### 英文字符

ASCII：美国标准编码集【26 个大小写字母+非法字符】，共包含有 128 个单位。

Latin-1：欧洲标准阿拉丁语言编码集，兼容 ASCII 编码集，共包含有 256 个单位。【MySQL 默认编码集，不兼容中文，所以出现中文乱码。】

##### 中文字符

GB2312：最初的中文编码集，共包含有 6 千多个汉字单位，兼容 ASCII 码。

GBK：现最常用的 中文编码集，共包含有 两万多 个汉字单位，兼容 GB2312。

BIG5：台湾繁体字编码集。

##### 国际编码集

Unicode：兼容各国主流语言的编码集，也是最常用、最标准的编码集。

Unicode 按照位不同，划分为 UTF-8、UTF-16、UTF-32  三种常用编码集。



#### MySQL 客户端编码设置

**MySQL 的编码集设置是从 Client > Database > Table > 字段 的层次进行设置的。**

MySQL 客户端的编码集设置，主要有两种方式。如下：

##### 1、 my.ini 配置文件【永久】

作用：用于在 mysqld 服务开启时读取的用户配置文件，在其中可设置 mysql 的可同时连接次数，默认编码集等。

**注意：default-character-set=UTF8，【在 my.ini 中 UTF-8 要写成 UTF8，否则会运行报错。】**

如：

```shell
[client] # 客户端配置

# mysql 客户端连接的端口
port=3306

[mysql] 

# mysql 客户端使用的默认编码集，为避免中文乱码问题，建议在设置编码时，将默认字符集设置为 GBK。【如果数据库表中建立的字符集是其他的，则按需更改】
default-character-set=GBK

[mysqld] # 服务配置

# 监听的 mysql 端口
port=3306

# 安装目录路径，所有路径通常都是相对于此来解析的。
basedir="C:/Program Files/MySQL/MySQL Server 5.5/"

# 数据库根目录路径
datadir="C:/ProgramData/MySQL/MySQL Server 5.5/Data/"

# 创建数据库或表时引用的默认字符集，并且没有定义字符集。
# 注意:此处不需要再加  character-set-server=utf8 否则会报出 Character set 'utf8' is not a compiled character set and is not specified 错误。
# character-set-server=utf8

# 默认解析引擎。
default-storage-engine=INNODB
```

##### 2、SET NAMES UTF8 【临时】

作用：**临时设置全局编码集**

还有一种方法就是通过在 SQL 执行的时候，通过输入命令 ：

```mysql
SET NAMES UTF8;
```

它相当于下面的三句指令：

```mysql
SET character_set_client = utf8; #客户端编码集

SET character_set_results = utf8; #SQL 结果编码集

SET character_set_connection = utf8; #SQL 连接编码集
```

缺点：这种方式只是临时的，一旦 mysqld 服务重启，再读取一次 my.ini 文件，那么还是会按照 my.ini 文件中的配置来进行编码设置。

##### 3、针对性设置编码集【临时】

如果仍有某些编码不符合，可以检查 my.ini 文件，或者输入以下命令针对性处理：

```mysql
set character_set_client = utf8;

set character_set_server = utf8;

set character_set_connection = utf8;

set character_set_database = utf8;

set character_set_results = utf8;

set collation_connection = utf8_general_ci;

set collation_database = utf8_general_ci;

set collation_server = utf8_general_ci;
```

#### database 编码集设置

该语句会针对某个已创建的数据库修改其编码集。

```mysql
alter database <数据库名> character set utf8;
```

#### table 编码集设置

该语句会针对某个已创建的表修改其编码集。

```mysql
alter table <表名> character set utf8;
```

#### 字段编码集设置

该语句会针对某个已创建的表字段修改其编码集。

```mysql
alter table <表名> modify <字段名> <字段类型> CHARACTER SET utf8;
```

#### 查看库表编码集

1、查看 MySQL 全局编码集。

```mysql
show variables like '%char%';
```

**该结果查询的是整个 MySQL 各类型的全局编码集。**

查询如图：

![](mysql-media/全局编码集.png)

2、查看数据库编码集。

```mysql
show variables like 'character_set_database'; -- 查看数据库的编码集
```

**该结果查询的是每次创建 database 时设置的默认编码集。**

查询如图：

![](mysql-media/数据库默认编码集.png)

### 库操作命令

##### 创建数据库

```mysql
create database IF NOT EXISTS <库名> ([character set ] | [charset] UTF8);
# 创建数据库的同时指定默认编码集。
```

**IF NOT EXISTS ：如果不存在的话。**

**([character set ] | [charset] UTF8); 可选，用于指定默认编码集。**

##### 删除数据库

```mysql
drop database <库名>;
```

##### 更换数据库

```mysql
use <库名>;
# 更换到指定数据库使用。
```

##### 查看数据库

```mysql
show create database <库名>; 
# 查看指定库结构信息。
```
```mysql
select database();  
# 查看当前正在使用的数据库，如果没有使用 use ，则为 null。
```

```mysql
show databases; 
# 查看系统下的所有数据库
```

### 表操作命令

##### 创建表

```mysql
create table 表名(
    字段名 字段类型 约束类型  ...
)ENGINE=InnoDB AUTO_INCREMENT= 6 DEFAULT CHARSET=gbk;  
# 创建表
```

- **ENGINE=InnoDB：创建表时，使用解析的默认引擎。**
- **DEFAULT CHARSET=gbk ： 该表使用的默认字符集。**
- **DEFAULT CHARACTER UTF8; 该表使用的默认字符集。**
- **AUTO_INCREMENT = 1; 该表的 Primary key 每次增值。**

注：数据的注释：使用**comment**声明  '注释内容'。

如：

```mysql
create table innerdb(
	id int primary key auto_increment comment '编号',
    fname varchar(20) defualt '黄' not null comment '姓名'
)engine = innodb auto_increment = 1 default character = utf8;
```

##### 删除表

```mysql
drop table <表名>;
# 删除指定表。
```

##### 查看表

```mysql
show tables;
# 查看该数据库下的所有表：
```

```mysql
desc <表名>;
# 查看表的字段结构信息。
```

```mysql
show create table <表名>;
# 查看表的结构。
```

##### 修改表

修改表名：

```mysql
rename table <表名> to <新表名>;
# 修改指定表名为新表名。
```

修改表的引擎和字符集：

```mysql
alter table <表名> engine = innodb/myisam charset = 【字符集】
```

#### 表字段操作

##### **添加一列字段值**

~~~mysql
alter table <表名> add <字段名>  <字段类型> <约束>;
~~~

##### 在表的最前面添加一列字段值

```mysql
alter table <表名> add <新字段名>  <字段类型> first;
```

##### 在表的最后面添加一列字段值

```mysql
alter table <表名> add <新字段名>  <字段类型>  after;
```

##### **修改表中的已有列的类型，长度， 及约束**

~~~mysql
alter table <表名> modify <字段名>  <字段类型>  <约束>;
~~~

##### **修改表中指定的字段名**

~~~mysql
alter table <表名>  change <旧字段名>  <新字段名>  <字段类型>  <约束>; 
~~~

##### **删除表中指定的列**

~~~mysql
alter table <表名> drop <字段名>;
~~~

##### **修改表的字符集**

~~~mysql
alter table <表名> character set 【字符集】;
~~~

### 约束类型

约束的作用是为了能够保证表中数据的完整性和有效。

约束实际上是表中的限制条件，对某个字段的数据插入进行制约。

约束类型共分为以下几种：

#### 主键约束

**PRIMARY KEY ：一张表必须有且仅有一个 PK  主键，如果表没有主键，则该表无效。**

表中的某个字段添加上主键约束后，该字段为主键字段，主键字段中出现的每一个数据都叫主键值。

##### 主键约束与 NOT NULL UNIQUE 区别

```tex
给表中某个字段添加主键约束后，该字段不可重复也不可为空，效果与 `not null unque` 约束相同，但是本质不同，主键约束除了可以做到 `not null unique` 之外，还会默认添加一个 `索引——index`。
```

约束的定义又分为以下形式：

##### 单一主键

列级定义【在列中定义主键】

```mysql
create table emp(
  id int primary key # id 字段为 emp 表的主键。
);
```

表级定义【在表的最底层定义主键】

表级定义：**在表的最底层通过 `constraint` 关键字来为某个字段约束起名字，方便以后可以通过这个名字来删除这条约束。**

##### constraint

```mysql
create table emp(
	id int,
    constraint emp_id_pk primary key (id) 
    # id 字段为 emp 表的主键。
);
```

##### 复合主键

复合主键：**指的是以表级定义的形式为表设定一个主键，同时作用到多个字段。**

```mysql
create table emps(
	id int,
    userid int,
    primary key(id,userid)
    # id、userid 都作为 emps 表的主键存在。
);
```

##### auto_increment

在 MySQL 中提供了一个自增的数字关键字，专门用来生成主键值，主键值不用用户维护，自动生成，默认自增数从 1 开始，以 1 递增。 

###### 特点

- 字段值为Null时，会自动赋值，
- 以表中出现过的最大值的基础上+1，

- delect 关键字 删除行后增值不变，

代码示例：

```mysql
create table emps(
	id int primary key auto_increment # 自增主键列。
);
```

也可以通过在建表的时候，自定义自增列的自增值。

```mysql
create table emps(
	id int primary key auto_increment
)ENGINE = InnoDB AUTO_INCREMENT = 3 DEFAULT CHARACTER = UTF8;
# 表示该表的自增列每次自增 +2 
```

#### 唯一约束

UNIQUE：唯一性约束，使字段值具有唯一性，不可重复，但可以为 null。

```mysql
create table ins(
	pr_id int unique # 此字段的值唯一，该表的此字段不可同时出现相同的值。
);
```

##### 表级定义约束

表级约束：指的是在一张表中对多个字段进行统一设置约束，且表级约束可以作用于联合约束。

```mysql
create table ins(
	pr_id int,
    unique(pr_id) # 此字段的值唯一，该表的此字段不可同时出现相同的值。
);
```

##### 联合定义约束

联合约束：表示两个或以上的字段同时与另一条记录相等时，则会报错。

```mysql
create table ins(
    pr_name varchar(20),
	pr_id varchar(20),
    unique(pr_name,pr_id) # 此字段的值唯一，该表的此字段不可同时出现相同的值。
);
```

也就是说，如果在插入数据时，pr_name 和 pr_id 已经有相等的记录了，此时则不可再插入相等的数据了。

###### 表级联合定义约束

```mysql
create table ins(
	pr_name varchar(20),
    pr_id varchar(20)
    constraint ins_name_unique unique(pr_name,pr_id)
);
```

#### 非空约束

NOT NULL：要求被约束的字段不可为空。

```mysql
create table ins(
	name varchar(20) not null # 此字段必须插入值。
);
```

#### 检查约束

CHECK：规定某个字段只能插入自定义规定的值。

MySQL 如今不支持检查约束，因为检查约束再插入数据时，会对表中的字段以及要插入的值进行检测，检测是否允许插入，若不允许再通过MySQL服务器返回相关错误，比较消耗 MySQL 服务器性能。

```mysql
create table user(
	sex char(2) check sex = '男' or sex = '女'
    # 检查约束，规定 sex 字段只能插入 男 or 女 两个值。
);
```

#### 默认约束

DEFAULT：规定被约束的字段的默认值。

在插入数据时，如果没有给定默认约束字段值，那么字段将使用 DEFAULT 规定的默认值。

```mysql
CREATE TABLE ins(
  id INT PRIMARY KEY AUTO_INCREMENT COMMENT '编号',
  pr_name varchar(20) default '测试'
    # 规定 pr_name 字段的默认值为 '测试'
);
```

注意：在 insert 数据时，如果想要给定该字段默认值，则可以插入 DEFAULT 关键字。

```mysql
insert into ins values(1,default);
# 规定 pr_name 字段使用默认值 '测试' 作为此次插入的数据。
```

#### 外键约束【FK】

外键是用于描述多个表之间数据的关系，外键的特点：

- **从表外间的值是对主表主键的引用**

- **从表外键类型，必须与主表主键类型一致**
- **从表 > 主表：`多对一关系` 。一个表中可以有多个外键【与主键不同】**

使用**foreign key** 声明，如：

**`注意：foreign key 引用的必须是 Primary key 主键 或 UNIQUER 唯一键。`**

**`【因为 FK 主键与 UNIQUE 都可以算是一个字段的索引】。`**

##### 表内约束

```mysql
CREATE TABLE inss(
    id INT PRIMARY KEY AUTO_INCREMENT,
    userId INT ,
    FOREIGN KEY(userId) REFERENCES ins(id) 
    # userId > ins主表的 id 字段，inss【从表】 > ins 【主表】 
);
```

##### 表外约束

~~~mysql
alter table <表名> add constraint (外键名) foreign key(从表外键) references 主表(主表外键)。
# 其中外键名称一般使用 FK 为后缀命名。
~~~

##### **删除外键**

~~~mysql
ALTER TABLE <表名> DROP FOREIGN KEY <外键名称>;
~~~

注意事项：

**如果想删除外键的数据，必须先将从表外键与主表主键之间关联之后产生的数据删除之后才能删除相应的外键字段。**

1、主表不能删除从从表已经引用的记录。

2、从表外键不能添加主表中不存在的记录作为数据存储。

~~~mysql
一对一关系：

原则：

外键唯一：外表的主键与从表的主键都是唯一约束，形参主外键关系，外键必须唯一  unique。

外键是主键：主表的主键和从表的主键形参主外键关系。
~~~

##### 关闭外键约束

如果想要删除有外键约束的列数据，由于外键引用着其他表的主键，一般不可删除，但是可以通过以下方式删除：

先关闭数据库的外键约束功能、以删除有外键约束的表数据

```mysql
SET FOREIGN_KEY_CHECKS=0;
```

【这时可以删除有外键约束的表的数据了】

之后启用数据库的外键约束功能

```mysql
SET FOREIGN_KEY_CHECKS=1;
```

查看当前外键约束功能状态，0 表示关闭，1表示启用

```mysql
SELECT  @@FOREIGN_KEY_CHECKS;
```

删除指定表中的外键

```mysql
ALTER TABLE Course_grade DROP FOREIGN KEY 外键名称;
```

查看当前数据库的表外键约束【根据外键名称查询】

```mysql
SELECT * FROM information_schema.KEY_COLUMN_USAGE WHERE CONSTRAINT_NAME='外键名称'
```



### 增删改查

#### 插入记录insert

~~~mysql
insert into 表名（字段1,2,3，..） values (值1，2,3,..)
~~~

~~~mysql
insert into 表名 values(值1,2，3...)
~~~

注意：插入相应值的时候，字符串和日期使用单引号标明。

```mysql
insert into 表名 values(值1,2，3...),values(值1,2，3...)...;
# 注意：建议不要使用这种方式插入数据，此方式会避开约束。
```

#### **更新记录update**

~~~mysql
update 表名 set 字段1=字段值1... 【 where 条件=...】 
~~~

#### 删除记录

~~~mysql
delete from 表名 [ where ] 条件=...
~~~

##### 自增数值清零truncate

使用truncate关键字来完成，具体格式：

```mysql
truncate table 表名;
```

##### delete 与 trancate 的区别

~~~
删除方式：
delete 删除是一条一条的删除记录，数据可找回，且不清空auto_increment数据记录
truncate table 表名：直接将表摧毁，重新建立此表，会清空auto_increment数据记录，重零开始。
事务方面：
	delete 可配合事务，通过回滚事务可将删除的数据找回。
	truncate 删除的数据找不回。
~~~



### 基本查询操作

#### 简单查询

~~~mysql
select * from 表名 【 where 】 条件= ..；
~~~

#### 别名 as

当操作的对象过多时，使用 as 可以让字段或者表取一个别名进行操作。

~~~mysql
select pname as name  from 表名;
# 此关键字可省略为空格。
~~~

后期在操作表的时候，可以通过别名来操作该表。

#### 清除重复distinct

使用查询时可使用 distinct【字段】 关键字去除表中的重复数据显示。 

~~~mysql
select distinct *  from  表名;
~~~

#### 字段增值显示

在Mysql中，想让指定字段在查询时加上或减去指定的数来显示，可以直接使用运算符进行增减值。如：

~~~mysql
select panme+1 from 表名;
~~~

#### 条件查询

##### where 条件设定符

~~~
>，<, =, <=,>= <>; 大于 小于 等于 小于等于 大于等于 不等于
~~~

##### like  模糊查询

一般模糊查询使用 占位符 _  以及 % 代表任意一个字符。

如：

~~~mysql
select * from 表名 where panme like '%新%'；
#查出左右为任意字符中间字符为  新 的数据信息。
~~~

##### in 范围设定

in 的作用是指定查询数据的条件范围。

~~~mysql
select  * from 表名  where price in (125,251,22);
# 查出价格在125.251.22之间的数据信息。
~~~

##### 条件查询运算符

![](mysql-media\条件查询运算符.png)

#### 排序order by

~~~mysql
使用 order by  可以让所查询出的数据按照升序 asc | 降序 desc 进行排列 
注意：order by 必须放在条件之后才能生效。
如： select * from  表名 where pname like '%新%' order by pricr asc;
按照价格的升序将查询出的数据进行升序排序。
~~~

#### 分组查询 group by

~~~mysql
分组查询指的是查询的数据按照指定对象进行分组之后再进行条件查询的结构化查询机制。
使用 group by 进行分组表明。 
注意：当分组查询中group by 后面还有条件则不能使用where  要使用having进行条件约束。 如：
select avg(price) from 表名  group by pname having avg(price) >=2000;按照姓名进行分组，并查询出价格的平均数大于等于20000的信息。
也就是指将姓名与价格平均数作为一组，查询出价格大于20000的姓名以及相应价格。
~~~

#### Limit 分页查询

Limit关键字的作用是规定数据库表的显示形式变成按页显示，其中页的范围由规定行数决定。比如: 将表分成 3 页， 每页 显示 5 行。就会将表分成 以5 行为单位的页进行显示。其中页数规范，是从0 开始的，所以在设定显示起始页时要-1；如：

~~~mysql
select * from emp limit 2,5;  将emp 表的数据，以5行为一页进行分割显示。显示的起始页为第2页。
~~~

### 复杂查询操作

#### 子查询

子查询指的就是将一条select 语句查询出的结果作为另一条select 查询语句的参数条件进行查询，一般子查询都会运用到联合查询，就是通过声明主从表的主外键关系进行关系确定，查询指定的字段信息。

```mysql
select * from emps where name = (select emp_name from emps where e_id = 1);
# 将 select emp_name from emps where e_id = 1 查询出的结果作为条件提供给其他语句查询。
```

#### 连接查询

连接查询指的是将多个表之间的信息一起查询。如：

~~~mysql
select  * from A，B； 但是使用此命令查询多个表之中的信息，会变成查询多个表所包含的所有列数内容的乘积。
~~~

#### inner join 内连接查询

在想要通过多个表主外键关系对表中信息实现综合查询时，可以使用内连接查询来完成。通俗理解：内连接查询就是依靠主表主键与从表外键之间的关系，将两张表连接起来共同执行同一个查询命令，并且将两个表之间主外键关系的字段信息依次显示。其中，内连接查询分为  **隐式内连接**   和   **显示内连接** 两种查询方式。

显示内连接，使用inner join .. on ..关键字 来完成主从表之间的关系连接。其中inner可以省略。如：

~~~mysql
select  * from  A inner join B on A表的主[外]键 = B表的主[外]键;
此句查询命令的意思是指将AB两张表通过主外键连接关系，再一起执行 select * from 此查询命令。
~~~

隐式内连接 ，隐式内连接与显示内连接有很大区别，隐式内连接不必使用 inner join .. on 关键字 ，与平常的查询方式一致，只需要为 要执行内连接的表起别名，使用 别名操作即可。如：

~~~mysql
select  * from  A a , B b where a.id = b.iid;
起别名的意义在于代替对象操作。
~~~

#### left join 左外连接查询

左外连接查询使用 left out join ， 来完成，其中 out 可以省略。左外连接查询指的就是将左表【一般指主表】中的全部包括没有与 右表发生交集【主外键关系】的数据全部查询出来，但是不查询右表的数据。

~~~mysql
select * from A a left [out] join B b where a.id=b.iid;
将A表的所有与B表有主外键关系的数据，以及没有发生任何关系的数据全部查询出来。
~~~



#### right join 右外连接查询

右外连接查询使用 right out join ，来完成，其中 out可省略。 右外连接查询盒子的是将右表【一般指从表】中的全部包括没有与左表发生交集的数据全部查询出来，但是不查询左表的数据。 

~~~mysql
select * from A a right [out] join B b where a.id=b.iid;
将A表的所有与B表有主外键关系的数据，以及没有发生任何关系的数据全部查询出来。
~~~

![](mysql-media\05_内连接和外连接区别.bmp)

**注意：在查询的时候关系表其实就是起到承上启下的作用，然后再通过外连接来决定查询的结果集的数据倾向**

### 函数

MySQL 数据库提供了很丰富的函数。包括数学函数、字符串函数、日期与时间函数、条件判断函数、系统信息函数、加密函数、格式化函数等。通过这些函数，可以简化SQL操作。

#### 数值函数【聚合函数】

在执行 SQL 操作的过程中，我们有时候会需要对表中列的数据进行一些计算，也就是在查询的同时计算列数据的结果，这时候就可以用到聚合函数来实现。

**聚合函数会对一个组进行计算并返回单个值。**

MySQL 提供了许多聚合函数。如下：

以下聚合函数都会要求给定一组列来进行计算，并得出结果：

| 聚合函数名     | 描述                              | 使用                              |
| -------------- | --------------------------------- | --------------------------------- |
| **sum()**      | 计算出指定列的**总和**            | select sum(*) from emp;           |
| **avg()**      | 计算出指定列的**平均值**          | select avg(*) from emp;           |
| **max()**      | 计算出指定列的**最大值**          | select max(*) from emp;           |
| **min()**      | 计算出指定列的**最小值**          | select min(*) from emp;           |
| **count()**    | 计算出指定列的**个数**            | select count(*) from emp;         |
| **abs(x)**     | 返回 X 参数的**绝对值**           | select abs(-32);                  |
| **mod(n,m)**   | 返回 n 被 m 整除的**余数**        | select mod(1,2); == select 1 % 2; |
| **ceiling(x)** | 返回**不小于 x 参数的最小整数值** | select ceiling(3);                |
| **round(x)**   | 返回 x 参数**四舍五入后的整数值** | select round(1.23);               |

**注意：聚合函数不计入null值，也就是不会把 null 算入。**

#### 字符串函数

字符串函数用于对传入的 str 字符串进行操作。

**注意：传入的 str 参数，如果是 0 则返回 0，如果是 null 则 返回 null。**

| 函数名                           | 描述                                                         | 使用                                        |
| -------------------------------- | ------------------------------------------------------------ | ------------------------------------------- |
| **ASCII(str)**                   | 将参数 str **转化为相应的 ASCII 码数值**。                   | select ascii('a'); > 97                     |
| **length(str)**                  | 返回参数 str 字符串的**长度**                                | select length('huang');                     |
| **concat(str1,str2...)**         | **合并**所有传入的 str1、str2..参数并返回                    | select concat('a','n');                     |
| **locate(substr,str)**           | **返回子串 substr 在 str 字符串中第一次出现的位置**，如果 substr 不在 str 内，则返回 0. | select locate('a','abc');                   |
| **instr(str,substr)**            | **返回子串 substr 在 str 字符串中第一次出现的位置**，如果 substr 不在 str 内，则返回 0. | select locate('a','abc');                   |
| **left(str,len)**                | 返回字符串 str **左边的第 len 个**字符。                     | select left('abca','a');                    |
| **right(str,len)**               | 返回字符串 str **右边的第 len 个**字符。                     | select left('abca','a');                    |
| **substring(str,pos)**           | 从字符串 str 的 **pos 位置截取一段字符串**返回。             | select left('abca',3);                      |
| **trim(str)**                    | 返回被**截取前后缀**字符的字符串 str                         | select trim('bar');                         |
| **ltrim(str)**                   | 返回被**截取前缀**字符的字符串 str                           | select ltrim('bar');                        |
| **rtrim(str)**                   | 返回被**截取后缀**字符的字符串 str                           | select rtrim('bar');                        |
| **replace(str,from_str,to_str)** | 返回 str 字符串，**其中的 from_str 字符 被 to_str 代替**     | select REPLACE('sss.mysql.com', 's', 'Ss'); |
| **repeat(str,count)**            | **返回复制 count 次数的 str 字符串**                         | select repeat('a',3);                       |
| **reverse(str)**                 | **颠倒 str 字符串的顺序**并返回                              | select reverse('huang');                    |

#### 时间与日期函数

时间与日期函数，用于进行时间计算。

| 函数名               | 返回类型                   | 描述                                                         | 使用                    |
| -------------------- | -------------------------- | ------------------------------------------------------------ | ----------------------- |
| **dayofweek(date)**  | int                        | **返回 date 日期的星期**（1 = 星期天，2=星期一.... 7 = 星期六） | select dayofweek(now()) |
| **weekday(date)**    | int                        | **返回 date 日期的星期**（0 = 星期天、2 = 星期一...6 = 星期六） | select weekday(now())   |
| **dayofmonth(date)** | int                        | **返回date日期的所处月份** （1 - 31）                        | select dayofmonth(now)  |
| **dayofyear(date)**  | int                        | **返回 date 日期处于今天第几天** （1 - 366）                 | select dayofyear(now()) |
| **month(date)**      | int                        | **返回date日期所处的月份** （ 1 -12）                        | select month(now())     |
| **dayname(date)**    | varchar                    | **返回 date 日期的所处星期名**                               | select dayname(now())   |
| **monthname(date)**  | varchar                    | **返回 date 日期的所处月份名**                               | select monthname(now()) |
| **quarter(date)**    | int                        | **返回 date 日期所处的季度**（1 春天 、2 夏天、3 秋天 、4 冬天） | select quarter(now())   |
| **week(date,first)** | int                        | 对于星期天是一周的第一天的地方，有一个单个参数，返回date的周数，范围在0到52。2个参数形式WEEK()允许你指定星期是否开始于星期天或星期一。如果第二个参数是0，星期从星期天开始，如果第二个参数是1，从星期一开始。 | select week()           |
| **year(date)**       | int                        | **返回date 所处的年份**（1000 - 9999）                       | select year(now())      |
| **hour(time)**       | int                        | **返回 time 的所处的小时**（0 - 23）                         | select hour(now())      |
| **minute(time)**     | int                        | **返回 time 所处的分钟**（0 - 59）                           | select minute(now())    |
| **second(time)**     | int                        | **返回 time 所处的秒**（0-59）                               | select second(now())    |
| **curdate()**        | YYYY-MM-DD                 | **返回当前年月日**                                           | select curdate()        |
| **curtime()**        | HH:MM:SS                   | **返回当前时分秒**                                           | select curtime()        |
| **now()**            | DATETIME YY-MM-DD HH:MM:SS | **返回当前系统的时间值**                                     | select now();           |



#### 条件判断函数

条件判断函数也叫控制流程函数【if else】 ，用于编写复杂的SQL语句。

| 函数名                | 描述                                                         | 使用                                                         |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **ifnull(exp,else)**  | **如果exp 表达式不成立**，**则返回给定的 else 参数，否则返回 exp 表达式执行的结果** | ifnull(max(id)+1,1);如果max(id)+1 表达式不成立 【没有值】，则返回  1 |
| **strcmp(str1,str2)** | 如果 **str1 > str2 返回 1**，**str1 = str2 返回 0，str1 < str2 返回 -1** | select strcmp('2','1');  => 2 > 1 返回 1                     |



#### 系统信息函数

返回 mysql 数据库系统的相关信息。

| 函数名                                                       | 描述                                                      | 使用                     |
| ------------------------------------------------------------ | --------------------------------------------------------- | ------------------------ |
| **version()**                                                | 返回 mysql 的**版本**                                     | select version();        |
| **connection_id()**                                          | 返回当前 mysql 服务的**连接次数**                         | select connection_id();  |
| **database()**                                               | 返回当前使用的**数据库**                                  | select database()        |
| **schema()**                                                 | 返回当前使用的**数据库**                                  | select schema()          |
| **user()、<br />system_user()、session_user()、<br />current_user()、<br />current_user** | **获取用户名**                                            |                          |
| **charset(str)**                                             | 返回参数 str 的字符集，一般为当前 mysql系统的默认字符集。 | select charset(str);     |
| **last_insert_id()**                                         | **返回 aotu_increment 最后生成的 ID 值。**                | select last_insert_id(); |

#### 加密函数

加密函数是MySQL 中用来对数据进行加密的函数。因为数据库中有些敏感的数据不希望被别人看到，就通过加密的方式使数据看起来是乱码的形式。如下：

| 函数名                         | 描述                                                         | 使用                                     |
| ------------------------------ | ------------------------------------------------------------ | ---------------------------------------- |
| **password(str)**              | 对 str 字符串进行加密，**主要用于对用户的密码进行加密。**    | password('abc')                          |
| **md5(str)**                   | 对 str 字符串进行加密，**主要用于普通的数据加密。**          | md5('abc')                               |
| **encode(str,pswd_str)**       | 使用 str 字符串来加密 pswd_str 字符串。加密的结果是一个二进制数，必须使用BLOB 类型来保存它。 | encode('str','123')                      |
| **docode(crypt_str,pswd_str)** | 该函数可以使用字符串 pswd_str 为crypt_str 解密。crypt_str 是经过 encode() 加密后的二进制数据。字符串 pswd_str 应与 encode 时的 pswd_str 是一致的。 | select decode(encode('abc','123'),'123') |

#### 其他函数

改变字符集的函数：

```mysql
convert(s USING cs);
```

该函数将字符串 s 的字符集变成 cs；【不改变系统字符集】。

```mysql
select charset('ABC'),charset(convert('ABC' using gbk));
```

![](mysql-media/字符串改变字符集.png)

## 事务


#### 什么是事务？

数据库的事务指的是多条SQL命令【组成单元】一起执行一件事物，并相同执行，相同完成。

事务的范例就好比转账，双方一个转钱，一个收钱，一个账户在少钱，一个账户在多钱，这整个流程当中都是一个事务操作完成的。

可以说为了平衡数据的正确性，事务中要么每个SQL语句的组成单元都同时成功，要么都同时失败回滚。而事务的操作过程可以更确保的将非事务性的逻辑工作单元内的所有操作都成功完成，否则就不会更新面向数据的资源。

事务就是一个一些逻辑工作单元的组成体。

#### Mysql的事务

在Mysql数据库当中，事务是默认的，指默认一条SQL语句就是一个事务，并且默认开启自动提交事物。也就是说其实每写的每条单独的SQL语句都是一个事务执行。

#### Start transaction 【显示开启事务】

此SQL指令的作用在于手动开启一个自定义显示事务，使用此命令开启一个事务之后可以对一个工作单元输入多条SQL语句并一起执行。

所谓的显示开启事务指的是，因为Mysql默认的一条SQL语句都是一个隐式事务，隐式事务只要回车就能更新数据到真正的数据库磁盘当中，但是隐私事务也只能支持一条单个的SQL语句，而想要同时执行多条SQL语句就需要使用start transaction语句进行显示开启事务功能，当显示开启事务之后，就需要手动进行提交事务。

#### commit【提交事物】

在使用start transaction 开启一个事务操作之后，写完事务的SQL语句组成就需要对其事务进行一个命令处理，使用commit语句 表示要将当前开启并写入的所有SQL语句合并成一个事务提交给服务器，结束此事务的输入组成。

从 开启事务 到 提交事物 的过程当中所有输入的SQL语句都被认为是有效的，会真正的更新数据库。

#### rollback【回滚事物】

rollback 此SQL语句代表从开启事务到回滚事物的过程当中所有写入的SQL语句都是无效的，不会执行更新信息到数据库当中，并且如果在开启事务之后没有针对写入的SQL语句做出提交或回滚操作会默认认为此事务是回滚的。	

需要注意的是:虽然对显示开启事务的SQL语句没有做出回滚以及提交事物操作的事物语句会暂时性的写入到Mysql的表当中，但是其其实写入的并不是真正的数据库磁盘，而是先写入其日志文件当中进行缓存，是一条假数据，并不会更新真正的数据库信息，当再次开启Mysql时此事务插入的数据并不会存在。

#### 设置事物节点

​	rollback 语句是将事务中的所有语句都回滚，让其全部的SQL语句作用无效，而当事务当中的部分SQL语句可能有用的时候，就需要进行设置节点，节点也叫保存点，就好比虚拟机当中的快照类似，设置节点的部分事务会保存下来，以便下一次执行回滚操作时可以指定回滚到什么位置。

~~~mysql
savepoint 设置事物当中的某端内容为一个节点
~~~

代码示例：

~~~mysql
start transaction;//开启显示事务
insert into a values(1,2,3);
insert into a values(4,4,5);
savepoint a; //在此处设置一个节点，暂时保存此节点之前的数据库SQL操作。
insert into a values (6,7,8);//此操作由于rollback回滚到之前位置了，此处会被取消
rollback a;  //利用rollback 语句回滚到指定的节点名位置上，使用节点保存的数据库SQL操作。
end //结束事务。
~~~

由此可以看出，节点通过名称来命名 以指定当前节点保存的位置。

且savapoint 节点操作可以配合rollback 语句进行使用，利用rollback的回滚特性，配合节点能回滚到指定的位置当中，继续使用节点之前的SQL操作，而回滚之后的SQL操作则会被取消。

​	节点的个数没有限制。

**需要注意的是 savapoint 节点的设置必须要在事务commit提交之前进行，如果事务提交了，之后设置多少个节点都是无效的，而如果没有手动设置commit提交事务，而是exit退出了，那么会自动提交事务，节点照样废除。**

查看数据库自动提交状态

```mysql
show variables like "%autocommit%"
```

### 事务的特性【ACID】

1）原子性(Atomicity)：指的是事务是一个不可分割的工作单位，事务中的操作要么都发生，要么都不发生。事务是在操作数据库的工作单元之中最小的一个。

2）一致性(Consistency)：指的是，一个事务当中，事务前后的数据必须保持一致。

3）隔离性(Isolation):指 的是在还没有真正提交的多个事务当中是不能产生任何关系的，多个用户并发访问数据库时，一个用户的事务不能干涉到另一个用户的事务当中。多个并发事务之间要相互隔离。

4）持久新(Durability)：指的是一个事务一旦被提交，就会真正的写入到数据库当中对数据库中的数据产生影响，【没提交之前数据是暂时存储在数据库的日志文件当中缓冲】并且是永久性的，即使后期数据库毁坏都不会影响。

如果事务没有隔离性此特性的存在就会引发许多的问题。如：

#### 并发访问问题

当事务没有隔离性的特性规范，多个用户并发访问同一数据库的时候救护出现并发访问问题。会出现以下现象：

1）脏读：B 事务读取到了 A 事务**未提交的数据**。

​	在规定当中，一般只有真正写入到了数据库当中的数据才能被用户读取，而要是如果没有隔离性，事务之间就能互相串通，互相读取信息。一般发生在--要求 B事务要读取A事务提交的数据的情况下。

​	例如：A用户转出钱到B账户【此为A事务】，B用户要查询是否已经收到钱【B事务】，但是A用户的钱还没有真正的转入到B账户却被B用户看到了相应的增加后的数据值。【B事务能看到A事务中未提交的数据】

2）不可重复读：一个在执行的事务当中，多次读取的数据是不一致的。

​	在规范当中，一般一个事务在未提交之前读取多次数据应该都要是一致的，不会被外界所更改。而当事务没有了隔离性，就会造成其他事务干扰导致有可能会被其他事务改动当前事务要查询的数据导致数据不一致。

​	一般发生于更新原有数据库的数据的操作的情况下【update】。

3）幻读/虚读：一个在执行的事务当中，多次读取到的数据数量不一致。

​	在规范当中，一般一个事务在更新数据库中未有的数据时，更新的数据数量要与事务当中要求的数量一致，而不会发生其他事务掺杂进来增删了当前事务操作的数据库当中的数据导致当前事务查看到的当前数据库的数据数量不一致。

​	一般发生于insert delete 操作中

而想要解决数据库不加入隔离性而带来的问题就需要将其数据的操作过程进行设定一定的隔离级别，意味着数据与外界会根据隔离级别而相应的隔离。

#### 事务的隔离级别

通过设定事务的隔离级别来提高事务中的数据的安全性。级别如下：

1）read uncommitted ： 读取未提交的数据，将事务设定为此级别后，事务就只能读取其他事务中未提交的数据。【不能解决任何问题，还会发生隐患。】

2）read committed ：将事务设定为此级别后，事务就只能读取已经提交的数据。【能解决脏读问题】--Oracle默认的事务隔离级别

3）repeatable read：重复读取 ，将事务设定为此级别后，事务就只能重复读取其他事务中提交的数据。【可以解决脏读，不可重复读问题】--mysql 默认事务隔离级别

4）serializable：串行化  【能解决以上所有问题】但是此隔离级别性能特别低。

​	因为此隔离级别指的是将事务操作设定为队列形式。相当于是将表设定一个锁，只有当当前事务操作完此表，其他事务才能操作此表，类似于Java多线程当中的**synchronized**功能。

查看Mysql数据库的事务隔离级别：

~~~mysql
select  @@tx_isolation;
~~~

手动设置事务隔离级别：

~~~mysql
set session transaction isolation level [隔离级别名称,如:read committed]
~~~

事务隔离级别的性能排序：

​	**read uncommitted> read committed> repeatable> readserializable**

事务隔离级别的安全性排序：

​	**read uncommitted< read committed< repeatable< readserializable**

## 视图

MySQL 的视图是一张**虚拟表**，其中定义的是查询语句的结果。同真实的表一样，视图查询的结果有行、列结构、在使用视图时动态生成。

- **视图的数据变化影响到基表，基表的数据变化也会影响到视图【insert update delete】。**

创建视图 需要用户有 `create view` 的权限，且对于涉及的列有 `select`权限，使用 `create | replace | alter` 修改视图，那么还需要拥有 `drop` 权限。

#### 作用

1 、权限控制

​	比如某几个列，允许用户查询，其他列不允许，可以通过视图开放其中几列，直到权限控制的作用。

2、简化复杂的查询

3、视图能不能更新、删除、添加？

​	如果驶入的每一行是与物理表一一对应的、则可以。视图的行是由物理表多行经过计算得到的结果、视图不可以更新。

4、分表查询【重要】

当表的行数超过 200 万行时，就会变慢，这是可以把一张表的数据拆成 4 张表来存放。

```
把一张表的数据分散到4张表里,分散的方法很多,

最常用可以用id取模来计算.

Id%4+1 = [1,2,3,4]

比如 $_GET['id'] = 17,

17%4 + 1 = 2, $tableName = 'news'.'2'

Select * from news2 where id = 17;
```

还可以用视图，把4 张表形成一张视图：

```mysql
 create view news as select from n1 union select from u2 union...;
```

#### 基本使用

##### 创建视图

```mysql
create view <视图名> as select <查询语句>;
```

注意：MySQL 视图的定义在 `from `关键字后面不能包含子查询。

##### 修改视图

```mysql
alter view <视图名> as select <查询语句 | 视图>;
```

##### 显示视图创建情况

```mysql
show create view <视图名>;
```

##### 查看视图

```mysql
select * from <视图名>;
```

##### 删除视图

```mysql
drop view <视图名>;
```

##### 重命名视图

```mysql
rename table <视图名> to <视图名>;
```

可以看出视图的操作跟表的操作基本一致。

## 存储过程

**注意：在使用存储过程的时候，一定要注意 ; 分号问题。每句SQL 代码后面都要加上 ; 号**

简单结构：

```mysql
/*使用前先删除注释！！！*/
DROP PROCEDURE IF EXISTS `book_receive_`;
DELIMITER $$  #分隔符
CREATE PROCEDURE book_receive_(IN book_imgsrc VARCHAR(100))
BEGIN 
END $$
```

插入事务：

```mysql
DROP PROCEDURE IF EXISTS `book_receive_`;
DELIMITER $$
CREATE PROCEDURE book_receive_(IN book_imgsrc VARCHAR(100),IN book_name VARCHAR(50),IN typename VARCHAR(30),
IN press_name VARCHAR(50),IN put_id_receive INT,IN class_id_receive INT,IN receive_number INT)
BEGIN 
  START TRANSACTION;
	...sql代码
	SET FOREIGN_KEY_CHECKS=1;
  COMMIT;
END $$
DELIMITER $$
```

加上 if else 

```mysql
DROP PROCEDURE IF EXISTS `book_receive_`;
DELIMITER $$
CREATE PROCEDURE book_receive_(IN book_imgsrc VARCHAR(100),IN book_name VARCHAR(50),IN typename VARCHAR(30),
IN press_name VARCHAR(50),IN put_id_receive INT,IN class_id_receive INT,IN receive_number INT)
BEGIN 
  /*使用前先删除注释！！！：先更新 number 值，判断更新后的 number 值是否 <= 0，是则执行删除语句，之后插入新数据*/
  DECLARE class_name_r VARCHAR(30);
  DECLARE number_r INT;
  SET class_name_r = (SELECT class_name FROM Class WHERE class_id = class_id_receive);
  START TRANSACTION;
	SET FOREIGN_KEY_CHECKS=0;
	UPDATE book_Put SET number = number - receive_number WHERE put_id = put_id_receive;
	SET number_r = (SELECT number FROM book_Put WHERE put_id = put_id_receive);
	IF (number_r <= 0) 
	THEN
	  DELETE FROM book_Put WHERE put_id = put_id_receive;	  
	END IF;
	INSERT INTO book_receive VALUES(0,book_imgsrc,book_name,typename,press_name,put_id_receive,class_name_r,receive_number,NOW());
	SET FOREIGN_KEY_CHECKS=1;
  COMMIT;
END $$
DELIMITER $$
```
