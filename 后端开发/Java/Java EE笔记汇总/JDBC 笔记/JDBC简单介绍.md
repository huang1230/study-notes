## JDBC简单介绍

JDBC【Java DataBase Connectivity】: java 数据库。此技术是java对外提供访问数据库的一种标准规范接口。

1、JDBC是一种可以用于执行SQL语句的JAVA API。

2、JDBC 可以为多种关系型数据库提供统一访问入口。

3、JDBC由一组工具类和接口组成。

### JDBC 简单原理

JDBC实现的原理其实就是将数据库的驱动与Java平台相连，能让数据库的操作在Java平台中实现，可以说JDBC是java与数据库之间的桥梁架构。实现如图：

![1537968597516](jdbc-media\1537968597516.png)

所以在java平台上对数据库做出操作，就得将数据库的相应驱动导入至java开发平台上，让JDBC的接口通过数据库驱动间接对数据库内部数据做出操作。

简单理解为，JDBC其实就是在Java平台上对数据库执行SQL语句。

## 单元测试JUnit4

在使用java语言进行开发时，一般都会有成千上万的函数进行调用，有时候可能只需要其中一些函数的部分功能，但是因为函数个数太过繁杂，并且函数的功能要经过测试才能进行确定是否强大以及函数与希望的方式运行出结果，而如果此时有一个函数出现了bug，那绝对是一个蛋疼的事情，因为函数数量太过繁杂，不好测试，所以在一开始的时候就需要对函数进行多方面的测试。单元测试一般需要重新写一个程序，在新写的程序当中对每个需要进行单元测试的函数进行分类，规划，并仔细观察运行结果，就好比在main函数中测试其他函数，但是在main函数中测试其他函数，比较让main函数太过哝余。

![1537971385852](jdbc-media\1537971385852.png)		

​	【建立一个JUnit4 测试项目，建立好项目之后就可以选择指定java项目中需要测试的类下的函数在此项目中进行独立的单元测试】	

通俗理解就是，单元测试就是将类似于在main函数测试其他函数的过程分离出来，作为一个独立的项目运行，测试的过程就叫单元测试。

JUnit4 是一个框架，用于执行单元测试过程的框架体，此框架体提供了一些对单元测试过程优化便捷的一些类，一般以Jar包的形式体现。

![1537971266158](jdbc-media\1537971266158.png)

### JUnit4 的使用

想要让一些函数使用JUnit4框架来进行单元测试，一般都使用注释@的方式来标明为单元测试函数，被标明的函数，可以依据注释的类型进行相应的测试过程。函数通过以上注释，标明为单元测试函数，可以直接对其单个函数进行独立测试运行，不会像往常一样，需要在main函数当中调用，通过main函数进行测试。

![1537971326257](jdbc-media\1537971326257.png)

其实JUnit框架对单元测试的实现是通过调用JUnit类下的许多用于单元测试的类来完成的，以这些类为底层代码实现单元测试过程的架构。例如：@Test，@Before 之所以在java开发平台中能运行单元测试，并且由不同的作用，其实是因为@Test@Before就是一个类，此类是用于标明函数为单元测试函数，且java虚拟机通过识别这些类来区分哪些函数先执行，哪些函数后执行，单元测试类都存储于org.junit 此包中，导入之后即可使用。相应的注释形式对应着相应的单元测试类。常用的注释形式以及其对应的实现类 如：

~~~java
@Test  测试方法    =>  import org.junit.Test
@Ignore 被忽略的测试方法  => import org.junit.Ignore
@Before 在每一个测试方法之前运行 => import org.junit.Before;
@After 在每个测试方法之后运行 => import org.junit.After
@BeforeClass 在所有测试开始之前运行 => org.junit.BeforeClass;
@AfterClass 在所有测试结束之后运行 =>import org.junit.AfterClass
~~~

