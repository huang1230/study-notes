## Servlet 初步简析

​	Servlet是指运行在服务器端的Java规范小程序，其是Sun公司对外提供的一套规范接口，通过Java代码来实现服务端与客户端之间的请求与响应的数据传输，也被称为小服务器程序或服务连接器。

​	通过Java代码编写的服务器端程序，其一般存在支持Java代码的应用服务器当中，且主要作用是交互式的浏览和修改数据，以生成Web动态资源，也就是说Servlet是运行在服务器当中的Java程序，当客户端发送请求至服务端时，服务端会调用Servlet相应的响应方法生存响应信息反馈给客户端。Servlet可以响应任何类型的请求，但一般只用来扩展基于Http协议的web服务器的响应功能。目前最新版本为4.0.

~~~
Servlet的工作流程：

	客户端发送请求至服务器> 

	服务器启动并调用Servlet，Servlet根据客户端的请求内容生成响应的内容将其发送给服务器>

	服务器将响应返回给客户端。
~~~

使用Servlet的好处：

​	在服务器当中常常需要一些程序用于处理用户输入访问数据库的操作，而这些程序在往常一般都为公共网关接口（**C**ommon **G**ateway **I**nterface，CGI）来完成的，然而，在通信量大的服务器上，JavaServlet的优点就在于它们的执行速度要比CGI快，这是因为Servlet将每个请求通信都在程序内部激活成一个线程【Java技术】，而不是单独的为其开一个进程，这就明显的减轻了服务器的工作，提高了服务器的性能，且系统开销成本也随之降低。

​	Servlet 的规范当中主要有三个技术点：

1、Servlet技术  --用于客户端与服务器连接与信息传输

2、Filter 技术 --- 过滤器	-- 用于过滤客户端发送的请求内容

3、Listenter  技术 -- 监听器

### Servlet 的常见API以及生命周期

Servlet 的接口中的方法：

1、init( ServletConfig config) 在Servlet初始化创建对象的时候执行此方法。

当客户端发送请求到服务端进行通信时，服务器会启用相应的Servlet 进行响应信息的反馈并帮助Servlet创建对象后调用此方法进行对象初始化。当Servlet对象初始化之后，除非是结束通信，否则此方法会一直处于执行状态当中。

ServletConfig：Servlet配置对象，此对象可以获得Servlet对象的配置信息做出操作。

2、service(ServletRequest request ,ServletResponse response); 

当有请求时执行此方法。此方法是作为响应客户端发送过来的请求时执行的响应方法。

Request： 代表的是客户端传输过来的请求信息，其会在服务器将客户端发送过来的请求封装在此对象当中。

Response ：代表的是服务器的响应信息，其会在服务器当中将服务器响应的信息内容封装在此对象当中传递给客户端。

3、destroy();

当结束通信且Servlet对象销毁时执行此方法。

生命周期：

创建：当客户端发送请求给服务器时，服务器会开启响应的Servlet并创建其对象调用init()方法，并且默认第一次访问时创建此对象；而当如果Servlet配置环境当中有<load-on-startup> x</load-on-startup> 此配置时代表，当服务器启动时就会创建Servlet。其中 x 的值为1-5 分别按照数组大小由低到高代表优先级大小。优先级越大越先执行，但是一般情况下自定义的Servlet配置环境，优先级取3，而Tomcat的Servlet环境 一般都取1，这是因为所有的访问以及数据传输其实都是使用的是Tomcat的Servlet 环境，自定义的Servlet 环境只是在客户端访问了自定义的Servlet配置当中有其指定的url-pattern 才会使用。但将数据返回给客户端时还是使用的是Tomcat下的Servlet环境。由此可以发现，其实客户端按照自定义的Servlet配置环境的书写规范进行书写虚拟资源访问自定义Servlet下的资源这整个过程都是会经过Tomcat内部的Servlet。

销毁：当服务器关闭或者通信结束时销毁存在于服务器内存空间当中的Servlet对象

执行service()方法：当客户端与服务器进行通信时必然会调用service()方法进行通信。

### Servlet的配置以及执行过程

Servelet配置的执行过程：当客户端有请求发送过来之后，服务器会启用Servlet并按照指定的顺序加载Servlet类，例：

![](servlet-media/Servlet执行过程.png)

and

![](servlet-media\Servlet执行过程2.png)

在配置Servlet环境时，对外提供的虚拟资源路径【url-pattern】书写方式有三种：

1、完全匹配

~~~xml
直接使用 / 虚拟路径名称  来进行规范约束，如：
<url-pattern>/Servlets</url-pattern>
~~~

2、目录匹配

