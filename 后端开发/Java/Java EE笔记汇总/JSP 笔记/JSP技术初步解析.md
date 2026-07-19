## JSP技术初步解析

JSP技术 是专门用于开发动态网页的技术，其结合了Servlet进行更简便，更具有灵活性的开发性，优点类似于PHP，ASP【.net】的语言结构，由Orcacle公司发布。



## JSP技术的由来

​	在早期JSP技术还没有发布流行的时候，JavaEE编写动态页面都是使用的是原生态Java语言，通过Servlet技术的响应与请求功能，原封不动的将整个HTML页面写入到Response缓冲区当中再让浏览器进行解析出最终显示的HTML页面，而通过这种方式编写动态页面实在太过繁琐，每个便签都需要使用response对象来手动写入到缓冲区当中，不利于开发效率。所以由此Oracle公司推出了JSP技术。

​	JSP 全名叫 Java Server Page【Java服务器页面【动态数据页面】】。它是建立在Servlet规范上的动态网页开发技术，也就是还是使用的Servlet，只不过实际应用场景不同，可以说在JSP技术就是在页面文件中将HTML代码与Java代码结合在一起。HTML代码负责页面中不会更改的静态显示的内容，而Java代码则负责页面中依据与数据而动态产生页面显示的内容。

​	JSP文件使用的扩展名为*.jsp，可以说JSP就是Servlet的一个继承技术，其主要用于弥补Servlet编写动态页面时过于繁杂的缺点，JSP也是HTML中嵌套Java代码，而Servlet是Java代码中嵌套HTML。

​	之所以说JSP是服务器页面，是因为JSP产生的动态数据是在通过使用Java代码【Servlet技术】在服务器端进行数据交互产生的数据与HTML页面一并显示在浏览	器当中。	

## JSP的运行原理

​	在Servlet技术实现过程当中，用户通过URL找到相对应的Servlet资源并访问，服务器会根据用户输入的URL在web.xml文件当中去寻找相对应的虚拟路径的<servlet-mapping>配置信息，然后将请求交给寻找到的Servlet实体类。

​	同理，JSP的运行过程也与Servlet一样，即使没有手动的在服务器内部的web.xml文件当中设置JSP文件的资源路径配置信息浏览器还是能够正常访问，这是因为在Tomcat服务器内部的web.xml文件当中有针对于JSP文件解析的配置信息。如：

~~~xml
<servlet>
	<servlet-name>jsp</servlet-name>
	<servlet-class>
        org.apache.jasper.servlet.JspServlet</servlet-class>
</servlet>
<servlet-mapping>
	<servlet-name>jsp</servlet-name>
    <url-pattern>*.jsp</url-pattern>
    <url-pattern>*.jspx</url-pattern>
</servlet-mapping>
~~~

​	由此可以发现，以*.jsp扩展名结尾的URL路径访问请求都是由   org.apache.jasper.servlet.JspServlet这个程序类进行解析并管理运行的。所以，Tomcat的JSP引擎就是这个程序类，该程序类实现了对所有JSP页面的解析。

​	需要注意的是JSP文件也可以像Servlet程序类一样在web.xml配置文件当中进行注册于配置虚拟资源路径。设置JSP的虚拟资源路径也跟Servlet一样，只需要将<servlet-class></servlet-class>修改成文件配置声明<jsp-file></jsp-file>即可。如：

~~~xml
    <servlet>
        <servlet-name>jsp</servlet-name>
        <servlet-class>
            org.apache.jasper.servlet.JspServlet
        </servlet-class>
        <init-param>
            <param-name>fork</param-name>
            <param-value>false</param-value>
        </init-param>
        <init-param>
            <param-name>xpoweredBy</param-name>
            <param-value>false</param-value>
        </init-param>
        <load-on-startup>3</load-on-startup>
    </servlet>
~~~

由此可以发现JSP文件的运行与解析都是通过Servlet程序的引擎来引导的，这意味着其实JSP本质就是Servlet。

在JSP放置到Web服务器进行发布的时候，Web服务器中的JspServlet引擎会将JSP页面源码在内部重新翻译成Servlet类，而在JSP源码当中写的HTML内容以及Java代码都会按照Java语言的规范格式进行书写并编写成相应的Java文件与.class文件，用于服务器执行。并且在JSP文件被翻译的过程当中，JSPServlet引擎会按照JSP文件的名称自动将其转化为java文件名称， 取消JSP源码文件的后缀名变为.java，如

simple.jsp >>>  simple_jsp.java，被翻译转化的JSPServlet源码会放置在Tomcat安装目录下的work的web资源路径下存放。

在JSP被翻译成Java的 Servlet程序类之后，由于多了一些JSP特性，所以并不是直接继承的HttpServlet接口。其父接口而是HttpJspBase接口，但此接口继承并实现了HttpServlet接口，其在继承的过程当中，HttpJSPBase接口继承的Init(),service()以及destory()方法在其每个方法当中内部调用了jspinit(),_jspinit()...等类型的方法，并将其修饰为final权限，表明在后期编写JSP当中的Servlet不能覆盖其父类的init()等方法只能调用其中给定的两个方法之一。当JSP被翻译成JSPServlet类之后要想调用service()方法就必须以其父接口定义的 _jspservice()方法来完成。