在使用单元测试函数的结果中，绿色代表函数正确，红色代表函数有错误，并抛出异常。而如果没有添加注释类或者没有使用"JUnit Test" 运行函数，则会抛出异常。

# JDBC的实现步骤

## 注册驱动

在创建JDBC架构连接数据库的时候，需要在java平台上获取到指定连接数据库的驱动并在java平台中注册使用。

### **java.sql.Driver**

此接口属于SQL框架下的一个子接口，SQL框架允许多个多个数据库驱动程序实现。   所以为java对外提供的统一规范定义的数据库驱动接口，数据库驱动通过实现此接口来达到连接到java平台上并使用的目的，使用此接口连接外部数据库驱动时，一般使用DriverManager类来进行注册驱动的操作。

### **java.sql.DriverManager** 

此工具类是用于管理一组JDBC驱动程序的服务类，可以在Driver接口实现的外部数据库驱动程序进行加载并注册在java平台上进行操作。通过此类的registerDriver()方法对驱动进行注册，参数是实现了java.sql.Driver接口的驱动程序，如：![1537977024570](jdbc-media\1537977121899.png)

注册驱动的方式，有以下两种：

【驱动以Mysql为例】

一、 使用Mysql驱动提供实现了java.sql.Driver的类com.mysql.jdbc.driver，通过java提供的DriverManager工具类进行驱动注册：

DriverManager.registerDriver(new com.mysql.jdbc.driver());

但是不建议使用此方法进行驱动注册。原因：

1、因为DriverManager此工具类，在源代码中写入了注册驱动的静态代码块，也就是说只要一加载此类进内存中进行驱动注册，那么内部就会进行一次驱动注册的动作，而外部又进行了一次驱动注册，所以会导致两次注册驱动。![1537977854270](jdbc-media\1537977854270.png)

2、编写此方式的代码为硬编码，也就是代码写死了，难更改，不利于后期的维护与程序扩展， 如果后期需要注册 的驱动是另一个数据库驱动，那么作为程序源代码的此语句就需要进行更改，所以不建议使用。

第二种： 使用Class.forname("数据库驱动实现类"); 直接加载用字符串描述的数据库驱动的实现类。如：

~~~
Class.forname("com.mysql.jdbc.driver");如果使用此方法加载数据库驱动实现类，由于数据库的驱动实现类，实现了Driver接口，继承了此接口内部注册驱动的静态代码，所以在此类加载进内存时，会自己自动注册数据库驱动。
~~~

## 获取数据库链接

在使用Class.forname(); 注册好数据库驱动之后，就需要将该数据库与java平台连接，获取连接的方式通过

~~~java
Connection con =DriverManager.getConnection(数据库所在IP地址位置或域名及库名，用户名，密码);
如： 
DriverManager.getConnection("jdbc:mysql://192.168.11.13:3306/库名");
其中：jdbc： 为数据库连接协议，此协议由具体的数据库来实现，如：mysql
且此协议规定数据库IP地址要由以下三部分组成：
第一部分：标明jdbc协议，固定。
第二部分是要连接的数据库名称， 如mysql
第三部分，指定连接数据库的IP地址，数据库对外提供的端口号，要连接的库名
同时 ，在连接的时候，IP地址位置，可以扩展标明要连接的数据库使用的字符集以及连接过程支持的编码集。如：
jdbc:mysql://192.168.11.33:3306/mysqldb1?useUnicode=true&【空格】characterEncoding=UTF8；
useUnicode 参数： 指定java程序连接数据库的过程当中要使用的字符集是Unicode。
characterEncoding 参数 ： 指定java程序连接数据库的过程当中，使用的是UTF8字符集。
注意：在mysql中，UTF-8编码集的书写形式是UTF8，并不是 UTF-8！
~~~

### java.sql. Connection【Interface】

