`Properties` 集合

​	此集合是一个持久的属性集集合，通常此集合用于操作以键值对形式存在的配置文件，所谓的持久其实就是能通过流技术将集合中的内容存储到硬盘中保存着。配置文件：用于存储应用程序的配置信息目的地。而此集合能对流与集合之间做出相连应的操作，就相当于是用流来获取此集合存储的应用程序的信息并存储到相应的配置文件【或xml文件】或者更大的数据库当中。因为 `Properties` 继承于 `Hashtable`，所以可对  `Properties` 对象应用 `put` 和 `putAll`  方法。但不建议使用这两个方法，因为它们允许调用者插入其键或值不是 `String` 的项。相反，应该使用  `setProperty` 方法。

配置文件就是专门用于应用程序的一种设置，配置信息指的就是应用程序的某些属性。

- [ ] ​	特点：
	 [ ] ​	1.此集合存储的类型为固定的String 类型。
	 [ ] ​	2.此集合的数据可以存储到流中，或者从流中获取数据。

此集合的存取方式：

> ```java
> Properties pro = new Properties();
> 
> pro.setProperties("【键】","【值】");
> //此方法的功能为存储元素
> 
> Set<String> name = pro.stringPropertyName();
> //此方法的功能为取出相应的键元素。返回类型为Set<String>,此方法为JDK1.6版本开始发布，往期由PropertyName();执行，但是返回类型为Enumeration<?>，所以被放弃。
> 
> pro.getProperty(【键】)
>  //此方法的功能为根据键来取出相应的值。
> ```

此集合最广泛的应用为XML文档。

指定输出：

```java
> ~~~
> public  static void list(PrintStream out )
>     //此方法是此集合与流结合的特点之一，作用是将此集合的内容输出到指定的输出流【目的地】中。此方法一般用于调试测验。
>     例：
>     pro.list(System.out);//将集合内容输出到控制台
> ~~~
```

存储文件

> 1. ~~~java
>    public void store (OutputStream out , String Comments)throws IOException
>    public void store (Writer wri ,String Comments)throws IOException
>    //此方法的作用是关联字节输出流将集合中的键值对元素输出写入到指定目的地中。Comments为此集合中存储的信息的大概描述，如姓名，年龄等。对应的方法为load(InputStream)
>    //并且此方法在输出到文档文件之后会自动生成修改日期作为时间记录到文档中，以‘#’为注释。
>    注意：
>    1.此方法在输出集合内容的时候，使用的默认编码表是ISO 8859-1 字符编码，写入该流中，
>    2.注释中不是Latin-1【拉丁】的字符针对其适当的十六进制xxxx以\uxxx写入
>    意思就是通过此方法写入的数据，如果不是拉丁文字【英语】的话，其会将另类字符解码成Unicode码，在将其在Unicode码表中对应的十进制表示输出在文档中。
>    ~~~
>
> 

读取文件：

> ~~~java
> public void load(InputStream inStream)throws IOException
> public void load(Reader reader)throws IOException
> //此方法的作用是读取指定的源数据存储到此集合当中。此方法的读取方式是通过行的形式读取键值对。也就是说一个键值对为一行。此方法使用ISO 8859-1 字符编码，也就是每个字节都是Latin-1字符。而非Latin字符和其他特殊字符，则使用Unicode转义以键和元素的形式来表示。简单理解就是读取的解析方式为ISO 8859-1 字符编码解析，否则使用Unicode编码。
> //此方法的使用原理：通过readLine()的形式，在读取源数据的时候以‘=’分隔读取【使用split()】并使用startWith()过滤注释字符行。
> ~~~
>
> 