## JSP的基本语法与规范模板

JSP的模板指的就是在JSP页面当中的HTML静态页面，其定义了JSP显示内容的骨架，也定义了页面的基本结构与外观。

JSP页面插入Java代码的方式有以下三种：

​	分别为JSP表达式，JSP脚本片段以及JSP声明

### **JSP表达式：**

**<%=java 代码 % >**  在JSP页面当中使用此结构语句声明要插入的Java代码为表达式 的运算过程。如：

~~~jsp
<h1>时间点：</h1>
<%= new Date().toLocalString() %>
//在此语法结构中编写的内容会被直接写入到out.println();方法之中用于直接输出。
~~~

JSP发布到Tomcat服务器当中之后，只要是以此方式插入的Java代码都会被识别为是由变量或表达式的计算结果并将其转换为最终结果的表达式编写如相应的Servlet类当中用于响应用户访问。**一般是用于被翻译成在out.wrter()当中进行直接输出到客户端显示页面的java程序代码。在此语法结构中的java代码会被一并写入到_jspservice()方法之中。**

**需要注意的是：在JSP表达式之后不能以分号【；】结尾。**

### **JSP 脚本片段**

**<% java 代码 %>** 在JSP页面当中使用此结构来声明要插入的Java代码为一个java程序的片段，**也可以将其简单理解为是在局部方法域当中执行的表达式。需要随着方法被栈调用。**如：

~~~xml
<%
	int x =0 ;
	System.out.println(x);
%>
//这就好比在java方法域当中书写的内容片段。可以定义局部成员，表达式等内容。
~~~

在一个JSP页面当中，可以编写有多段JSP脚本片段，在JSP脚本片段中的内容必须以Java程序的规则进行书写代码，并且多个JSP脚本片段之间可以相互访问，也就是可以随时拿到另外一个JSP脚本片段中的java内容。如:

~~~xml
<%
	int x=0;
%>
<%
 
	System.out.println(x);//可以将其想象成每个JSP片段都为一个Java程序的编写过程，他们是连着的。在此语法结构当中写入的内容会被一并编写到_jspservice()方法之内。
%>
~~~

这是因为每个JSP脚本片段在JSP文件被翻译成Servlet程序类之后都会被转换为对应的Java代码并组合起来组成一个完整的Java程序。

### **JSP声明**

由于JSP脚本片段以及JSP表达式都会被写入到_jspservice()方法之内，而如果此时想要在JSPServlet类当中写入方法函数等成员单独被栈调用，这时候是JSP脚本片段与JSP表达式不能达到的，所以可以使用JSP声明来完成此操作。

**<%!  java 代码 %>** JSP使用此结构语言进行声明**全局成员**，也就是指，此区域只能编写成员类型 的内容，不能编写运算表达式，使用此语法结构声明的成员变量，会被写到_jspservice()方法之外，成为全局性的成员，单独被栈调用。

如：

~~~jsp
<%!
	static
	{
      List<String> str = new ArrayList<String>(0);
	}
	private String name;
	private void getMethod(){
        str.add("str");
	}
%>
//一般此区域当中的内容一般用于编写方法，全局成员变量等。
~~~

### **JSP注释**

JSP注释使用<%-- 注释内容--%>来完成。

作用域：

​	HTML注释：<!---->：由于JSP技术的实现其实是将HTML页面的输出形式在后台服务器自动进行书写，如:

~~~java
out.println("<!Document type="text/html;charset=UTF-8">");
~~~

所以，对于HTML注释，Java源码，HTML源码以及JSP源码都可见。

​	Java注释：// /**/ ：在生成JSPServlet类之后，由于Java源码需要对客户端进行数据交互，所以在Java程序当中写入的注释，HTML源码2以及Java源码都可见。

​	JSP注释：<%----%>：在JSP页面当中进行，由于JSP语法并没有在摄入规范编写java平台之中，只能在jsp页面才有针对性的显示，所以，对于JSP注释，只有JSP源码可见。

## JSP指令

JSP指令指的是可以用于设置JSP页面的一些属性的配置信息，使用JSP指令能让JSP页面更好的做出兼容。JSP2.0共推出了page，include，taglib三种指令，每种指令都有各自的属性以及特性描述。语法格式：

~~~js
<%@page language=“java” %>
//@代表要调用某个指令。 JSP指令的书写形式是以键值对的形式书写的。
~~~

### page指令

在JSP页面当中，经常会对JSP页面的属性进行配置，比如页面使用的编码方式，嵌入采用的语言等。page指令主要就是设置JSP页面使用的语言，导包以及设置全局配置等属性，且此指令也是运用最多的指令。

语法格式:

~~~xml
<%@page 属性1=属性值1...%>
~~~

具体常用属性：