此类是一个能与数据库进行连接的接口，作用是与特殊的数据库进行会话操作。能让java的字符串SQL语句传输到指定的数据库并返回结果给java平台。可以说此类构建了java平台到指定数据库之前的通道，且此类负责通道中SQL语句的执行传送及结果返回，在默认情况下，此对象提交SQL语句的模式为自动提交模式，只要有SQL语句需要传输，会自动执行传输动作。

连接数据库代码举例：

~~~java
 Connection conn = null;
 conn = DriverManager.getConnection(URL,USER,PASS);
~~~

## SQL语句执行

连接到指定的数据库之后，就可以通过在java平台上使用字符串表现形式的SQL语言对数据库进行操作。在使用Connection 类连接到指定的数据库之后，Connection类会自动将Statement类编写的SQL语句传输到指定的数据库并且会返回给ResultSet结果集类。

### java.sql . Statement 【Interface】

此接口通常用于执行静态SQL语句到数据库当中，并通过此类返回SQL语句生成的对象结果。一般此接口通常执行无参数的SQL语句，如果某个SQL语句参数过多，一般使用PreparedStatement会比较合适。在默认情况下，一个Statement对象只对一个ResultSet对象有效，因此，如果一个`ResultSet`对象的读取与另一个对象的读取交错，则`ResultSet`对象必须由不同的`Statement`对象生成。  

执行SQL语句代码举例：

~~~java
 Statement  stmt =null;
 String sql = "SELECT id, first, last, age FROM Employees";
      ResultSet rs = stmt.executeQuery(sql);会自动返回SQL语句执行的结果给ResultSet结果集类对象当中存储。
~~~

**常用的SQL语句执行方法：**

~~~java
【ResultSet】executeQuery（“SQL语句”）；此方法的作用：
	执行给定的SQL语句，返回结果集给单个ResultSet对象。 
	因为是返回结果，所以一般用于执行select查询语句
~~~

~~~java
【int】executeUpdate("SQL语句"); 
	一般用于执行insert ，update，delete 【DML语句】，用于对数据库的记录进行更新。
~~~

~~~java
【boolean】execute("SQL语句");
使用此方法检测出是执行select语句返回true，如果是执行其他语句返回false。
返回true，需要使用getResultSet();获取查询结果
返回false，需要使用getUpdateCount();获取SQL语句影响行数。
这就相当于是一个DML以及DQL语句都能使用的方法，会自行检测出是哪种语句，并使用相应的方法获取结果。
~~~

**执行批处理语句**

~~~java
void addBatch(String sql) throws SQLException
	将给定的SQL命令添加到此Statement对象的当前命令列表中。 该列表中的命令可以通过调用方法executeBatch作为批处理执行。 使用此方法意味着有超过多行的SQL语句执行。
~~~

~~~java
void clearBatch()
         throws SQLException清空这个 Statement对象当前的SQL命令列表。  可以清空存储于此对象当中准备发送的SQL命令集。
~~~

~~~java
int[] executeBatch() throws SQLException
	将一批命令提交到数据库以执行，并且所有命令都执行成功，返回一个更新计数的数组。 返回的数组的int元素被排序以对应于批次中的命令，这些命令根据它们添加到批处理的顺序进行排序。 由方法executeBatch返回的数组中的元素可能是以下之一： 
大于或等于零的数字表示该命令已被成功处理，并且是一个更新计数，表示数据库中受命令执行影响的行数 
值为SUCCESS_NO_INFO - 表示该命令已成功处理，但受影响的行数未知 
如果批量更新中的其中一个命令无法正常执行，则此方法将抛出一个BatchUpdateException ，并且JDBC驱动程序可能会继续处理或不继续处理批处理中的剩余命令。 但是，驱动程序的行为必须与特定的DBMS保持一致，或者始终继续处理命令或者从不继续处理命令。 如果驱动程序在故障后继续处理，则方法BatchUpdateException.getUpdateCounts返回的数组将包含与批处理中的命令一样多的元素，并且至少有一个元素将如下所示： 

值为EXECUTE_FAILED - 表示命令无法成功执行，并且仅在驱动程序在命令失败后继续处理命令时才会发生 
~~~