~~~xml
给定一个目录级别的虚拟路径名称，以  * 结尾。如：
<url-pattern>/Servlets/servelt/sss/*</url-pattern>
	只要用户访问此服务器下的资源时书写有 /Servlets/servelt/sss/ 此目录结构就能访问此Servlet资源，* 代表任意字符，可写可不写，但必须要有固定的目录结构做指示
~~~

3、扩展名匹配  格式：* .扩展名

~~~xml
使用 .扩展名结构进行规范约束虚拟资源路径。如：
<url-pattern>*.abc</url-pattern>
只要用户在访问应用资源时有指定的.abc后缀名指示就能访问此Servlet下的资源
~~~

但是需要注意的是：目录匹配与扩展名匹配方式不能一起使用，如：

http:localhost:8080///Servlets/servelt/sss/xxx.abc 	否则会报错。

## 缺省 Servlet 

 缺省Servlet指的是当客户端访问的资源在Servlet  url-pattern 配置环境下都不匹配时所寻找的虚拟资源路径。以 / 代表。如：

~~~xml
<url-pattern> / </url-pattern>  此语句代表Servlet环境当中含有一个缺省的Servlet。
~~~

其实，Web应用中所有的资源响应都是Servlet在负责，包括静态资源。

​	这是因为其实Tomcat内部也有一个内置的Servlet环境【存储在conf目录下的web.xml，此xml文件就是Tomcat内置的引擎环境，如果在自定义的Servlet 的web.xml文件当中没有相对应匹配的url-pattern路径就会使用此xml文件进行资源查找】，且此Servelet创建的优先级最高，且此Servlet环境当中也有对应的 缺省Servlet环境。

​	当客户端输入了所有自定义的Serve类的url-pattern环境都不匹配的虚拟资源路径，如1.html【静态资源】，就意味着没有相应的动态资源时，Tomcat就会使用自己内置的Servlet来查找Web资源，其会在目录下去寻找相应的静态资源【一般在自定义项目中的WebContent目录下去寻找资源】并转化为动态资源书写至Response对象当中反馈给客户端，所以，由此可以发现，服务器反馈响应信息给客户端的整个过程当中都是Servlet在进行操作。

​	需要注意：

​	如果当自定义的Servlet也定义了缺省 的Servlet环境配置，这时自定义的缺省Servelet就会覆盖Tomcat内置的缺省Servelet，而自定义的缺省Servlet并没有操作静态资源的资格，所以当自定义的Servelet定义了缺省Servlet，客户端却也访问了指定的一个静态资源，这时候由于自定义Servlet没有返回静态资源的资格，就寻找不到客户端想要的静态资源。所以自定义Servlet定义了缺省Servelet 就不能访问相对应的静态资源。

## 欢迎页面

欢迎页面配置指的是当客户端没有指定任何的虚拟资源路径时，服务器会寻找其Servlet下定义的<welcome-file-list>  </welcome-file-list> 欢迎页面列表配置下的任一一个页面作为初始化页面反馈给客户端，如：

~~~xml
<welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.htm</welcome-file>
    <welcome-file>default.jsp</welcome-file>
  </welcome-file-list>
会以从上至下的顺序进行相应的显示，如果第一个欢迎页面不存在会寻找第二个作为欢迎页面返回给客户端。
~~~



而即使在自定义的Servlet环境当中没有欢迎页面列表的配置，就会寻找Tomcat内置的欢迎页面列表，只不过自定义的Servlet是覆盖了Tomcat内置的欢迎页面列表配置而已。

## HTTPServlet

​	Servlet的框架是由两个Java包组成:javax.servlet和javax.servlet.http.。在javax.servlet包中定义了所有的Servlet类都必须实现或扩展的的通用接口和类。在javax.servlet.http包中定义了采用HTTP通信协议的HttpServlet类。

HttpServlet此类是Servlet接口下的一个子类，此类一般作用于在基于http协议下传输数据的客户端与服务器之间进行请求与响应信息的Servlet操作。当Web容器【Web服务器】接收到某个Servlet请求时，Servlet会将请求封装成HttpServletRequest请求对象，将此对象传给Servlet相对应的服务方法，并将最终的响应信息封装成HttpServletResponse对象返回给客户端。

​	而HttpServlet对象是依据将客户端提交数据的方式，如post，get等，将其相对应的处理响应方式分离出来，分别执行相对应的操作，

~~~xml
HTTP的请求方式包括
	DELETE,GET,OPTIONS,POST,PUT和TRACE
在HttpServlet类中分别提供了相应的服务方法,它们是,doDelete(),doGet(),doOptions(),doPost(), doPut()和doTrace(). 
这些方法其实都是通过间接覆写了Servlet的service()方法来实现数据响应与请求的操作。
~~~

HttpServlet的功能  ：

 HttpServlet首先必须读取Http请求的内容。Servlet容器负责创建HttpServlet对象，并把Http请求直接封装到HttpServlet对象中，大大简化了HttpServlet解析请求数据的工作量。HttpServlet容器响应Web客户请求流程如下：

 1）Web客户向Servlet容器发出Http请求；

 2）Servlet容器解析Web客户的Http请求；

 3）Servlet容器创建一个HttpRequest对象，在这个对象中封装Http请求信息；

 4）Servlet容器创建一个HttpResponse对象；

5）Servlet容器调用HttpServlet的service方法，把HttpRequest和HttpResponse对象作为service方法的参数传给HttpServlet对象；

 6）HttpServlet调用HttpRequest的有关方法，获取HTTP请求信息；

 7）HttpServlet调用HttpResponse的有关方法，生成响应数据；

8）Servlet容器把HttpServlet的响应结果传给Web客户端

**注意： Servlet的主要功能是接受从浏览器发送过来的HTTP请求（request），并返回HTTP响应（response）。这个工作是在service方法中完成的。service方法包括从request对象获得客户端数据和向response对象创建输出。**

**如果一个Servlet从javax.servlet.http.HttpServlet继承，实现了doPost或doGet方法，那么这个Servlet只能对POST或GET做出响应。如果开发人员想处理所有类型的请求（request），只要简单地实现service方法即可（但假如选择实现service方法，则不必实现doPost或doGet方法，除非在service方法的开始调用super.service()）** 

## ServletContext类【Application】

此类代表的是在Web应用服务器当中的一个Web工程，使用此类将在服务器当中发布的Web应用的信息封装在其对象当中，并且能用于和servlet容器交流的的servlet类【但是其却与Servlet并没有什么关系】，它定义了一个方法的集合。例如获得文件类型，分派调遣request对象或者写日志文件等。

​	而在JVM当中，每个Web应用有且仅有一个ServletContext上下文环境对象，通过使用此类在服务器当中描述Web应用与其Servlet交流并进行数据传输，一个web应用是servlet的集合和一个被安装在服务器的url命名空间下具体的子集的上下文，例如/catalog和可能被安装取道一个.war文件。

​	可以说ServletContext是用来描述服务器下的Web资源文件的上下文对象，而一般此类有以下作用特点：

   1）servletContext就是代表web应用的一个servlet类。也就是说一个web应用只有一个servletContext对象。

（2）servletContext是用来管理web应用下的资源的。

（3）servletContext是可以被所有访问其代表web应用的用户共享的。

（4）ServletContext是在服务器当中运行的，所以是在服务器环境下创建于销毁的。

ServletContext的生命周期：

创建：在服务器开启的前提下，进行项目发布时，创建一个ServletContext对象来描述与封装项目的信息与属性。

销毁：当发布在服务器上的工程被卸载或者服务器关闭时，此对象销毁。

注意：在ServletContext运行时最好不要放置太过庞大的数据在Web应用当中。

获取ServletContext对象

1、通过ServletConfig对象的getServletContext()方法获取到ServletContext对象

ServletConfig config = this.getServletConfig();

ServletContext con = conifg.ServletContext();前提是得有ServletConfig此对象。

ServletConfig 对象Servlet类当中用户管理与维护与ServletContext等对象之间的数据传输的一个对象，使用此类对象可以反射出ServletContext的一些信息，比如获取ServletContext对象等。可以说ServletConfig对象是Servlet类当中的配置文件对象。所谓的通过局部获取全局，其实就是Servlet通过ServletConfig配置对象来获取到全局的ServletContext对象。

2、通过实现HTTPServlet接口，在HttpServlet的父接口当中有相对应获取ServletContext对象的方法this.getServletContext();

ServletContext con = this.getServletContext();

### ServletContext对象的作用

ServletContext表示一个Web应用的上下文对象，可以获取Web资源下的所有信息，其作用如下：

1、获取全局初始化参数

在创建Web应用的对象时，需要加载一些初始化参数，使用描述Web应用的ServletContext对象可以获得相应的初始化参数操作，例如:getInitParameter();获取XML配置文件中的元素。但是此元素也只能获取相应的能识别的元素名结构，如context前缀为前缀的元素体，如

~~~xml
<context-param>
<param-name>driver</param-name>
<param-value>com.mysql.jdbc.Driver</param-value>
</context-param> 
使用getInitParameter("driver");可以获取相应的mysql驱动，就像使用数据库C3P0的xml配置文件一样。
~~~

2、获取Web应用下的资源的绝对路径

通过ServletContext对象，使用getRealPath("相对路径");可以获取到发布到Tomcat内部的工程下的We通过应用资源文件，使用此方法获取依据是相对于Web应用工程的路径，也就是可以通过路径获取如/Web13 工程下的所有资源。在Tomcat当中，存储的Web资源通常都是接受工程下的WebContent 文件，WebContent 此文件存储的是发布到Tomcat内部的Web应用资源，而src下的java Class字节码等资源则是存储到classes路径下。

获取Web资源的绝对路径有两种方式：

1、通过getRealPath获得相对于Web应用路径下的资源；如：

~~~java
String path  = context.getRealPath(“/a.txt”);
获得工程路径下的a.txt资源
String  path = context.getRealPath("WEB-INF/b.txt");
获得发布到Tomcat服务器内部下的工程目录下的WEBINF下的资源
~~~

2、使用类加载器

在Tomcat读取src发布到Tomcat下的classes目录中的文件都是可以使用同类加载器， 专门加载classes下的不同的类。所以可以通过ServletContext类获取Web应用资源类加载器以及具体资源名来获取指定资源的绝对路径。如：

~~~java
String path = ServletDemo.class.getClassLoader().getResource("a.txt").getPath();
反射出描述Web应用资源的类并通过给定具体文件名称在此classes文件当中寻找其绝对；路径
~~~

3、ServletContext是一个域对象

域对象指的是能够存数据的区域所实例化出的对象。就好比ServletContext对象就是一个用于描述Web应用以及存储其Web资源的区域，Servlet就是通过ServletContext对象来寻找具体的Web资源。同时ServletContext对象区域当中存储的数据是一个共享的区域，即每个能够访问此对象的Servlet都能向其中存储并获取数据。由此可以发现，一个Web工程当中，只能有一个ServletContext，以及多个Servlet。

三大域对象：Session ,  ServletContext 和 Request

存储数据

~~~java
ServletContext con = this.getServletContext();
con.setAtrribute("User",new User());
【键【String】：值【Object】】

使用Servlet存储数据到ServletContext中
~~~

取出数据

~~~java
ServletContext con = this.getServletContext();
con.getAtrribute("User");
通过键值对的形式指定键来获取相应值
~~~

删除数据

~~~java
ServletContext con = this.getServletContext();
con.removeAtrribute(String name);
根据键删除指定的键值对数据
~~~

## HttpServletResponse类

此类是ServletResponse下的一个子接口，在ServletResponse当中执行的响应方法是service()，HttpServletResponse在继承其父接口ServletResponse的同时覆盖了service()方法并依据客户端提交的方式将其分离出两种响应方式doGet()/doPost()两种方法，这两种方法同时也将参数设置为HttpServletRequest与HttpServletReseponse两个继承并扩展了ServletRequest/Response两个对象的子类，此类的功能比其父类的功能更加强大。

而在Tomcat启动HttpServlet类创建并调用doGet()/doPost()方法的时候，其实传递的Response是一个null对象，因为Response对象内容的获取，是要经过从Servlet的响应信息当中抽取出，并将其放置在Response缓冲区当中。Response缓冲区是用于存储doGet()与doPost()方法的响应信息，而Tomcat最终返回给客户端的响应信息也是从Response缓冲区当中抽取出来的。

​	但是对于返回给客户端的响应头与响应行数据，其实是Tomcat内置引擎在获取到Response缓冲区的信息之后，根据抽取到的响应信息以及Request当中的请求信息编写出对应的响应行与响应头数据返回给客户端，由此可以发现，其实Tomcat只是给了一个可以用于操作响应信息的Response对象，真正要返回给客户端的数据还是Servlet类自己执行的。

​	Response执行过程如图：

![](servlet-media\Response执行过程.png)

能够得到Response对象之后就能针对于响应消息分别对响应行，响应头与响应体进行设置。

响应行：设置状态码

~~~java
setStatus(int sc); 
~~~

​	通过以数值的形式来代表相应的状态描述，Tomcat会根据自行设置的状态码描述出相应的状态。但是状态码一般都是Tomcat服务器根据响应过程的状态自行添加状态码的描述，所以一般不自己手动设置。

重定向：重定向指的就是当客户端发送最初始的请求给服务器的Servlet但是其并没有客户端想要的资源，此时Servlet就会告诉客户端哪个Servlet下有其想要的资源，当客户端选择确定访问时，就会自动的去寻找第二个Servlet，此时的状态在服务器看来就是重定向状态，意为重新定义资源方向。

特点：

~~~
1、客户端会访问服务器多次

2、客户端的地址栏中的地址会自动跳转到另一个资源下的地址。
~~~

设置一个指定的Web资源为重定向资源，需要两个参数：

~~~
1、设置响应头为302【response.setStatus(302);】

2、添加响应头数据信息：Location以及最终要跳转的资源地址：
response.setHeader("Location","/Ensemble.des.WebApplication/Servlet2【以Web工程为首路径】");

但是为了简便开发，且由于跳转资源路径是可变的，所以设计出简便开发的方法：

response.sendRedirect("【资源路径】");

使用此方法只要传入需要跳转的资源路径即可。
~~~

设置定时刷新的头数据。

~~~
使用setHeader("refresh","5;url=【要跳转的资源路径】");

为资源设置定时刷新的头数据之后，访问此Servlet下的资源会按照refresh 的配置进行刷新等待时间与路径跳转的操作。如：

response.setHeader("refresh","5;url=http://www.baidu.com");

5秒延迟后会自动跳转到百度页面。	

~~~

响应头：

通过Response对象设置响应头的方法主要有addxxx()与setxxx()两种形式，分别为添加和设置。主要有以下方法：

~~~java
addHeader(String name,String value);
通过键值对的形式设置指定键的数据值。通过此方法设置响应头数据可以指定添加任何类型的键值对响应头信息
addIntHeader(String name,int value);
通过键值对的形式，设置在响应头当中有关于Int类型的数据
addDateHeader(String name, long value);
通过键值对的形式，设置在响应头当中代表修改时间与上次访问时间等的时间数据信息。其中long 值指的是时间的毫秒值，一般以时间戳为准。
setHeader(String name,String value);
通过键值对的形式设置已存在的任何类型的数据值，如果有重复键，除了Int值的数据信息之外都会并列一起显示。
setIntHeader(String name,int value);
设置有关于数值类型的数据信息，如有重复键会将其覆盖。
setDateHeader(String name, long value);
设置有关于时间的数值信息，如有重复会覆盖。
~~~

响应体：

​	通过使用输出流 PrintWriter/PrintStream 向Response缓冲区当中写入数据，当方法执行完成之后，Tomcat引擎会依据Response对象在Response缓冲区当中通过输出流写入的数据抽取出相应的数据，并组成响应体返回给客户端，客户端再通过http解析，将服务器返回的http响应体解析成最终显示的内容。如：

~~~java
PrintWriter writer = response.geWriter();
writer.writer("hello my response!");
~~~

响应体的编码解码：

其实在Response缓冲区当中有一个相应的默认内置码表，ISO-8859-1，所以在Response对象往Response缓冲区当中写入数据的时候，有可能会出现编码冲突的问题，这时候就需要向Response创建输出流对象的同时设置Response缓冲区的编码，通过使用serCharacterEncoding("【编码集】");方法来完成，此方法的作用是设置Response缓冲区的编码集。如：

~~~java
response.setCharacterEncoding("UTF-8");
~~~

在使用此方法修改Response缓冲区要查询的码表之后，也需要在进行响应体传输的时候，告知客户端要使用的编码集才能正确的显示写入的数据内容，因为客户端的流量器有内置的许多码表，其在没有任何对象指定显示的内容要使用的码表之前，其会依据本地系统的内置码表使用相对应的码表，如中文系统使用GBK，浏览器也会默认使用GBK。所以为了正确显示响应体内容，就需要告知客户端指定解码的编码集，响应行是用于表达状态的，响应体是用于显示内容的，而响应头是可以用于设置与修改客户端与服务器之间数据传输的属性修改，所以利用响应头的功能来完成指定客户端的解码编码集的操作，通过使用	"Content-type"	配置来完成。如：

~~~java
response.setHeader("Content-Type","text/html;charset=UTF-8");
响应体  文本类型是HTML 格式的网页，使用的编码集是UTF-8 。
其实只是告知响应端使用的是UTF-8编码集，客户端会依据响应体的属性修改并匹配的属性以正确的显示内容。
~~~

也可以使用简写形式：

~~~java
response.setContentType("text/html;charset=utf-8");
~~~

## 文件下载

文件下载的原理其实就是将资源配置相应的Servlet进行发布并放置在服务器当中，当客户端选择资源链接时就会完成文件拷贝的操作将服务器上的资源通过IO流的技术，先读取服务器主机上的资源文件，然后通过ServletOutputStream写入Response缓冲区，然后通过服务器拷贝到客户端主机上。

但是文件下载也会出现一些情况：

1、当客户端没有相应的mp3,mp4等播放插件时进行解析时，只能提供下载方式将资源拷贝到客户端。

一般文件下载，都是通过链接的形式与客户端之间进行通信交互，因为链接是要打开服务器的资源，所以链接形式会比较常用。而由于因为客户端的浏览器会根据自身的插件环境是否能解析服务器上的资源而决定文件是直接解析出内容还是以附件形式打开【下载】，如果此时想要约束某一文件打开方式，可以通过服务器编码，约束响应头属性告知客户端的形式来完成约束浏览器打开资源的方式。

代码示例：

~~~java
package com.huang.ResponseDemo;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

import javax.servlet.ServletException;
import javax.servlet.ServletOutputStream;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class downloadServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public downloadServlet() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		//通过客户端传递过来的信息获得指定的具体资源名称来进行具体操作
		String filename = request.getParameter("filename");
		/*要下载的文件类型，其实在Tomcat内部之所以能区分资源的类型是什么，其实靠的是其web.xml文件配置下的mime-mapping  
		 * 配置映射，此映射表明的是资源经过Tomcat服务器引擎检测时进行区分的文件类型，以此来进行更具体的文件操作，此类型也叫MIME类型，
		 * 客户端将Tomcat服务器区分下来并发送过来的MIME类型文件来进行具体的解析或下载操作
		 * 简单理解  就是文件类型解析。
		 * 在服务器接收到Response发送的文件名之后，通过文件的后缀名来解析出具体的文件类型。
		 * */
		response.setContentType(this.getServletContext().getMimeType("filename"));
		
		//在创建Response对象之前，设置响应头信息，通过设置头信息，告知客户端的浏览器以附件形式打开文件。通过  Content-Disposition 配置来完成。
		//Content-Disposition 配置的语法 ： 给定代表相应类型的属性信息，如 attchement 【附件】 来告知客户端此文件是个附件类型的文件资源。然后 通过 filename =  【具体文件名】  来完成针对于相应文件的解析方式
		response.setHeader("Content-Disposition", "attchement;filename="+filename);
		
		//获得资源的绝对路径，， 资源存储的父目录+具体文件名
		String path = this.getServletContext().getRealPath("download/"+filename);
		InputStream  in = new  FileInputStream(path);
		ServletOutputStream out = response.getOutputStream();
		int len=0;
		byte arr[]= new byte[1024];
		while((len=in.read(arr))!=-1){
			out.write(arr, 0, len);
		}
		in.close();
		out.close();//输出流可以不用手动关闭，因为Tomcat会自动内置关闭输出流
	}
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}

}
~~~