| 属性名       | 取值范围                                                     | 作用                                                         | 注意事项                                                     |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| language     | java                                                         | 表明该JSP文件要使用的语言                                    | 此属性值。可写可不写，因为只支持Java                         |
| extends      | 任何类的全名                                                 | 表明编译该JSP文件时要继承的类，由于JSP文件为Servlet，意味着此JSPServlet要继承指定的类。 |                                                              |
| ContentType  | HTML类型【text/html】                                      纯文本类型【text/plain】                                  JPG图像类型【image/JPEG】                      GIF类型【image/GIF】Word文档类型【application/msword】 | 表明此JSP文件的类型，客户端可以依据此属性来判断此文件的类型。 | 设置此属性值之后，翻译的JSPServlet类会有相对应的response.setContentType()书写响应头，即使不写也是一样。 |
| session      | true，false                                                  | 表明此JSP页面是否支持使用Session对其，默认为true             |                                                              |
| import       | 任何类的全包名。书写：<%@page import="java.util.*"%>         | 导入JSP文件当中所要使用到的类的包                            | 如果没有手动导入包名，在编写JSP页面时，直接带包名类名全部写入会将其自动导包。如：java.util.List |
| errorPage    | 指定jsp文件路径                                              | 当某一JSP文件后台数据运算出错时，服务器会寻找相应的显示错误信息的页面用于显示在客户端，此属性指的是当JSP页面出错是要跳转的指定页面路径 | 一般与isErrorPage属性配套使用。                              |
| isErrorPage  | true，false                                                  | 用于指定某个JSP页面是否为处理错误的页面，当选择为true时，页面出错，服务器就会将此页面显示在客户端。 |                                                              |
| pageEncoding | GBK，UTF-8，ISO-8859-1，Lain-1等编码集                       | 当前JSP页面所使用的编码集，内部也可以直接嵌套Content-Type的属性值 |                                                              |

需要注意的是：JSP页面设置错误信息跳转页面的时候，也可以根据页面错误的状态码来设置跳转的页面，在全局配置web.xml文件中配置，如:

~~~xml
<error-page>
    <error-code>404</error-code>
    <location>/404error.jsp</location>
    //表明当页面出现404错误时，会跳转到404error页面，此配置为该Web工程下所有资源通用的配置信息。
    //注意:当JSP页面出现错误信息，JSP页面设置了error-Page属性值，同时Web.xml文件也设置了相对应的错误信息跳转页面时，此时服务器会以就近原则的方式选择在JSP页面当中设置的错误跳转页面。
</error-page>
~~~

### include 指令

页面【静态包含】包含指令。

在很多时候，JSP页面当中都会夹杂着一些其他静态文件，而此时可以通过include 指令来引入外部页面文件在JSP页面当中，这样外部以及此JSP页面都会在一起显示。就好比HTML当中的框架体，定义了头，中，尾三个框架体，这三个框架体的源码分离出来，保存在外部，当想用指定页面文件的时候，只需要将其引入到框架体当中即可显示。include指令的作用正式如此，include指令可以将外部JSP文件随时导入内部JSP页面进行显示，通过以下规范语法格式：

~~~jsp
<body>//主体页面
<%@include file ="/header.jsp"%>//引入头页面
//其中 file 指的是要被引入的文件，值为文件路径，并且此指令是写在<body>标签中的
    <hr/>
    <% String name = ""%>
    <%= names%>
</body>
~~~

使用include指令导入外部文件的好处在于，改一处不改全身，也就是当源码出错时，可以不需要改动源码，只需要找到引入的具体页面的源码改动其即可。

需要注意：

1、被引入的文件必须遵循JSP语法，其中的内容可以包含静态HTML，JSP脚本元素等内容。

2、除了指令元素之外，被引入的文件中的其他元素都会被转换成相应的Servlet类的java 程序代码,然后插入进当前JSP页面所翻译成的Servlet源文件中，插入位置与include指令位置一致。

### taglib 指令

引入第三方标签库指令。

taglib指令的作用是在当前JSP文件当中引入其他第三方的标签库在此JSP文件当中使用，具体语法：

~~~xml
<%@taglib url="【第三方标签库地址】prefix=“前缀名”"%>
~~~

URL 指的是要引入的第三方的标签库的地址引用。

prefix：指的是获取到第三方标签库之后，要使用指定的标签库中的标签，可以自定义一个前缀来表明在使用某个标签库中的标签。就如同XSD文档当中的XML前缀一样【xmlns：...】。如：

~~~xml
<%@taglib url="http://sun.com//..." prefix="fix"%>

<fix:table>
使用来自于http://sun.com//...标签库当中的标签。
</fix:table>
~~~



```
The method print(boolean) in the type JspWriter is not applicable for the arguments (void)此异常表示，JSP语法错误，由于在JSP页面当中out函数是由JSP隐式对象JSPWriter管理的，当在不对应的JSP语法区域中直接使用了out函数，会报此异常。
```
## JSP的九大内置对象

在编写JSP页面的时候，往往许多常用的类要加载创建很多次，而为了避免这种麻烦，JSP就将可能用到的关键最常用的九个类对象封装在自身当中，作为每个JSP页面在一创建时就创建的九个内置【隐式】对象。这九个内置对象分别起到了不同的作用，**可以直接在JSP页面脚本段中直接使用。**如：