### java.sql.ResultSet【Interface 】

此接口表示数据库结果集的数据表，通常通过执行查询数据库的语句生成。此对象一直保持内部光标指向其当前的数据行，并且能通过对光标的操作，来操作此对象当中存储的数据行，也就是相当于在此类对象当中存在一个类似于迭代器的机制，通过 next()方法可以配合循环依次遍历此对象当中存储的SQL语句结果行信息 ，当数据行到底时会返回false。代码举例：

~~~java
sql = "SELECT id, first, last, age FROM Employees";
   	   ResultSet rs = stmt.executeQuery(sql);  
	while(rs.next()){
         //Retrieve by column name
         int id  = rs.getInt("id");
         int age = rs.getInt("age");
         String first = rs.getString("first");
         String last = rs.getString("last");

         //Display values
         System.out.print("ID: " + id);
         System.out.print(", Age: " + age);
         System.out.print(", First: " + first);
         System.out.println(", Last: " + last);
      }
~~~

其实ResultSet此类内部是一个二维表的实现结构，以行列的形式存储从SQL命令中获取到的数据信息，并且此类对象当中存在有类似于光标的存在默认指向其第一行的数据，然后随着" next()" 方法指定光标到下一行获取数据，如同迭代器一样，当使用"next()" 方法移动到下一行时，会自动获取上一行的数据，依次类推。且也可以在移动光标的同时通过此类提供的 "getxxx()"方法来获取指定列的数据。如：

~~~java
re.next();
rs.getInt(1);  获取第一行第一列的结果数据。
~~~

此外，ResultSet对象来提供了一些常用的获取指定类型数据的方法。如：

~~~java
【Object】getObject(int col);  按照列获取返回的任意对象
【String】 getString(int col);	按照列获取字符串数据
【int】 getInt(int col);	按照列获取整形数据
【double】 getDouble(int col); 按照列获取双精度浮点型数据。
另外： 获取结果集中任意数据除了指定数据库表当中的字段列之外，还可以指定相应类型的字段名称来获取其数据，例如：数据表uid【int】型的字段列，直接获取uid 的数据，因为uid为int型。

注意：如果不知道获取到的数据是什么类型的数据，直接使用getObject()获取任意对象即可。
~~~

## 释放资源

因为JDBC是占用着数据库资源，所以在使用完之后都需要释放占用的数据库资源，使用close()方法来完成。JDBC是按照栈队列的形式来定义资源释放顺序的，也就是先进来的后关闭，后进来的先关闭，谁先执行。原因：因为JDBC先注册驱动，再连接资源，后操作SQL命令，所以先将操作SQL命令的类如，Statement ResultSet类关闭结果集，后将Connection类连接的数据库断开，最后将Class/DriverManager注册的驱动关闭，以此类推。

## JDBC的SQL注入问题

SQL注入其实是指利用SQL语句执行的规范格式，以及SQL语句**安全检查的漏洞**，做一些小动作来正确执行SQL语句，但是此SQL语句并不是原者一开始希望所想要的SQL语句。比如：

select  * from admin where  username = @username  and upswd = @upswd。 

因为 在SQL查询语句当中，or 关键字 只要设定的条件其一成立，整个SQL语句都会成功执行，可以说就是放弃一个查询的参数，用一个绝对成立的表达式，如or 1=1 代替此参数，以此代价成功执行此SQL命令，查询出另一个参数所对应的结果。以此一步一步的查询出数据库当中想要的部分数据，但是此语句却又不会造成SQL命令错误，因为条件都成立了。此就为SQL注入问题，这是由于参数传入的SQL安全检查的问题。

**解决SQL注入问题一般有两种方式：**



~~~
1、参数过滤。

SQL语句参数过滤指的是，在SQL语句执行之前进行检查SQL语句当中要传入的参数，如果参数当中存在类似于有 1=1 这种不合法的，无意义的绝对成立的表达式查询参数或非法字符，则被视为不合法的参数，会立马将此参数从此SQL语句当中过滤掉，不让其参数生效。
~~~