## 文件名中文乱码问题

在从服务器上下载的文件名出现的中文乱码问题，原因其实是因为在客户端在根据文件名解析的时候如果服务器Response没有对文件名进行执行的编码以及解码形式，那么客户端会默认使用其内置的编码集进行解码，如Firebox是base64编码集，MSIE是ISO8859-1编码集，这就会导致中文乱码文。

​	同理，ServletResponse对象没有对资源的文件名进行指定的编码，那么服务器也会使用其默认的编码集进行编码。

而解决此问题的方式就是对文件名进行编码设置，而在进行编码设置的时候，由于每个浏览器的内置编码集不同，所以也要进行区分的编码，针对性的对指定浏览器进行编码转换。需要获取到浏览器的版本以及名称，通过请求头属性，因为客户端发送的请求头当中包含着对浏览器的一些属性信息，包括指定的浏览器名称，版本等待，通过Request对象获得请求头当中的User-Agent值信息。如Firebox 请求头信息：

~~~java
User-Agent：Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:62.0) Gecko/20100101 Firefox/62.0
  由于每个浏览器的请求头当中都会包含有 其浏览器的名称，如Firebox/62.0此时就可以针对此键值对信息获取到浏览器并进行针对性的编码转换操作。
~~~

通过使用request.getHeader()方法