| 对象名      | 类型                                   | 作用描述                                                     |
| ----------- | -------------------------------------- | ------------------------------------------------------------ |
| out         | javax.servlet.jsp.JspWriter            | 主要用于页面输出                                             |
| request     | javax.servlet.http.HttpServletRequest  | 获取到用户的请求信息                                         |
| response    | javax.servlet.http.HttpServletResponse | 获取到服务器的响应信息                                       |
| config      | javax.servlet.ServletConfig            | 获取到服务器配置的初始化参数，相当于是每个JSP被翻译成Servlet之后独有的每个ServletConfig配置。可以通过此对象获取每个Servlet xml配置文件中的Parameter初始化参数。 |
| session     | javax.servlet.http.HttpSession         | 用于保存用户的会话数据                                       |
| application | javax.servlet.ServletContext           | 所有用户的共享信息，指的就是整个ServletContext内中的内容     |
| page        | java.lang.Object                       | 指当前JSP页面转化为Servlet类后的实例，也就是表示当前this JSP页面 |
| pageContext | javax.servlet.jsp.PageContext          | JSP的页面容器，用于装载页面当中产生的动态数据                |
| exception   | java.lang.Throwable                    | 表示当前JSP页面所产生的错误信息，只有在错误页才有作用，指的就是，当JSP页面被设定为isErrorpage时表示此JSP页面是用于收取与处理错误信息的，所以需要通过exception类来获取并处理显示。 |

以上九大隐式对象在JSP页面被翻译成Servlet类之后就会自动创建，其中exception对象需要配合isErrorPage属性设定。

### out对象

out对象，是JSPWriter类的实例对象，此实例对象的作用与PrintWriter类作用很相似，但是此类却是一个自带缓冲区流对象，也就是说，在JSP页面当中使用out对象写数据其实写入的目的地是其自身的out缓冲区当中进行缓存。而在JSP页面转换为Servlet类的时候，由于只有Response缓冲区中的数据才能真正的由服务器写入传输到客户端，所以out缓冲区中的数据内容还需要进行传递到Response缓冲区当中进行缓存一并写入到客户端。

​	原理如图：

![](jsp-media\out缓冲区简介.png)

由此可以看出out对象的缓冲区还是得先经过Response缓冲区才能返回给客户端。

### pageContext对象

此对象表示为当前JSP页面的上下文对象，page表示当前页面，而pageContext则管理着当前JSP页面的内容以及属性设置。

pageContext，是一个描述当前JSP页面内部信息的上下文对象。其可以通过此类直接获取到当前JSP页面的8大【除了pageContext自己】隐式对象。

​	具体方法：

| 所属类型        | 方法名              | 功能描述                                |
| --------------- | ------------------- | --------------------------------------- |
| JspWriter       | getWriter()         | 获取到out隐式对象                       |
| Object          | getPage()           | 获取到当前页面page对象                  |
| ServletRequest  | getRequest()        | 获取到Request隐式对象                   |
| ServlerResponse | getResponse()       | 获取到Response隐式对象                  |
| HTTPSession     | getSession()        | 获取到Session隐式对象                   |
| Exception       | getException()      | 获取到异常处理exception对象             |
| ServletConfig   | getServletConfig()  | 获取到Config配置隐式对象                |
| ServletContext  | getServletContext() | 获取到applicatio  Servlet资源类环境对象 |

一般在开发中传递给其他事物指定隐式对象时，只需要传递pageContext自己即可，因为可以通过pageContext来获取其他所有的隐式对象。	 

pageContext对象是一个域对象，可以存取数据，可以向session，request，application等域对象当中获取以及设置键值对信息，主要通过设置属性信息来完成。具体方法如：

| 方法名                                              | 功能描述                                                     |
| --------------------------------------------------- | ------------------------------------------------------------ |
| void setAttribute(String name,Object obj,int scope) | 用于设置pageContext对象的属性信息。                          |
| Object getAttribute(String name.int scope)          | 用于获取pageContext对象的属性信息。                          |
| void  removeAttribute(String name,int scope)        | 根据键以及域对象，删除pageContext对象存储到指定域对象中的属性信息 |
| void removeAttribute(String name)                   | 根据键，删除pageContext对象存储的指定属性信息                |
| Object findAttribute(String name)                   | 根据键，从4个域对象当中依次寻找指定的属性信息                |

由于pageContext是一个表示JSP页面的域对象，意味着是直接与客户端进行交互的对象，其在转换为Servlet类的过程中，就可以通过指定存储的域对象一并携带客户端的需求以及信息存入到转化后的Servlet类当中存储起来。其中指定域对象存储的方式通过int scope常量值表示。具体描述如下：

pageContext.PAGE_SCOPE  表示存储在当前页面

pageContext.REQUEST_SCOPE  表示存储在request对象当中，就相当于是转换为Servlet类时携带的request对象。

pageContext.RESPONSE_SCOPE 表示存储在response对象当中，就相当于是转换为Servlet类时携带的response对象。

pageContext.SESSION_SCOPE  表示存储在session对象当中，一旦指定session对象，转换为Servlet类之后就会创建相应的session区域进行存储

pageContext.APPLICATION_SCOPE 表示存储在转换为Servlet类之后的类当前Web资源中。

需要注意的是，如果使用pageContext对象向指定域对象存储了数据，后期又指定相同键以及域对象，那么则会覆盖以前的属性内容。如：