~~~java
2、SQL语句预编译处理【使用ParparedStatement】。

使用ParparedStatement类对象代替Statement类对象来对SQL语句进行执行操作。

java.sql. PreparedStatement【 interface 】

预编译SQL语句声明对象。

此接口是Statement的子接口，拥有着Statement 接口的所有执行SQL语句的功能，但是此接口却完全替代了Statement 接口。
~~~

### PreparedStatement和Statement的区别：

**安全方面：**

​	因为使用PreparedStatement接口会对需要执行的SQL语句在执行之前对SQL语句进行预编译检查处理，如果检测出SQL语句当中存在有不合法的结构，参数信息就会自动报错，将此SQL语句完全废除，不执行SQL操作，这有效的预防了SQL注入问题，防止SQL攻击。

**可读性方面：**

~~~java
//Statement编写语句方法：
   stmt.executeUpdate("insert into tb_name (col1,col2,col2,col4) values ('"+var1+"','"+var2+"',"+var3+",'"+var4+"')");

//PreparedStatement：
pstmt = con.prepareStatement("insert into tb_name(col1,col2,col2,col4) values (?,?,?,?)");   
~~~

由此可以看出，Statement对象使用的SQL语句结构比较混乱，需要很多的单引号来表明参数与字符语句之间的 区别间隔，而PrepareMent对象只需要设定？占位符参数标明为需要传入的参数即可。

而使用占位符标明出需要传递参数之后，使用PrepareMent 对象中的

setxxx(【第几个占位符】，【实参值】);使用此方法传递对应参数的类型以及实参值即可。其中如果被传入参数值需要传入的实参值为int型，就需要使用setInt(); 方法来完成，例如：

~~~java
pstmt = con.prepareStatement("insert into tb_name(col1,col2,col2,col4) values (?,?,?,?)");  
pstmt.setString(1,"ahahah");
第一个占位符参数需要传入的参数是String类型
pstmt.setInt(2,upwsd);第二个占位符需要传入的参数是Int类型。
...
~~~



**性能方面：**

PrepareMent对象 会对SQL语句进行预编译，虽然开头的时候比Statement对象繁琐一点，但是SQL语句在很多时候都需要重复使用的，且PrepareMent对象会对预编译过后的SQL语句进行缓存，只要再次用到缓存中的SQL语句就不需要再次进行预编译，只需要传入所指定的参数即可。

## 加载配置文件对象ResourceBundle

**java.util.ResourceBundle** 

​		此类对象为资源束对象，指的是能够将指定资源与源码相分离并随时依靠此类加载资源进java源码的对象，比如配置文件资源，此类将java源码所涉及到的可能会重复利用的资源分开到一个区域当中事先设置好配置信息，只要当java源码需要此资源时加载此类对象调用资源即可获取到所指定的配置资源服务于java源码。使用此类对象分离资源的好处主要有：

1、容易本地化后翻译成不同的语言，【只需要获取到配置文件就能在不同领域上通过此类使用配置文件资源】

2、一次处理多个区域设置。【可以通过此类包含的getString(key)获取到指定的资源键值对信息给不同的领域】

3、可以后期轻松修改以支持更多的区域设置。【将资源写入进配置文件，可以不用修改源码只需要修改配置文件的信息即可修改程序所需要更改的资源取样】	

**构造函数**

~~~java
public ResourceBundle(【配置文件名】);
ResourceBundle.getBundle("mysql_jdbc");
通过设定指定配置文件名【不包含后缀名】，使用此类加载配置文件。
~~~

**一般常用方法**

~~~java
public final String getString(String key)
从此资源束或其父项之一获取给定密钥的字符串。 调用此方法相当于调用 
使用此方法获取指定的配置信息。
~~~

## 连接池技术