代码举例：

~~~java
String filename = request.getParameter("filename");
filename = new String(filename.getBytes("ISO8859-1","UTF-8");//第一时间将请求头当中传递过来的客户端选择的文件名获得并将其修改编码集。 
//根据请求头当中包含有客户端浏览器属性信息的值获得相应的浏览器信息，以便根据此信息来针对于浏览器进行操作
String agent = request.getHeader("User-Agent");
String filenameEncoding="";
//如果User-Agent当中包含有MSIE信息表示为IE浏览器就针对于IE浏览器进行文件名的编码转换
if(agent.contains("MSIE")){
    //创建另一个变量用于代表编码转换后的文件名，将原先的文件名转换为相应的编码集之后存储于其中，IE浏览器使用URLEncoder类来完成。
   filenameEncoding = URLEncoder.encode(filename,"UTF-8");
    filenameEncoding=filenameEncoding.replace("+"," ");
}else if(agent.contains("Firebox"){
    //Firebox 浏览器由于是一个特殊的编码集BASE64，所以使用相对应编码集类来完成。
    BASE64Encoder base64 = new BASE64Encoder();
    
    filenameEncoding = "=?utf-8?B?" +base64.encode(filename.getBytes("utf-8"))+"?=";
    //getBytes()的作用是因为这个是String类型，在转换编码集的时候，在内部是以字节形式来识别的，所以需要将其转换为字节类型才能分辨。
}else {
    //其他浏览器
    filename = URLEncoder.encode(filename,"utf-8");
}
~~~

需要注意的细节点：

1）getWriter()与getOutputStream()获取流的方法不能同时调用，因为一个Response对象只能同时有一个流存在，如果同时调用两个获取流的方法会报出以下异常。

HTTP Status 500-getWriter() has already been called for this response.

表明getWriter()方法已被调用。

2)response对象获取的流不需要手动关闭，Web容器会自动检测并将其关闭

**重点：浏览器首次发送请求后经过Http协议在服务器端Servlet执行顺序：构造方法->init方法->service方法->doGet方法(若是Post请求则先经过doPost方法,这是传下来的习惯)->destory方法(此方法是在服务器关闭时才会调用)**

## HTTPServletRequest类

HttpServlet接口：此接口是GenericServlet下的一个子接口，其功能比其父接口GenericServlet功能更加强大，并且覆盖service()方法并将其方法的执行过程转化成由客户端发送的get与 post等方式生成相应的doGet()/doPost()等方法，用于相应操作。但是其实内置本质还是service()方法的执行内核。

此类是HttpServlet下的一个实现子类，代表Http请求对象。

当客户端发送请求到服务器的时候，服务器内核会将请求内容封装成一个request对象并创建HttpServletRequest对象 通过多态的形式传入doGet()/doPost()方法中运行，当相应的Servlet类接收到对象并使用init()方法初始化Servlet对象之后，执行doGet()/doPost()方法，其中HttpServletRequest对象用于请求对象操作，HttpServletRespoonse对象用于响应操作，Response对象通过writer/OutputStream字符/字节流将要返回的数据写入Response缓冲区当中，当doGet()/doPost()方法结束之后服务器从Response缓冲区当中抽取数据并结合Servlet自身的特点以及缓冲区中的数据组成相应的响应体返回给客户端。

由此可以发现，其实Response缓冲区是另外一个开辟在Tomcat内部内存当中的一个内存区域，专门用于缓冲数据，只不过因为流是Response对象开启的，所以其与Response对象关联【缓冲区专门装饰流，流中的数据由对象写入，相当于间接为Response对象服务】。

在HttpServletRequest当中，一般只有表单提交数据的时候使用的是post提交方式，其他的数据提交使用的都是get方式。

Request请求行包括了 请求方式 ，资源地址以及HTTP协议版本。

请求头则包括了浏览器对服务器发送的一些信息。

请求体包含的是用户访问指定页面的资源时所提交的数据。此数据被封装成HTTP协议数据包发送到服务器上。

常见方法：

**请求行：**

​	获取客户端的请求方式：

~~~java
String  getMethod();
~~~

​	获取请求的资源地址：

~~~java
String getResultURI();
URI ： 指的是全局定位类型的资源表现形式，可以概括任何类型的资源地址。也叫统一资源 定位符。 
String getResultURL();
URL：一般指网络的资源地址，是URI的小弟。
String  getContextPath();
获取当前Web工程的首路径，如/Ensemble.des.WebApplication
String getQueryString();
获取请求资源路径后的参数字符串数据。如：username=zhangsan&paassword=123 但是此方式需要用拆分字符串的方式来获取信息。不常用。且需要注意的是由于此方法只能通过请求行获取数据，且get请求方式是直接将数据写入地址发送服务器，所以只能获取get请求方式的信息，post请求方式的数据都是存储在请求体当中存储。
~~~

get提交方式：

![](servlet-media\query.png)

getQueryString();方法只能获取地址栏上的信息

注意：可以使用ping 指令绕过DNS服务器直接访问外网的IP地址。

如：![](servlet-media\ping.png)

post提交方式：

![](servlet-media\post.png)

**请求头：**

~~~java
//获取上一次访问时间参数
long  getDateHeader();

//通过键获取指定的头信息
String getHeader(String name);

//将请求头中所有的键信息都装入枚举集合当中存储
Enumeration getHeaderNames();
其中referer 信息表示访问者来自于哪一个资源地址，通过哪里来到这里访问
//在请求头中根据键信息获取可能会并列存的值信息
Enumeration getHeaders(String name);

//通过键获取Int类型的头信息
int getIntHeader(String name);
~~~

其中 referer键值对可以用来做网站的防盗链，因为referer记录的是此网页页面跳转的来源地址，如果当偷了某个链接到自己下的Web工程去，那么referer键值对记录的就会是从盗链者Web工程下的地址，那么就表明此链接已被盗取，而这时可以使用此值来进行一定的防范，规定此值的来源地址一定得是源链接的域名，否则不能进行观看，因为盗链者也是通过将连接copy到其Web工程下，意味着是让用户间接通过盗链者的Web工程去访问源链接，这时盗链者的域名就会去访问源链接，这时就可以进行对网址来源规范。

需要注意的是：如果是手动的写入【第一次访问】到同一个项目，那么就是为空。

**请求体**：

常用方法：

~~~~java
String  parameter = request.getParameter(String name);
//根据键获取相应的请求体值
String []values  = request.getParameterValues(String name);
//根据指定的键获取其多个并列的值
Enumeration[] values = request.getParameterNames();
//获取当前请求体当中所包含的所有键
Map<String,String []> map  = request.getParameterMap();
//获取所有的键值对存储到Map集合当中，使用其内部接口Map.Entry来完成键值对的获取，不需要使用Set集合。
~~~~

代码举例：

~~~java
request.setCharacterEncoding("UTF-8");//设置Request对象存储的解码时使用UTF-8编码集
String  name = request.getParameter("username");
//取出单个值
String  names[] = request.getParameterName();
//将获取到的所有键存储到数组中
for(String nameofarray : names){
    System.out.println(nameofarray);
    //使用循环遍历依次取出相应的值
}
//将获取到的所有键值对信息存储到Map集合当中
Map <String ,String []> map = request.getParameterMap();
//直接使用Map.Entry接口的方法进行键值对数据的传递
for(Map.Entry<String ,String []> map : map.entrySet()){
    System.out.println(map.getKey());
    //将从集合中获取到的值信息存储到变量中取出
    for(String values : map.getValues()){
        System.out.println(values);
    }
}
~~~

以上方法get方式也可以使用。

#### Request的请求转发与重定向的区别

重定向指的是服务器重新发送一个资源地址给客户端，让客户端自己去访问的该地址，由于是一个新的资源地址，所以地址栏会改变成一个新的地址。

重定向一般使用于客户端访问外网地址的时候使用【相对于当前第一次访问时 的Web资源而言】。也就是重定向最终返回的资源不是该Web工程下的资源。因为重定向是地址动态改变的，所以能访问任意网页。

**使用 response.SendReirect("资源路径")方法来设定跳转的页面资源sendRedirect只能用response调用，可以用相对路径（直接用），也可以用相对路径（需加应用路径）**  

转发值的是服务器内部直接进行资源地址的改变操作，然后一次性的将最终的资源在原有地址的基础上给客户端访问。

转发一般使用与客户端访问内网地址的时候使用【相对于当前第一次访问时 的Web资源而言】。由于转发地址是不变的，所以只能是在指定Web资源内进行跳转页面。

如图：

![](servlet-media\重定向，转发.png)

### **转发器**

转发器指的是能在服务器进行转发操作时，使用到的工具类，此工具类可以完成Web应用之间资源的转发操作，其有两个方法：forword()  和 include()。

其中forword(request，response)方法 是进行转发的方法，参数为Request请求对象以及Response响应对象，意为将Servlet1的请求据信息以及响应数据信息给Servlet2，将其Servlet2类的资源提取到Servlet1类的请求与响应对象当中存储一并返回给客户端，这就能实现在地址不变的情况下给定不同的资源。

代码举例：

Servlet1

~~~java
//向Request请求对象当中存储信息，用于对Servlet2类表明来意
request.setAttribute("name","tom");
RequestDispatcher dis = request.getRequestDispatcher("/Servlet2");
//获取转发器
dis.forword(request,response);
//将本Servlet类的请求与响应对象发送给Servlet2类，获取其数据并存储到发送过去的request与response对象当中。
~~~

Servlet2

~~~java
Object obj = request.getAttribute();
//获取相应的request请求对象当中存储的数据
response.getWriter().writer("sdad");
//Servlet2当中的响应数据存储到Servlet1的response响应对象当中
request.removeAttribute("name");
//根据键删除相应的存储在request区域当中的数据信息
~~~

**需要注意的：不能再转发的作用范围内同时使用重定向，这样会造成冲突。必须在转发作用域之后或之前使用。**

request域对象的作用域：一次访问的过程当中，因为一访问就会创建相应的request对象进行请求操作，只要关闭访问request对象也会结束，所以request对象的作用域就在一次的访问过程当中。而ServletContext的作用域就是用户在服务器当中Web资源从开始启动到结束的过程中。

getRequestDispatcher()分为两种调用方式，一种是Request对象调用，一种是使用getServletContext()调用，不同的是request.getRequestDispatcher()方法可以指定相对路径，也可以指定绝地路径。而this.getServletContext().getRequestDispatcher()只能是使用绝对路径。

注意:之所以request对象能使用相对路径来调用getRequestDispatcher()方法是因为其在getRequestDispatcher(url) 内部封装了ServletConetxt.getRealPath()获取相应的项目的根路径再通过字符型连接从而获取一个完整的路径。

客户端地址：

​	指的就是客户端向服务器外部访问指定资源时输入的地址，如：

​	http://localhost：8080//Ensemble.des.WebApplication/index.html

一般都需要指明Web应用名称

服务器地址：

​	指的就是服务器内部之前转换地址时输入的地址。如：

​	/Servlet2

一般都不需要指明Web应用名称



### 中文乱码问题

中文乱码问题底层原因：

之所以会出现中文乱码是因为在底层当中，客户端查询发送的数据使用的是ISO-8859-1编码集，而服务器解码使用的编码集是UTF-8,在编码集不对应的情况下，就出现了中文乱码问题。解决中文乱码问题的方式可以通过对数据再次进行编码解码操作，使其使用正确的编码集解码出数据。如：

数据 ----- ISO-8859-1 编码 -----  UTF-8 解码  >  乱码数据 -----  重新使用UTF-8编码  ------   使用UTF-8解码  >  正确数据。

代码示例

~~~java
String username = request.getParameter("username");
username =  new String(username.getBytes("ISO-8859-1"),"UTF-8");
//按照其原有编码集形式解析成二进制数据，再使用UTF-8编码集进行编码
~~~

此方法get / post 方式都可适用。

post方式【get方式不可用，因为get提交方式数据是存储在请求行的地址栏上的，而post方式的数据是存储在请求体当中的】：

~~~java
request.setCharacterEncoding("UTF-8");
//如果数据提交方式仅为post方式，那么可以直接使用设置请求对象的默认编码集即可
~~~

### 总结：

Request 是一个有一定作用范围的域对象，可以用于存储请求数据，向服务器内部以及服务器外部的资源对象进行沟通交流。Request对象的常见方法：

获取单行数据：

请求行：【获取】

~~~java
String  request.getContextPath； 获取当前Web资源的名称路径

String request.getMethod(); 获取客户端的提交方式

String  request.getSchema();  获取客户端与服务器之间数据传输的协议【http】
~~~

请求头：【获取】

~~~java
String  request.getParameter("name");通过键获取指定的请求参数值

String[]  request.getParameterNames();//获取所有的请求参数键

Enumeration[]   request.getParameterValues("name"); 获取指定头的键其所有并列头数据

String  request.getHeader("name")//根据键获取指定的头键值对信息

String  request.ContextPath();获取当前的Web应用路径

String request.getAuthType();获取当前Servlet的认证方案的名称

String request.getQueryString(); 获取客户端提交的所有数据信息

String  request.getRequestDispathcher("path").forword(request,response)；规范将当前Servlet类下的页面准备转发到指定页面，并将请求与响应对象一并发送过去

String  request.getAttribute("name");根据指定键获取到Request域对象当中存储的信息。

Map<String,String[]>	request.getParameterMap();将请求头的所有请求参数的映射关系封装到Map集合当中。
~~~

请求头：【设置】

~~~java
String request.setHeader("name","values");设置响应的请求头键值对

String  request.setCharacterEncoding("UTF-8")设置Request对象当
中数据查询的编码集为UTF-8
    
response.setContentType("text/html;charset=utf-8");//设置返回
的数据为UTF-8 编码
~~~

重定向：

~~~java
response.sendReidrect("path");重定向到指定页面，会改变原有地址，因为访问的是外网地址
~~~

中文乱码

~~~java
get提交方式：【使用重新编解码的形式解决】
String  pa = new String(pa.getBytes("ISO-8859-1"),"UTF-8");
重新以ISO-8859-1的编码再使用UTF-8解码
post提交方式【直接设置Request对象中的编码集为UTF-8，因为Post提交方式的请求参数数据都存储在Request域对象当中】
request.setCharacterEncoding("UTF-8");
~~~



其他

~~~java
Map<String,String[]> map = request.getParameterMap();
		//BeanUtils工具类的工作原理：其将从Map中查出的数据按照顺序封装到指定JavaBean实体类当中的属性变量当中，以key:vlaue的形式存储
		User user = new User();
//注意：必须要数据库的名称与JavaBean类的属性名称一致才能存储
			BeanUtils.populate(user, map);
			//将Map集合的键值对反射到对应的实体类当中，只要Map集合与实体类当中的名称一致就能自动将其Map集合当中的键值对映射关系封装到其类当中
UUID.randomUUID().toString()// 随机字符串
~~~



~~~java
String request.getRequestURI();//获取统一资源定位符路径

StringBuffer  request.getRequestURL();  获取当前Servlet类的资源路径

//获取本地IP地址  0:0:0:0:0:0:0:1
		String str2 = request.getLocalAddr();
		
		//获取本地主机名  0:0:0:0:0:0:0:1
		String str3 = request.getLocalName();
		
		//获取服务器端口  8080
		int str4 = request.getLocalPort();
		
		//获取服务器域名名称：localhost 本地服务器
		String str5 = request.getServerName();
		
		//获取静态资源要寻找以及调用的Servletmapping配置类虚拟资源地址  ：/QueryRequest
		String str51 = request.getServletPath();
		
		//获取详细的Servlet类的路径信息 ： http://localhost:8080/Ensemble.des.WebApplication/QueryRequest
		String str6 = request.getPathInfo();
		
		//获取当前Web应用路径
		String str7 = request.getPathTranslated();
		
		//获取HTTP版本信息  HTTP/1.1
		String str8 = request.getProtocol();
		
		//获取当前资源数据传输之间使用的协议  http
		String str9 = request.getScheme();
		
		//获取访问的客户端的IP地址  0:0:0:0:0:0:0:1
		String str10 = request.getRemoteAddr();
		
		//获取访问的客户端的主机名  0:0:0:0:0:0:0:1
		String str11 = request.getRemoteHost();
		
		//获取访问的客户端的端口信息  62703
		int str12 = request.getRemotePort();
		
		//获取访问的客户端的指定用户【Windows也是多用户多任务机制】
		String str13 = request.getRemoteUser();
~~~





## 会话技术

会话技术指的就是客户端与服务器端之间的数据交流使用到的技术，分别为Cookie【客户端】以及Session技术【服务端】。会话可以简单理解为客户端的浏览器通过链接访问到服务器端的Web资源并建立相应的Servlet类进行数据传输的整个过程，访问结束，会话也随之结束。	

例如：用户打开浏览器，输入一个百度网址，当页面显示时意味着客户端与服务器已经连接上了，会话过程就开始了，一直到用户**关闭浏览器**，与服务器的连接中断，会话过程结束，因为Cookie数据是存储在每个用户的浏览器上的，意味着浏览器专门为Cookie开辟了一个空间用于存储用户访问其他网址与服务器会话时产生的Cookie数据，所以关闭浏览器也相当于是关闭了Cookie数据内存。而Cookie数据的产生其实是由服务器发送给客户端的，客户端提供Web资源，用户访问服务器，在此过程当中，服务器检测到用户做出的操作之后，将用户所操作过的数据信息记录下来存储在Cookie当中发送给客户端并让客户端存放于自身的内存当中。

而在客户端与服务器端之间进行会话时，会不可避免的产生一些必要的重要数据用于业务逻辑所需，而这时候，就需要一个空间用于存放此重要数据，如果使用request域对象的话，那么当结束访问时，产生的数据就会被清空，作用范围太小，而如果使用ServletContext域，由于此域下的数据都是公共共享的数据，当第二个客户端访问此Web资源之后，同样可以获取客户端一存储在ServletContext域下的所有数据，从而导致数据的安全性极低。

这时候就可以采用两种方式：

1、使用Cookie技术将会话中产生的重要数据存储在客户端上的浏览器当中进行缓存，可以减轻服务器的压力，但是数据安全性不高，用户可以删除浏览器的Cookie。利用此技术可以通过程序把每个用户的数据以Cookie的形式存储在其浏览器当中，当用户再次访问Web资源时，就会通过浏览器带着各自的Cookie数据一并发送给服务器，这样Web应用处理的就是用户各自的数据了。

2、在服务器端专门为此次访问的客户端IP地址【由于服务器端并不知道客户端是谁只能通过访问时传递过来的IP地址进行区分】开辟一个内存并使用Session技术将会话中产生的重要数据存储在服务器端，数据对用户不可见，安全性较高，但是服务器的压力增大。此技术为独享技术，利用此技术，服务器可以为每个用户单独创建一个独享的Session对象。由于Session对象是独享的，所以当用户访问Web资源时，其他Web再从各自用户的Session中取出数据为用户服务。

会话技术过程如图：

![](servlet-media\会话技术过程.png)

## Cookie技术

Cookie技术出现的原因：

​	在服务器端方面，由于是对外提供访问资源的，这就表明会有许多的客户端进行访问此服务器，而为了让服务器能更好的区分客户端的用户信息，从而对每一个用户都能进行单独合理的数据传输，不会因为用户信息太多而导致服务器无法完美的辨别哪些资源是哪个用户访问的，由此出现了以存储用户信息的方式来完成对用户信息的存储，让客户端访问时会自动带着自身的用户信息去访问服务器，服务器会根据客户端携带的信息来辨别具体用户，而用户携带的就是Cookie信息，Cookie信息一般存储在客户端自身主机上，记录的是用户与服务器之间在会话过程当中产生的数据。

​	例如：购物流程，在用户访问购物网站进行购物时，会有加入购物车的动作，而加入购物车代表着有数据产生，这时候加入购物车的商品信息就会与用户信息一起存储于自身的Cookie数据区域当中，当第二次访问此网址的时候就会携带Cookie记录来找到原先在购物车上添加的商品并以此记录进行多次访问而不会导致数据因为会话过程结束而丢失。

Cookie执行过程。如图：
![](servlet-media\Cookie执行过程.png)

Cookie技术的实现原理就好比现实生活中的超市，在我们去超市购物时【用户访问】，超市都会发一张会员卡【Cookie】会员卡中记录有自己的消费额度和累加积分【Cookie记录会话数据】，顾客一旦接受了会员卡【客户端接受Cookie信息】，以后每次访问该超市时，都可以使用这张会员卡【后期访问携带Cookie信息】，超市也会根据会员卡上的消费记录计算会员的优惠额度与累加积分【服务器根据客户携带的Cookie信息来区分用户的数据记录】。

Cookie数据信息是以键值对的形式存在的，将其设置在头文件当中让客户端与服务器接收并读取对方数据的属性来解析并操作。如：name = sss

Cookie技术的实现在服务器当中是以面向对象的形式存在的，也就是说服务器发送给客户端的Cookie其实是一个Cookie对象，其内部封装了服务器返回给客户端的Cookie数据键值对。

且Cookie对象信息再客户端与服务器之间传输的依据是以头文件信息进行传输的，也就是将Cookie设置在请求头/响应头当中让客户端与服务器去接收对方发送的Cookie对象值并操作。

创建Cookie对象

~~~java
Cookie cookie =new Cookie("Cookiename","CookieValues");
//创建Cookie对象以及其内部需要封装的属性值
~~~

发送Cookie对象

~~~java
response.addCookie("Cookiename");
//将指定的Cookie对象通过Response响应镀锡添加到响应头之后发送给客户端
~~~

如图：![](servlet-media\QQ截图20181023172521.png)其次如果用户还没有关闭浏览器的情况下再次访问服务器，则会依旧带着服务器发送给客户端的Cookie属性值。如：

![](servlet-media\QQ截图20181023172716.png)

**需要注意的是：Cookie对象当中不能设置中文！**

### **setMaxage(int seonds);**

由于Cookie对象的信息的存储级别为会话级别，也就是当客户端关闭浏览器时，会话结束，Cookie对象也会随之销毁并释放出内存。而为了让Cookie的数据信息持久化，可以采用将Cookie对象中的信息存储在浏览器相应的磁盘文件当中持久化存储起来，此操作需要通过cookie.setMaxage(int seconds【秒】);来完成，通过手动设置Cookie对象存在的秒数时间来设定Cookie对象的生命周期。如：

~~~java
cookie.setMaxage(60*10);
//代表要将Cookie对象的生命周期延长至10分钟，将Cookie对象的信息存储在相应浏览器磁盘下的文件10分钟，当10分钟到了之后会自动将其存储的Cookie对象信息删除。
~~~

并且在响应头当中会有相应的提示信息，如：![](servlet-media\cookiesetMaxage.png)

代表当前页面的服务器返回的Cookie对象要存在10分钟，直到后面对应的时间点才能销毁。

注意：

​	Max-Age =  0 时表明立即删除此Cookie信息，

​	MaxAge = -1时，表明将Cookie信息存放于缓存中，会话结束删除，一般情况下MaxAge都为 -1；

### setPath(String path);

由于在一般情况下浏览器接收到服务器发送过来的Cookie对象之后，浏览器不管是访问哪个资源都会携带Cookie信息，而为了让浏览器区分访问其他页面时是否携带相应的Cookie对象，可以通过cookie.setPath("String path")；来完成。

​	此方法的作用是服务器指定其产生的Cookie对象在客户端访问指定Web资源时才让浏览器携带Cookie对象信息，如果没有访问对应的设置的资源路径，就不让浏览器携带此Cookie对象。如：

~~~java
Cookie cookie= new Cookie("name","value");
cookie.setMaxage(60*10);
cookie.setPath("/Ensemble.des.WebApplication/CookieDemo");
//表明此Cookie对象只能在客户端访问/Ensemble.des.WebApplication下的CookieDemo资源时才让浏览器携带此Cookie对象。由于可能会指定外网页面，所以直接使用字符串路径表示。
~~~

需要注意的是，如果没有设置携带路径。如cookie.setPath("/");此设置代表只要是产生该Cookie对象的所在Servlet类的路径下的所有Web资源都会携带此Cookie对象。例如：/Ensemble.des.WebApplication/Demo/CookieServlet  此类产生了一个Cookie对象并设置cookie.setPath("/");，那么只要是访问所属类的父目录下的所有资源都会携带此Cookie对象，如/Ensemble.des.WebApplication/Demo/    。

### 删除Cookie对象

想要删除Cookie对象的方式就是重新使用另一个Servlet创建与指定删除的Cookie对象属性一模一样的Cookie对象，同名称，同路径，并且新的同名Cookie对象要设置生命周期为0秒，这就相当于是使用新Cookie对象覆盖旧的Cookie对象并将其生命周期设置为会话级别，这样当客户端访问专门用户删除Cookie对象的Web资源时就会将其原有的Cookie对象属性覆盖，并将其在会话结束后删除。

注意：一个站点最多设置20个Cookie对象。

## 异常注意：

```java
java.lang.IllegalArgumentException: An invalid character [32] was present in the Cookie value   
```

以上异常表示有一个不合法的字符出现在了Cookie对象当中， 如果Tomcat版本比较高，在addCookie()方法执行的时候，载入的Cookie属性值是不允许有空格等非法字符出现的，而[32]在ASCII码当中正好是空格字符，所以报出异常。

解决方法：尽量删除空格，避免在Tomcat解析数据时出现非法字符检测异常。



## Session技术

​	在客户端访问服务器端的时候，由于会产生一些重要数据，会使用Cookie技术将数据存储于客户端上让服务器以此辨别客户端的用户信息，但是由于客户端的用户信息可能会非常多，这就会导致服务器的压力过大，这时候为减轻服务器的工作压力，使其能够快速有效的辨别具体的用户信息，可以通过Session技术来完成此过程。

​	Session技术也是一个域对象，其主要用户存储客户端访问的会话数据。

### Session实现过程

​	Session技术是将会话数据保存到服务器端的技术，Session技术其实指的就是在客户端访问服务器时，服务器会根据会话过程当中产生的重要数据以及用户信息单独在服务器内部创建一个内存空间来存储用户信息。而为了更好的区分每个具体用户，Session对象都会为每一个会话过程当中涉及到的具体用户创建并发送一个Session编号，规范名称为 JSESSIONID  ，此编号会基于Cookie的形式发送给客户端，让客户端保存此JSESSIONID编号，当客户端再次访问服务器时，服务器会依据客户端携带的JSESSIONID编号来找到在服务器当中单独为其创建的Session空间以及其存储的用户会话数据，来单独为其服务。由此可以发现。Session此技术是基于Cookie技术而实现的过程。Session技术需要借助Cookie技术来存储每一个客户端的唯一标识JSESSIONID。

​	简单理解：客户端访问指定服务器资源页面，服务器按照会话过程当中获取到的用户信息为其专门创建一个专属的Session区域并将其会话数据存储于其中并将该Session对应的JSESIONID编号以Cookie发送给客户端，让客户端以Cookie形式保存。当客户端第二次访问服务器的资源时，会携带着JSESIONID值，服务器会根据客户端发送过来的请求头字段Cookie当中保存的JSESIONID编号来判断是否存在有对应的Session区域，如有则直接将已经存在的Session区域返回给客户端。如无则创建一个新的Session区域以及编号。

​	Session技术的实现原理就好比我们去医院看病【访问服务器】，医院会给每个病人一个就医卡以及ID编号【给一个Session编号】，当病人以后去此医院看病时【再次访问服务器】，医院可以根据就医卡的ID编号找到此病人以前的就医记录而更好的确认病人的信息【根据客户端回送的SessionID编号来对每个具体用户服务】。

​	执行过程如图：![](servlet-media\Session技术执行过程.png)

### 基于Cookie技术的好坏处

​	基于Cookie技术的好处是能通过Cookie形式存JSESSIONID编号让服务器以此Cookie信息找到其对应的专属Session区域以及数据，为其专门服务。

​	而坏处就在于，因为Cookie信息的生命周期是有限的，如果客户端的Cookie信息因为生命周期或其他原因被销毁了，那么意味着JSESSIONID也丢失了，这时，客户端就不能懈怠JSESSIONID让服务器找到其对应的Session区域以及其存储的数据。

### 创建Session对象

创建于获取Session对象可以通过request域调用getSession()方法来完成。如：

~~~java
HttpSession session = request.getSession(); 
~~~

在通过request对象调用getSession()方法的时候，其底层内部会在对request域当中含有的Cookie包含的Session信息【JSESIONID编号】进行判断，如果在Session区域当中有对应的JSESSIONID编号，代表此Session对象已经存在，就会通过ID号直接获取相对应的Session区域，如果没有改ID对应的Session区域，那么就会创建一个新的Session区域并返回一个对应的ID给request对象存储。

同时getSession()方法有两种重载形式，分别是：

~~~java
public  HttpSession getSession(boolean create);
public HttpSesion getSesion();
//以上的方法都是可以用来获取Session对象，但不同的是第一个重载方法会根据传递的boolean参数来判断是否创建一个新的Session对象，如果传递参数为false，返回null， 否则创建新的Session对象。而第二个重载方法是相当于第一个参数为true的重载方法，一定会创建或获取一个新的Session对象、
//需要注意的是，由于getSession()方法会产生返回会话标识号{JSESIONID}的Cookie头字段，所以，必须在发送任何响应数据之前调用此方法。
~~~

另，需要注意的是，客户端具体指明 的其实是浏览器，意味着一个浏览器相当于是一个客户端，所以在不同的浏览器上获取到的JSESIONID编号是不同的。

由于Session也是一个域对象，所以也能通过键值对的形式来设置其中的属性值。常见存储数据方法：

### **获取JSESSIONID编号**

~~~java
session.getId();
//获取当前创建好的Session区域对应的ID编号
~~~

### 存储数据：

~~~java
session.setAttribute("String name",Object parametes);
//设置Session对象的属性值，与Cookie对象一样，以Cookie的形式返回给客户端
~~~

### 取出数据

~~~java
session.getAttribute("String name");
//通过键获取已存在的Session对象的属性值
~~~

### 删除数据

~~~java
session.removeAttribute(“String name”);
//通过键删除当前携带的Session对象的指定属性值。
~~~

### 其他常见方法

~~~java
long getCreationTime(); 
//返回Session对象创建的时间，这个时间是创建Session对象的时间与时间戳之间的时间差毫秒表现形式
long getLastAccessedTime();
//返回客户端最后一次发送与Session相关请求的时间点，这个事件是发送请求的时间与时间戳的时间差表现形式
void setMAxInactiveInterval();
//用于设置当前Session对象可空闲的以秒为单位的最长时间，也就是修改当前会话中Session对象的超时限制的间隔时间。
boolean isNew();
//判断此Session对象是否是新建的
~~~

### 生命周期【重点】：

创建：当用户第一次访问并执行request.getSession()方法时创建。

销毁：

​	1）服务器【非正常】浏览器关闭时销毁。

​	2） 当Session的有效期存在时间过/失效时，Session销毁。服务器内部自动设定Session的工作有效时间为30分钟。

​	3）通过使用session.invalidate()方法手动销毁Session对象。

### 作用范围：

默认在一次会话过程当中，都使用的是一个Session对象，当会话结束，Session停止服务，不操作。

### Session的超时管理

​	当客户端第一次访问服务器某一Web资源时，Web服务器会创建一个相对应的Session对象。但是在HTTP当中，无法判断当前的客户端是否还会继续进行访问，也无法检测当前客户端是否已经关闭。所以即使用户已经离开了客户端，服务器也会保留与之对应的Session对象，而随着时间的推移，服务器存储的Session对象越来越多，从而导致服务器内存耗尽。

​	而为了解决以上问题，由此出现了超时管理的思想，以此来判断客户端是否还会继续访问。此方法规定在一定时间内，如果客户端没有对服务器资源做出任何操作，【例如鼠标选择页面，重新访问页面等操作】，那么服务器会认为客户端已经结束请求，并且会将与之关联的Session对象作为垃圾对象等回收到垃圾收集器一并进行从内存中进行销毁，如果在等待期间，用户又开始进行请求访问，那么Session对象重新生效，如果在浏览器超时后，客户端又进行了请求访问，那么服务器会再次重新创建一个Session对象以及ID编号返回给客户端为其服务。

Session对象的超时等待有效时间可以通过其Web应用路径或者所属服务器资源路径下的Web.xml文件下进行配置。如：

~~~xml
其默认值由Servlet容器给定。
<session-config>
    <session-timeout>30</session-timeout>
    	//单位为   分钟，此指Session超时等待有效时间为30分钟，30分钟一到用户还未进行任何操作，服务器就会自动将其作为垃圾进行销毁。
</session-config>
~~~

注意：如果设置Session对象等待有效时间为 0 或一个负值，则表明，此会话Session对象永不销毁。

代码举例：

~~~
HttpSession session = request.getSession();
if(session.isNew()){
    session.setAttribute("domain","huangkaijun");
	session.setManInactiveInterval(30);	 
}
~~~

### Session对象的持久化

在用户关闭了客户端之后，还想要通过getAttribute()方法获取到之前创建好的JSESSIONID及其Session对象的值，但是并没有访问创建Session对象的Servlet资源，这时候就导致由于客户端关闭会话结束Cookie也随之销毁，对应的JSESSIONID也随之销毁，所以用户无法在第二次访问的时候再次使用之前的Session对象，这是因为Session对象的ID存储是以Cookie形式存储的，一旦Cookie没有设置持久化就会连同这JSESSIONID以及Cookie而销毁。这时候可以再次借助Cookie的持久化设置，在创建于设置Session对象的同时，再重新创建Cookie对象， 将创建好的Session对象的属性原封不动的复制给新建的Cookie对象，并让此Cookie对象设置持久化功能，这样新Cookie就能带着源Session对象的值持久化存在。代码举例：

~~~java
HttpSession session  = request.getSession();
session.setAttribute("name","localhost");
String Id = session.getId();
//源Session对象，以Cookie的形式发送给客户端，但是此Cookie并没有设置持久化

//创建一个新的Cookie对象，将其Path name 内容一并复制
Cookie  cookie = new Cookie("name","localhost");
cookie.setPath(session.getContextPath());
cookie.setMaxage(60*30);//设置持久化时间为30分钟
response.addCookie();
~~~

**简单理解就是用新的持久化Cookie对象代替旧的会话级别的Cookie对象。**

## URL重写实现Session跟踪

​	在客户端与服务器之间数据的产生以及存储都是以Cookie的形式来完成的，但是如果某些客户端禁止了浏览器使用Cookie，这样就会导致Session功能的实现，无法有效的保存客户端与服务器端之间会话产生的重要数据，一旦服务器因为客户端禁用了Cookie，就会导致服务器无法获取到Session对象的ID属性，于是服务器会认为此次会话是新的会话，从而将数据清零重来。

​	而为了避免此问题的发生，考虑到可能有些浏览器不支持Cookie技术，所以Servlet的规范引入了一种 **URL重写机制**  来解决此问题。通过使用URL路径来保存Session 对象的数据。

​	URL重写机制的实现原理：**所谓URL重写指的就是将Session对象的会话标识号以及名称以参数键值对的形式写入到URL超链接路径当中去，**对于Tomcat解析者而言，其实就是将[JSESSIONID ]作为参数名，将编号的值作为参数值的形式附加到URL超链接当中。当用户通过链接访问了服务器的资源之后，此时链接会将Session对象一并包含在内写入到地址栏上【请求头】发送给服务器，当服务器接收到客户端通过URL重写发送过来的Session数值之后就能拿到相应的Session会话编号从而创建新的或寻找存储在服务器的Session区域。

​	在HttpServletResponse接口当中扩展了以下两个方法以完成URL重写机制的过程。如：

~~~java
encodeURL(String url);
//作用：用于对超链接和表单的action属性中设置的URL进行重写，也就是指将Session对象的JSESSIONID以及会话标识号键值对附加到超链接要访问的链接路径上，以及表单提交数据的资源地点中，这样当用户点击超链接或者提交表单时，就能附加相应的Session对象给服务器，服务器也能依据此Session对象创建Session区域以存储用户访问过的链接数据以及表单数据。

代码举例：
PrintWriter writer = response.getWriter();
HttpSession session = request.getSession();
//注意：因为要附加Session对象，所以首先的要有Session对象可用于附加操作。
//创建一个准备附加的Session对象，里面包含有服务器给定的标识号
String url ="/Ensemble.des.WebApplication/ListBookServlet";
String newURL = response.encodeURL(url);
//将本Servlet当中创建好的Session对象附加到此路径上。
writer.writer(book.getName()+"<a href="+newUrl+"></a>");
//当用户点击新超链接时就能一并获取到附加的Session对象的属性键值对

~~~

~~~java
encodeRedirectURL(String url);
//作用：用于对传递给指定Servlet的sendRedirect()方法的URL进行重写。也就是指将需要附加的Session对象的JSESSIONID以及会话标识号键值对附加到重定向的指定网页资源，这样也就能记录用户指定重定向的资源地址以及其中产生的数据给服务器了。

代码举例：
HTTPSession session =request.getSession();
String url="/Ensemble.des.WebApplication/PurshBookServlet"
String newURL = response.encodeRedirectURL(url);
//作用，将本Servlet下创建的Session对象附加到指定的超链接连接中，此用于重定向操作。
response.sendRedirect(newURL);
~~~

效果示例：![](servlet-media\Session跟踪.png)

**【将要访问的Servlet资源与Session对象属性键值对附加在一起，这样当客户端访问此资源时服务器就能获取到来自客户端的请求当中所包含的Session属性键值对从而根据会话标识号为其开辟Session区域并保存其数据】**

需要注意的是，无论浏览器是否支持Cookie技术，当用户第一次进行访问时，由于服务器不知道用户的浏览器是否支持Cookie技术。所以在第一次相应的页面中都会对URL地址使用进行重写，如果客户端的浏览器支持Cookie技术，那么在后续访问时都会使用Cookie的请求头字段将Session的标识号发送给服务器。由此如果服务器判断出客户端不支持Cookie技术，那么此客户端每次访问时都需要对其访问的URL地址进行重写，反之不需要。