~~~xml
<%
	request.setAttribute("name","sss");
   //使用pageContext域向Request域当中存储数据
	pageContext.setAttribute("name","adad",REQUEST_SCOPE;)
	直接使用pageContext域指定request域进行存储相同键的值会将之前设置的属性值覆盖
%>
<%=
	request.getAttribute("name");//adad
   pageContext.getAttribute("name",REQUEST_SCOPE);//adad
   使用pageContext取出指定域对象中的值
%>
~~~

**findAttribute(String name)**方法的作用是向所有的域对象当中寻找指定的键的属性信息，此方法会依据从小到大的域的顺序排进行寻找，直到在指定域对象当中找到指定的键属性信息返回并不在寻找，否则返回null。

域对象从小到大排序：

​	**page域【pageContext】<request域<session域<application域。**

需要注意的是：由于request域以及session域都会有其生命周期，所以有时候有可能在生命周期完结前还可以找到，但是销毁后就找不到了。

## JSP标签【动作】

在JSP页面当中由于Java代码的嵌入可能会使得整个页面看起来比较乱，不利于维护，为此，出现了JSP标签。JSP标签也叫JSP动作，能够完成许多JSP页面当中通用的页面功能，如转发<jsp:forword page="">，页面包含<jsp: include page="">等。

JSP标签的作用是能快捷，方便的做出一些功能更加强大的Servlet操作。

语法格式：

~~~xml
<jsp:动作名 属性名="属性值">
~~~

页面包含动作<jsp:include page="">

此动作与<%@include file=""%>指令功能很类似，但是include指令是静态包含页面，而jsp标签的include包含为动态包含页面。

静态包含页面指的是两个JSP页面在初始化过程当中就已经合并在一起成为一个JSP页面被翻译成Servlet类。

而动态包含是边读边包含，指的就是编写有<jsp:include page="">指令的JSP页面，并不会在一开始就合并其他页面，而是先翻译，在翻译的过程当中遇到了<jsp:include page="">指令就会马上去找相应的JSP页面资源，让被合并的JSP页面资源也一起翻译然后调用被合并的JSP页面的数据资源信息到页面1中。

静态包含与动态包含的一个很大的区别就在于静态包含是两个JSP页面合并为一个，而动态包含是两个各自翻译各自，只不过中途有一个需要插入页面的JSP页面11让其他页面翻译然后提取出其中的数据内容给予JSP页面1使用。

原理如图：

![](jsp-media\动态与静态包含的区别.png)

转发<jsp:forword page="">

此动作相当于request.getRequestDispatcher("").forword(request,response);一样。