因为在使用JDBC完成连接数据库的动作是非常消耗系统资源的操作，而为了节省资源消耗的成本，提高连接数据库的性能，出现了连接池技术，连接池技术其实是一个容器，用于装载程序中频繁操作的连接动作，让程序不再频繁使用连接动作，只需要在连接池当中提取即可，而当程序使用完数据库资源之后，也不必再close()操作系统关闭数据库连接，而是将连接动作归还给连接池，可以说只要一旦连接就一直处于连接状态，不用频繁的close()与getConnection();消耗系统资源。

连接池的创建通过实现javax.sql.DataScource此接口，此接口的作用就是让数据库驱动程序厂商实现此接口之后，将数据库源放置此中，通过此接口对外提供数据库源的getConnection()，让用户来调动此接口中的getConnection()方法提取出数据库源。并且实现此接口的数据库源，可以在必要时修改数据库源的属性，比如当数据库服务器需要进行更换时，只需要修改服务器的属性即可，并不需要修改用户访问此数据库源的任何代码。

连接池一般有C3P0以及DBCH两个技术。

## javax.sql.DataSource 接口

此接口的作用是作为连接数据源的存在，负责建立与连接指定的数据库，当应用程序访问数据库时，不需要编写连接数据库的代码，直接引用DataSource获取到数据库的访问对象即可，此接口一般用于操作Connection连接数据库对象。

此接口一般应用与连接池技术当中，此接口建立好多个数据库连接并存储于连接当中用于程序引用数据库的连接进行操作。

此接口也是JNDI 资源下的一种。

JNDI【Java Naming and Directory Interface,Java命名和目录接口 】：

是Sun公司提供的一种标准的Java命名系统接口，此接口提供统一的客户端API【JNDI-API】，JNDI可以把java应用程序访问数据库管理和配置交给存放java应用的服务器（tomcat）。 此命名接口应用与JDBC时，可以将把变化的地方交给服务器来设置建立一个数据源DataSource，需要JDBC建立连接时就引用，并交给服务器管理配置， 如果java应用程序需要就去那一个。由此可以看出，在没有JNDI技术之前，Java程序连接数据库一般都通过Driver映射一个Class对象并将数据库的驱动关联，然后再通过DriverManager管理类调用Connection连接数据库类获取到Connection对象后，才是真正的与数据库建立连接。而有了JNDI技术之后，直接通过建立数据源【就类似于properties配置文件的操作】，数据库连接池通过寻找数据源并创建在连接池当中之后直接引用数据源所提供的配置文件名称即可加载驱动，这样不仅简便，并且当数据源更改时就不需要进行修改源代码。

~~~java
使用JNDI建立数据库连接池
第一步：安装java应用服务器根目录找到conf文件夹里放的服务器上下文配置文件context编辑后增加数据源代码：<Resource name="jdbc/news" auth="Container" type="javax.sql.DataSource"//数据源名字 验证数据源的容器 类型
  maxActive="100" maxIdle="30" maxWait="10000" username="root"//最大连接数据库连接对象的数量100 最大空闲数是30（例如50个空闲等待N时间后变成maxWait状态）数据库用户名password="123" driverClassName="com.mysql.jdbc.Driver" //数据库密码 驱动程序名称（mysql提供）url="jdbc:mysql://localhost:3306/newsdb?useUnicode=true&amp;characterEncoding=utf8"//创建连接的路径，编码格式UTF-8/>
第二步：把java即将操作的数据库的驱动文件导入java应用服务器，粘贴至java应用服务器根目录lib文件夹（作用放程序需用引用的jar包），放入此包的jar
java应用服务器上所有项目都可以用。
第三步：web项目上web.xml进行注册：
 <resource-ref>
    <res-ref-name> jdbc/news </res-ref-name>//名字与数据源名字一致
    <res-type> javax.sql.DataSource </res-type>//类型:DateSource
    <res-auth> Container </res-auth>
  </resource-ref>