[三层架构](https://baike.baidu.com/item/%E4%B8%89%E5%B1%82%E6%9E%B6%E6%9E%84/11031448)(3-tier architecture) 通常意义上的三层架构就是将整个业务应用划分为：界面层（User Interface layer）、业务逻辑层（Business Logic Layer）、数据访问层（Data access layer）。区分层次的目的即为了“[高内聚低耦合](https://baike.baidu.com/item/%E9%AB%98%E5%86%85%E8%81%9A%E4%BD%8E%E8%80%A6%E5%90%88/5227009)”的思想。在软件体系架构设计中，分层式结构是最常见，也是最重要的一种结构。微软推荐的分层式结构一般分为三层，从下至上分别为：数据访问层、业务逻辑层（又或称为领域层）、表示层。



## EL表达式

在编写JSP页面的时候，有许多JSP脚本重复着同一个设置获取的信息操作，有时候代码会比较哝余，而为了简化代码量，出现了EL表达式。EL表达式可以嵌入在JSP页面中减少JSP脚本的书写，其出现的目的就是替代部分JSP脚本代码。

EL表达式最主要的作用就是获取四大域对象中的数据。通过**${EL 表达式}**来完成。

如：

~~~erb
${pageContextScope.key}  通过EL表达式获取到pageContext的值

${requestScope.key}		通过EL表达式获取到request的值

${applicationScope.key}	通过EL表达式获取到response的值

${sessionScope.key}		通过EL表达式获取到session的值
//Scope表示  域  
~~~

​	EL表达式的语法都是朝着简化的形式书写的，其中以面向对象的形式来完成简化的实现，如session. key  代表 获取到session中的key值，如果key值当中还有想要获取到的数据或对象，则再次使用通配符指定，如session.key.auto 指获取到session下的key下的auto值。如：

~~~
${reqestScope.name} 获取request中name键的值
${requestScope.name.str} 获取到request中name键下的str对象
~~~

​	当想要使用EL表达式获取到指定的对象或对象中的变量的时候，直接指明对象名或者变量名即可，其会自动将其翻译并到指定域中找到对应的对象名或变量名然后将其提取出来。

~~~
${applicationScope.list}
获取都application域中的list对象
~~~

当想要获取指定域中的数组中的指定元素，使用[ ]来完成指定。如：

~~~
${sessionScope.list[1]}
获取到session区域中的list集合下的第一个元素的信息
${sessionScope.list[1].name}
获取到session区域中的list集合下的第一个元素下的name元素的信息
~~~

### 全域取值${key}

${applicationScope.list}是指定某个域的作用范围在其内部寻找想要的值，而还有个简化形式，**${key****}**此语法代表，要在全域当中寻找某个指定的值，并且findattribute()方法的底层实现就是通过此表达式来完成的。此表达式规定以域对象的作用范围从小到大顺序进行寻找，直到找到为止。

【pageContext<request<session<application】

如：

~~~
${name}分别在四个域当中寻找name值。
~~~

### EL内置对象

EL表达式语言当中，为了不让JSP页面有太多的JSP脚本插入而导致页面混乱，EL表达式为JSP的常见方法做出了内置对象的操作，EL表达式将JSP中常用的方法封装成了自己内部的内置对象，当在JSP页面想调用此方法的时候直接使用EL表达式中的内置对象进行调用即可。EL内置对象一共有11个分别对应着11个常见的方法。如：

~~~jsp
pageContext  指定页面域【不是对象，是指域的概念】
requestScope 指定request域 【代表的是request的域，并不是request对象本身】
sessionScope 指定session域
applicationScope 指定web应用域
param	相当于request.getParameter(String name);
paramValues	相当于 request.getParameterValues(name);
header	相当于 request.getHeader();
headerValues	相当于 request.getHeaderValues();
initParam	相当于 this.getServletContext().getInitParameter(name);
相当于获取到当前ServletContext域的初始化参数
cookie	相当于 request.getCookies();获取到Cookie对象数组
pageContext		直接使用当前页面上下文对象获取到其他八大隐式对象。
~~~

以上内置对象都可以直接代替方法获取到指定的参数值或对象。

代码示例：

~~~xml
${param.name}【相当于requestetParameter(name）】获取请求体中name的参数值。
${header["User-Agent]}
获取到请求头当中的User-Agent属性值信息
需要注意的是当头属性中键值有类似于"-,/*.."等特殊符号时，需要使用[""]表明
${cookie.name.value} 获取到指定cookie下的name键的值
~~~

重要代码：

~~~xml
${pageContext.request.ContextPath}
获取当前Web应用的资源路径，此表达式一般用于表单提交数据时动态获取当前Web应用的路径。如:
<form action="${pageContext.request.ContextPath}/JSP/index.jsp"></form>
在JSP页面当中会自动解析EL表达式转换为Web应用的资源路径。
~~~

需要注意的是EL表达式写入在字符串当中也能被解析，前提是要编写在JSP页面中。

​	另，在JSP脚本当中，<%=pageContext.getRequest().getConetxtPath%>此语句不能实现获取到当前应用的路径，因为getRequest()方法获取到的 是ServletRequest，此接口不能直接获取到当前Web应用的资源路径，只有此接口的子接口HttpServletRequest才能获取到。

### EL执行表达式

EL表达式也可以在其内部方法之中编写一些运算符，判断等表达式的操作，如：

~~~xml
${1+1}//2
${1=1?true:false}//ture
在EL表达式当中编写运算表达式，客户端会直接解析其结果并显示在客户端上
~~~

此外，EL除了可以执行表达式之外，其还有一个关键字**empty**

empty关键字的作用是判断某个对象是否为null，如果为空返回true，否则返回false。如：

~~~xml
${empty ""}//空字符串对象，不为空 返回 false
${empty user}//在四个域当中依次查询user对象的存储位置并将其解析查看是否为null。
~~~

## JSTL 标签库

​	JSTL 全称为 (Jsp Standard Tag Library) ，JSP的标准标签库，此标签库实现了很多能代替在JSP页面当中需要嵌入Java代码才能实现的一些功能，与EL表达式语言一样，此标签库的出现是为了让Java代码在JSP页面当中更少的出现。JSTL标签库可以直接嵌入JSP页面当中使用，一般通过此JSTL标签库来完成JSP页面数据的业务逻辑处理等操作【数据运算编写编码等】。例如：集合的遍历、数据的输出、字符串的处理、数据的格式化等等！

​	由于EL表达式的不完整， 虽然EL表达式能够完成许多获取JSP主要对象的方法功能，使用EL表达式能够获取到JavaBean类的信息以及属性，且不会抛出空指针异常，但是其不能使用业务逻辑判断以及运算等功能，所以需要JSTL的支持。

​	JSTL非常类似于HTML语言，并且遵循着XML约束的规范。能够让JSP页面更加整洁。

​	JSTL标签库随着发展，已经有5个子标签库，并将其整合在一起成为集合标签库。以下为JSTL子标签库简单描述：

| 子标签库  | URL地址                                | 前缀  | 功能                                                    |
| --------- | -------------------------------------- | ----- | ------------------------------------------------------- |
| **Core**  | http://java.sun.com/jsp/jstl/core      | **C** | 核心库，最常用的子标签库                                |
| I18N      | http://java.sun.com/jsp/jstl/fmt       | fmt   | 编码库，一般使用此库中的标签来完成转解码等功能          |
| SQL       | http://java.sun.com/jsp/jstl/sql       | sql   | SQL标签库，此库中的标签基本都用于操作数据库的，但不常用 |
| XML       | http://java.sun.com/jsp/jstlxml        | x     | 被废除，不常用                                          |
| Functions | http://java.sun.com/jsp/jstl/functions | fn    | EL函数库，通过使用EL表达式调用此库中的标签              |

前缀指的是在JSP页面当中调用指定子标签库的时候，需要将其设定一个伪名称来区分标签库的使用者。

要想导入JSTL指定的标签库，通过使用taglib指令来完成。如；

~~~java
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
其实http://java.sun.com/jsp/jstl/core是每个标签库的路径兼名称
导入JSTL的Core核心库，并使用  c  作为使用标签时的后缀名。
~~~

### Core标签库

此标签库是JSTL集合标签库当中的一个核心标签库，其中的必要主要包含有一般用途的标签，条件标签，迭代标签以及和URL相关的标签。

#### **<c:if>**

\<c:if test ="[表达式]">内容\</c:if>标签是一个条件标签。 

<c:if>标签提供了条件判断的功能，作用类似于Java的if条件语句，配合text 属性名使用。如：

~~~xml
<c:if test="表达式"> 【test --> true /false】
    //当条件通过时才会进入此区域读取内容
</c:if>
<!--
	text 属性名的作用是引用的作用，表达式区域当中的运算结果只能返回true 或者 false 并且被text 变量引用，c:if 会判断text 引用的内容是true 还是false，如果是true 则让栈进行读取其中内容，否则让其跳过此if语句。
-->
~~~

需要注意到 是，在表达式区域当中，由于是boolean类型的返回值，所以如果将表达式写入到双引号当中，代表只是一个字符串，并不能起到判断的作用，所以要通过使用EL表达式获取到指定的参数值或对象，并配合JSTL的逻辑运算功能来完成一些操作，服务器会将EL表达式解析。如：

~~~xml
<c:if test="${1==1}">
    1=1返回true 执行if区域的内容。但是执行表达式判断的时候需要配合EL表达式来完成。
</c:if>
<c:if test="${empty user}">
    当使用EL表达式配合JSTL的时候并不会影响EL表达式的功能，此语句会先将user在全域中寻找到对应的对象，找到之后私用empty判断是否为空，这也是一个表达式，只不过是判断作用。
</c:if>
~~~

#### <c:foreach>

**\<c:foreach>\</c:foreach> 标签为 循环控制标签。此标签的功能类似于java的for循环。**

此子标签的属性有5个，分别对应着使用此子标签的两种使用方式。

普通for方式：

使用该子标签来模拟java的普通for循环，用到的属性有 begin，end，var 。

**begin 代表 起始参数**

**end 代表结束参数**

**var 代表循环控制变量**

如：

~~~xml
<c:foreach begin="0" end="5" var="i">
	<!--
 对应着 for(int i=0;i<=5;i++){}  begin 代表循环起始位置，end代表表达式结束的条件，var 代表执行此循环的变量体-->
    内容...
</c:foreach>
~~~

**增强for循环**

使用该子标签模拟增强for循环，主要用到的属性有 items ，var 。其中

**items 代表 一个准备执行遍历循环的集合或数组。**

**需要注意的是items引用的集合对象因为一般都是存储于域中，所以一般配合EL表达式在域中寻找该对象。**

**var 代表接收数据的变量体**

如:

~~~xml
<c:foreach items="${list}" var="str">
	<!--
	对应着 for(String[] str : list){}
	items 对应着 for循环的 values 一个准备被遍历的数组
	var 对应着 for循环的str  要依次接收数组传输过来数据的变量体-->
	内容...
</c:foreach>
~~~

此子标签会自动解析出要被遍历的数字的类型来完成遍历操作。



## JavaEE开发模式【MVC】

类似于JavaSE的23种设计模式一样，在JavaEE当中也会随着业务逻辑的发展出现一些设计模式来针对性的设计一些JavaEE工程。

Model模式是JavaEE的主要开发模式，其将整个工程的流程简化成一个架构性的模式用于开发。Model模式有两种分为Model1和Model2

Model1开发模式：

​	设计组成：JSP+JavaBean

​	弊端：结构过于混乱，不利于维护

Model1开发模式是在早前，JSP技术火热的时候，因为JSP兼具有转换为Servlet的功能，并且能在其中嵌套Java代码，所以当时选择大量使用JSP技术用于开发Web工程，但是由于随着业务的发展，许多业务逻辑都需要Java代码来实现，这就意味着JSP页面当中要嵌套很多Java代码，这就导致了JSP页面结构过于混乱，不利于维护。

Model2模式

​	设计组成：JSP+Servlet+JavaBean

​	优点：每个技术依据各自的优势完成各自的任何，将设计过程分层，每个层次对应一个技术，将其各自分离，有助于维护，优化代码结构。

​		JSP --- 专门用于显示动态数据页面

​		Servlet ---- 专门用于收集JSP页面传输过来的数据并处理

​		JavaBean ---- 封装数据。 在Servlet处理完数据之后，需要将其保存起来用于传输数据。

​	Model2模式也可以叫做是MVC模式，此模式将Web工程从客户端发送数据到服务器接收并处理最终数据进行了分层次的处理，其将每个技术点作为一个业务进行传输与操作。

​	MVC架构：

​	Model2开发模式对应着MVC架构，可以说Model2开发模式的底层架构就是MVC。

​	MVC 分别为 Model  View  Controller  三种结构组成。

​	Model ：JavaBean ，用于封装最终处理的数据

​	View ：  JSP，用于显示最终的数据页面

​	Controller ： Servlet ， 用于处理JSP页面传递过来的数据。

流程：客户端通过JSP页面传递数据到服务器，服务器将JSP页面提交到的指定Servlet处理其传递过来的数据，Servlet将最终处理的数据封装到JavaBean类当中，并指派指定JSP页面将JavaBean封装的数据传输到JSP页面中。

MVC模式流程如图：

![](jsp-media\MVC流程简析.png)

三层架构：

三层架构指的是专用于JavaEE开发使用的一种架构设计，其涵盖了。整个EE开发的流程，通过包结构的形式体现出流程的层次结构。

三层架构分别为

 Web层		： 与客户端进行交互

 Service 层 	：业务逻辑处理

 dao层		：与数据库进行交互

三层架构在JavaEE开发中是通过层次结构实现的。结构如图：

但是三层架构与MVC架构是没有太大的关系的，MVC是基于Web开发的模式，而三层架构是基于JavaEE开发的模式，相比于MVC，三层架构应用范围更广，层次更分离。也可以说MVC的应用范围只相当于三层架构的web层范围。

三层架构流程如图：

![](jsp-media\三层架构简析.png)

## ThreadLocal 【绑定线程】

在三层架构开发模式当中，为了保持数据统一调用，让程序正确的运算出结果，难免会在每个层模块当中都会有其他层模块的成员存在进行统一的工作，但是为了让三层架构模块之间更分离，工作逻辑更清晰，绝对不能让其他模块中的成员掺杂于当前模块当中。这时候就可以使用ThreadLocal来完成。

在三层架构运行过程当中，首先由web层收集客户端数据，调用service层进行数据处理，再通过service层调用dao层进行数据库操作。这整个过程当中，无论多么复杂都是当前运行期间的同一个线程在执行任务，而也可以利用此线程同时调用不同包的对象的特性，将另一个层模块想要其他模块下的相应成员存储在其中，当当前线程执行调用其他层模块功能的时候，由于此时当前线程已经在其内部调用自身的成员了，这样此模块程序就可以拿取当前线程当中所存储的其他模块的成员了。

ThreadLocal就像一个公共的Map集合。可以用于存储当前线程操作的类中的成员。ThreadLocal存储的键就是其自己本身的线程名。

通过ThreadLocal可以实现在dao层才能出现的Connection对象也能隐式的在其他层模块当中使用，并完成其功能。这就好比将统一的资源定义创建在dao层再通过当前线程的运行路径来发送给其他层模块使用。原理如图：

![](jsp-media\ThreadLocal原理简介.png)

ThreadLocal实现Connection对象为其他三个层模块重复使用的操作一般都写入在dao层的工具类当中进行统一的发放。

工具类代码示例：

~~~java
import java.sql.Connection;
import java.sql.SQLException;

import javax.sql.DataSource;

import com.mchange.v2.c3p0.ComboPooledDataSource;

public class MyC3P0Utils {

	private static ComboPooledDataSource dataSourceOfname = new ComboPooledDataSource("huang");
	//此类会自动寻找相应的C3P0xml配置文件的相应数据库配置信息
	private static ThreadLocal<Connection> local = new ThreadLocal<Connection>();
	//创建一个专门用于存储 Connection对象的线程域集合，线程域集合也可以说是公共域，因为只要是此线程调用的所有类都能读取到其中的数据信息。
	
	public static Connection getThreadConnection() {
		Connection conn = local.get();		//从当前执行任务的线程当中获取其存储的Connection对象。
		if(conn==null) {
			try {
				conn = getConnection();			//如果没有存储Connection对象则从专门用于创建Connection对象方法之中创建一个新的Connection对象存储在其中。
				local.set(conn);	//将Connection对象存储于线程域集合中。
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return conn;
	}
	//创建能获取相应Connection对象的方法，可以说此方法就是所有Connection对象的资源处
	public static Connection getConnection() throws SQLException {
		return dataSourceOfname.getConnection();
	}
	public static DataSource getDataScource(){
		return dataSourceOfname;
	}
	//执行显示开启事务
	public static void AutoCommit() throws SQLException {
		Connection conn = getThreadConnection();
		conn.setAutoCommit(false);//再次访问公共线程域集合当中的Connection对象来完成其他模块调用的显示开启事务的功能
	}
	
	//执行事务回滚
	public static void rollback() throws SQLException {
		Connection conn = getThreadConnection();
        conn.rollback();//其他模块调用此方法来完成事务回滚操作，此方法会再次访问公共线程域集合当中获取对应的Connection对象来完成操作。
	}
	//执行事务提交
	
	public static void commit() throws SQLException {
		Connection conn = getThreadConnection();
		conn.commit();
        local.remove();//当事务提交之后意味着Connection的功能已经完成，可以将其绑定在当前线程上的Connection对象移除
		conn.close();
	}
}
~~~

需要注意的是：一个ThreadLocal只能在当前线程中存储一个值，因为此线程集合的键是当前线程，不能发生键冲突。除非将其ThreadLocal存储的值设定为集合，如：ThreadLocal<List<?>> tl =  new ThreadLocal<List<?>>();