第四步：java应用程序处引用数据源Context ic=new InitialContext();//接口、实现类DataSource source=(DataSource)ic//实现类对象.lookup("java:comp/env/jdbc/news");//调用lookup方法返回一个数据源类型DateSourceconn=source.getConnection();//生成JDBC连接对象
~~~



连接池的好处：

传统的JDBC访问数据库技术，每次访问数据库都需要通过数据库驱动器Driver和数据库名称以及密码等等资源建立数据库连接。 这样的连接存在两大问题：

  1. 频繁的建立数据库连接与断开数据库，这样会消耗大量的资源和时间，降低性能。
  2. 数据库的连接需要用户名和密码等等，这些需要一定的内存和CPU一定开销。

## DBUtils 组件

由于传统的JDBC操作数据库数据的方式，使用到的代码太过哝余，所以阿帕奇【Apache】公司则开发出了一套专门针对于JDBC操作数据库的过程的简化开发工具包，称为DBUtils组件，此组件为apache commons 组件群下的一个成员。可以说此组件就是将传统的JDBC连接数据库，增删改查数据库的操作过程封装并简化到一起，进行重复代码抽取，可以简化代码操作。

DBUtils组件的核心功能类主要有以下三种：

1、QueryRunner类  ： 提供对SQL语句的执行操作的API

2、ResultSetHander接口：用于执行select 操作之后所处理的结果集。

3、DBUtils类：是一个工具类，用于关闭资源以及事务处理的操作。

### QueryRunner核心类

此类提供了对数据库增删改查以及连接数据源的操作方法。

主要方法：

构造器：

~~~jva
QueryRunner(DataSource ds)，创建带有数据源【连接池】的对象，并且会自动维护提供的数据源中所产生的Connection连接。
~~~

增删改更新执行方法

~~~java
update(String sql,Object...params);
用于执行SQL语句，其中params 是用于指定SQL语句当中所涉及的参数类型
~~~

查询操作方法

~~~java
query(Stirng sql,ResultSetHandle<T> sh, Object... params);
用于执行select查询操作，当使用此方法执行完select查询操作之后需要指定具体的用于接收查询结果集的ResultSetHandle对象，其中params是select查询过程中所涉及到的参数类型。
~~~

### ResultSetHandle 结果集处理类

此类有许多子类，专门针对于结果数据处理作出相应的操作。如：

![](jdbc-media\QQ截图20181005143025.png)

![](jdbc-media\QQ截图20181005142944.png)

具体信息：

~~~java
MapHandler：单行处理器！把结果集转换成Map<String,Object>，其中列名为键！
~~~

~~~java
 MapListHandler：多行处理器！把结果集转换成List<Map<String,Object>>；
~~~

~~~java
 BeanHandler：单行处理器！把结果集转换成Bean，该处理器需要Class参数，即Bean的类型；
~~~

~~~java
BeanListHandler：多行处理器！把结果集转换成List<Bean>；
~~~

~~~java
ColumnListHandler：多行单列处理器！把结果集转换成List<Object>，使用ColumnListHandler时需要指定某一列的名称或编号，例如：new ColumListHandler(“name”)表示把name列的数据放到List中。
~~~

~~~java
 ScalarHandler：单行单列处理器！把结果集转换成Object。一般用于聚集查询，例如select count(*) from tab_student。
~~~

## JavaBean组件

在使用DBUtils组件完成简化对JDBC操作数据库的过程之后，所涉及获取到的数据结果，就得需要通过一个容器进行装载，此时就需要类似于JavaBean结构的类进行存储并对外提供获取的方式。

JavaBean其实就是一个特殊的类，JavaBean是一个模式类的泛称，此结构的类一般用于传递信息，主要设有用于存储信息的私有资源以及用于访问私有字段的方法，且方法名称符合某种规则。如果两个模块之间传递信息，就可以将信息装载进JavaBean类里，一般这种类的对象叫做值对象，顾名思义就是专门用于装载数据值的对象，而在JavaBean当中，一般获取到的数据使用字段变量进行存储，通过setter/getter方法进行获取。并且JavaBean模式下的类一般都要有无参构造器。类似于以下结构：

~~~java
public class user{
    private String username;
    private String upasswd;
    private int age;
    private String emailagess;
    public user(){
        
    }
    public long getUserId() {      
        return userId;    
    }    
    public void setUserId(long userId) {   
        this.userId = userId;   
    }     
    public String getUserName() {   
        return userName;    
    }     
    public void setUserName(String userName) {        				this.userName = userName;   
    }   
    public int getAge() {    
        return age;   
    }     
    public void setAge(int age) {        
        this.age = age;   
    }     
	...可以看出此类的作用就是设置数据，对外提供获取数据的方法。
~~~

由此可以发现，DBUtils组件用于简化JDBC增删改查数据库的操作过程，JavaBean模式类用于装载以及对外提供获取数据结果的类及过程。

## JDBC的事务操作

在使用JDBC动态操作数据库事务的时候，可以通过 以下三个方法来完成简单的数据库事务操作。如：

con.setAutoCommit(false);  //取消Mysql默认的自动提交事务功能

con.commit;	//手动提交事务

con.rollback();	//手动回滚事务,一般于发生异常时使用。

代码示例：

~~~java
Class.forName("com.jdbc.mysql.Driver");
Connection con =null;
try{
con=DriverManager.getConnection("jdbc:mysql:3306//huang","r","1");	
con.setAutoCommit(false); //false 为取消数据库的默认自动提交功能
PreparedStatement stamt =(PreparedStatement) con.createStatement();
    int number[] = new number[]{stamt.executeUpdate("insert into a values('1',null)"),stamt.executeUpdate("insert into a values('2',null)")};
    if(number[].length>0){//健壮性判断
        con.commit();//当执行结果有数据返回时代表语句执行成功，直接提交事务。
    }
}catch(SQlException e){
    try{
        con.rollback();// 当事务执行过程当中发生异常时，手动回滚
    }catch(SQLException e){
        e.printStackTrace();
    }
}


~~~

## DBUtils的事务操作

DBUtils连接数据库，使用QueryRunner核心类来完成由注册驱动，获取数据库连接等操作。QueryRunner有两个常用的构造器，一般用于在区分操作不同事务的时候区分使用。如：

有参构造

~~~java
QueryRunner r= new QueryRunner(C3P0Utils.getDataSource());
//获取数据源
此构造器在接收到数据源之后会自动从中提取出相应的Connection数据库连接对象。由于此构造器没有将Connection对象分离出来，所以不能单独针对性的对数据库的操作过程中进行更加深刻的操作。如控制 事务。所以此构造器一般在查询数据的时候使用，比较快捷，方便。
~~~

无参构造

~~~java
QueryRunner r = new QueryRunner();
Connection con  = C3P0Utils.getConnection();//从连接此当中单独获取到Connection对象。
try{
    con.setAutoCommit(false);
	r.update(con,"insert into a values('1',null)");
	//使用QueryRunner类借助指定的Connection对象进行数据库的更新操作
	con.commit();//提交事务
}catch(SQLException e){
    try{
        con.rollback(); //单独使用Connection对象进行事务回滚
    }catch(SQlException e){
         e.printStackState();
    }
   e.printStackState();
}
//由于Connection是单独分离出来的，所以能单独使用connection对象进行更加细致的数据库操作，此方式一般使用与针对性的对数据库的更新，查询等操作时使用。
~~~

由此可以发现，

​	无参构造器将Connection对象分离出来能针对性的对数据库操作进行细化，比如控制数据库的事务操作就需要单独的Connection对象来完成。

而有参构造器的方式因为是直接在数据源之中直接拿到Connection对象，所以一般用于单独的SQL语句执行或者快捷查询操作等操作时使用。