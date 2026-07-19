### JSON简析

### 简介

概念

全称为 JavaScript Object Notation【JavaScript对象表示法】 ，是一种轻量级的数据交换格式。

特点：

- 本质就是具有特定格式的字符串
- JSON完全独立于编程语言，只是一种用于在传输数据的时候作为统一规范使用的格式
- JSON 比 XML 数据传输的有效性要高很多

### 数据格式

JSON的数据表现形式有两种：

#### JSON 对象： {}  

{}  中存储的是以属性键值对的形式存储，就好比对象的数据的集合一样，JSON{} 当中存储的也是数据的集合。

且JSON 的对象表现形式在与不同的编程语言数据交换中表示不同的对象，Java表示一个普通对象，JavaScript则表示为一个字面量对象。

语法：{key1:value1,key2:value3}   

key 的取值类型为 字符串

value 的取值类型可以为数值，字符串，null，JSON数组[], JSON 对象{}

```java
例： String json  = "{"id":2,"name":"Tom"}";
```

#### JSON 数组： [{},{}]  

JSON 数组的表现形式就与普通的编程数组一样，可以存储许多类型的数据，包括JSON对象{}。在与Java数据交换中，其对应着Java的集合。

语法：[value1,value2,value3]

value 的 取值类型为 数值，字符串，null，JSON对象{}，JSON数组[]

```java
例： String json2 = "[13,[{"id":1,"name":13}], {"id":2,"name":"Tom"}]";
```

### JSON-Java应用

JSON是一种全网统一的数据交换格式，可以应用于很多编程语言，以下以Java为例。

#### 引入旧版JSON源码包

由于在早期兴起的是XML格式，JSON格式还没有开创，从而在Java当中，jdk并没有对JSON进行支持，所以我们必须自己去JSON官网，寻找JSON的源码jar包，在GitHub中下载，步骤如下：

1、访问 http://www.json.org/  JSON官网，找到支持Java语言的相应资源包Java的：JSON-java  

- [JSON-java](https://github.com/stleary/JSON-java)。 进入GitHub 下载源码。

2、将下载到的zip包解压到一个文件中，由于Java并没有JSON的组件包，所以我们需要根据JSON源码中的包名自定义一个对应包名在Idea工具中，然后将所有.java源码复制到自定义包中，再将其打成Jar包，导入进Java的idea工具中。步骤如图：

1、

![](json-media\QQ截图20190208152613.png)



2、将源码包中的所有.java文件 全部导入进自定义的包中，以便于将这些.java文件全部导出成 jar 包

![](json-media\QQ截图20190208152811.png)



3、导出Jar包步骤 Export --> 输入 jar -->  jar file --> next 

![](json-media\QQ截图20190208153517.png)



4、将jar包正式导入Idea工具中

![](json-media\QQ截图20190208153744.png)

5、将之前导入的预备为Jar包的自定义包中的所有.java 文件删除，正式使用JSON类。

注意：现在JSON并没有被规范统一定义API包，在当下有两个包为经常使用， ***net.sf.json【新版】*** 和 ***org.json【旧版】*** 。这两个包都是用于JSON 操作，但是各有各的好处。

导包错误记录

```java
//commons-beanutils-1.8.0.jar不加这个包  　　

java.lang.NoClassDefFoundError: org/apache/commons/beanutils/DynaBean

 //commons-collections.jar 不加这个包  　　

java.lang.NoClassDefFoundError: org/apache/commons/collections/map/ListOrderedMap  

//commons-lang-2.4.jar不加这个包  　　

java.lang.NoClassDefFoundError:org/apache/commons/lang/exception/NestableRuntimeException  

//commons-logging-1.1.1.jar不加这个包  　　

java.lang.NoClassDefFoundError: org/apache/commons/logging/LogFactory  

//ezmorph-1.0.4.jar不加这个包  　　

java.lang.NoClassDefFoundError: net/sf/ezmorph/Morpher  

//json-lib-2.3-jdk15.jar不加这个包  　　

java.lang.NoClassDefFoundError: net/sf/json/JSONObject  
```

注意：Java Web的项目在Tomcat服务器环境下运行的时候，Tomcat除了会读取在Java Web项目中的类文件之外，还会读取在WEB-INF/lib 此目录中的文件，此目录下存储的是Java Web项目运行所需的一些Jar包等资源，以方便Java Web项目在服务器环境下运行，所以在Tomcat服务器下运行有关JSON的内容，就需要将JSON依赖Jar包放置在WEB-INF/lib 目录下以在运行时被Tomcat服务器解析并读取执行，而Java Web项目中的Referenced Libraries中存储的是Java Web项目的类文件在编译执行的时候所会调用到的类库。

原理如图：

![](json-media\Java Web应用目录结构.png)

### JSONObejct

此对象是JSON中的一个核心类，此对象主要面向的作用是将类似于键值对结构的其他编程语言对象转换为JSON格式的对象。例如：Java方面的字符串，Map集合以及JavaBean对象转换为JSON格式。

特点：都是以键值对的形式存储数据。

使用方式：此对象的作用是将指定的Java对象通过此对象转换为JSON格式。如：

传统JSON【org.json】

传统JSON的JSONObject构造函数提供了转换格式的功能，所以将想要转换的Java对象通过实参传递给JSONObject对象构造器即可。

```java
JSONObject json = new JSONObject(Map/string/JavaBean);
```

新版JSON 【net.sf.json】

新版JSON直接使用fromObject() 方法即可。

```java
JSONObject json = JSONObject.fromObject(Map/string/JavaBean);
//fromObject() 此方法在新版JSON包中是一种通用的转换格式的方法。
```

##### 常用API

Object  ---  json.get(key);

​	作用：根据指定的键获取到对应的属性值。

json.write(file); 

​	作用：将指定Java数据【Map，JavaBean，字符串】等数据写入到指定位置处的文件当中，并生成。

json.getJSONObject("adress")；

​	作用：根据指定键返回一个类型为{} JSON对象，注意：指定键对应的属性值必须是一个JSON对象{}才能获取到。否则会报错

json.getString(keyname);

​	作用：根据指定键名获取到对应的JSON属性值。

代码示例：

1、将Map集合转换为JSON格式的数据

```java
public static void demo1() {
		//使用JSONObject  将Map集合转换为JSON格式
		Map<String,String> map = new HashMap<>();
		map.put("id", "1");
		map.put("name", "huangkaijun");
		map.put("age", "13");
		JSONObject json = new JSONObject(map);
    //JSONObject json = JSONObject.fromObject(map);
		System.out.println(json);
		//输出 {"name":"huangkaijun","age":"13","id":"1"}		
}
```

特点：JSON在将Map集合转换格式的过程当中，根据Map集合存储数据的特点 key：value 键值对形式，正好对应JSON key：value 的结构。

2、

```java
public static void demo2 () {
		//使用JSONObject 将JavaBean类普通对象转换为JSON格式的对象
		Person per  = new Person();
		Adress ad = new Adress("西安","北京");
		per.setId(1);
		per.setName("Jack");
		per.setSex("Boy");
		per.setAdress(ad);
		JSONObject json = new JSONObject(per);
     //JSONObject json = JSONObject.fromObject(per);
		System.out.println(json);
   		System.out.println(json.getJSONObject("adress"));
		//返回在JSON格式中属性值为一个对象的数据，参数JSONObject：属性键
		/*输出
		 * {"sex":"Boy","name":"Jack","adress":{"school":"北京","home":"西安"},"id":1}
		 * {"school":"北京","home":"西安"}
		 * */
}
```

3、将类似于JSON格式的字符串转换为JSON格式对象

```java
public static void demo3() {
		String str = "{\"name\":\"huang\",\"age\":1}";
		JSONObject json = new JSONObject(str);
     //JSONObject json = JSONObject.fromObject(str);
		System.out.println(json);
		/*注意：
		 * 想要将字符串转换为JSON格式，那么字符串本身就必须与JSON格式一致，
		 * 才能转换为相应的格式，并且由于双引号连接会导致语法问题，所以需要\ 来对双引号进行转义，
		 * 形成一个可以正常编译的字符串
		 */
		//输出：{"name":"huang","age":1}
}
```



### 文件->JSON

将文件中的JSON格式的内容全部转换为JSON格式，其思路就是读取出文件中的内容，然后将其转换为字符串，再使用JSONObject将字符串转换为最终的JSON格式的字符串。

代码示例:

方式一：使用反射，获取到指定文件在Java虚拟机上的资源表现形式，将其转换为Java类并利用IO流读取其中内容，使用缓冲区将其读取出来的字符串内容拼接完成。

```java
	public void demo() {
		//读取文件内容
		//绝对路径
//		File json_file = new File("C:\\Users\\Administrator\\Desktop\\jbos\\Ensemble.des.JsonPro\\src\\Person.json");
		
		//相对路径
		InputStream in = super.getClass().getClassLoader().getResourceAsStream("./Person.json");
		//getResourceAsStream 返回指定位置处的资源的输入流，通过此方法返回指定文件【资源】的输入流，那就可以利用IO流读取其中的内容。
		byte[] arr = new byte[10];
		int  num = -1;
		StringBuffer buf  = new StringBuffer();
		try {
			while((num = in.read(arr)) != -1) {
				String  str = new String(arr,0,num);
				buf.append(str);
				//每读取一次文件内容，将读取出来的字符串数据添加到StringBuffer缓冲区中。
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
		String  result = buf.toString();
		// 将StringBuffer缓冲区中的所有内容转换为字符串
		JSONObject json = new JSONObject(result);
        //JSONObject json = JSONObject.fromObject(result);
		System.out.println(json);
		/*
		 * 输出
		 * {"Adredd":{"School":"xian","HOME":"beijin"},"name":"Ajax","age":13}
		 * */
}
```

方式二：

使用到外部工具库，commons-io.jar 包，此包中，可以针对于文件与流进行一些处理操作。

代码示例：

```java
public void demo1() {
		try {
    String str = FileUtils.readFileToString(new File("C:\\Users\\Administrator\\Desktop\\jbos\\Ensemble.des.JsonPro\\src\\Person.json"));//需要注意的是由于是使用FIle类进行传参，所以资源地址必须为绝对路径
			JSONObject json = new JSONObject(str);
           //JSONObject json = JSONObject.fromObject(str);
			System.out.println(json);
			
		} catch (IOException e) {
			
			e.printStackTrace();
		}
		/**
		 * 输出
		 * {"Adredd":{"School":"xian","HOME":"beijin"},"name":"Ajax","age":13}
		 * */
	}
```

### 生成JSON文件

生成JSON文件可以通过JSONObject此类的write() 方法来完成。

json.write(file); 作用：将指定Java数据【Map，JavaBean，字符串】等数据写入到指定位置处的文件当中，并生成。

代码示例:

```java
public static void demo() {
		//使用JSONObject json.write(file) 方法来完成
		Map<String,Person> map = new HashMap<>();
		Person p1 = new Person(1,"Ajax","男",new Adress("American","China"));
		Person p2 = new Person(2,"Gson","女",new Adress("Germany","The French"));
		Person p3 = new Person(3,"Fastson","男",new Adress("The British","Russia"));
		
		map.put("Ajax", p1);
		map.put("Gson", p2);
		map.put("Fastson", p3);
		JSONObject  json = new JSONObject(map);
    //JSONObject json = JSONObject.fromObject(map);
		Writer write;
		try {
			int num =1;
			write = new FileWriter(new File("C:\\Users\\Administrator\\Desktop\\jbos\\Ensemble.des.JsonPro\\src\\Person"+(++num)+".json"));
			json.write(write);//核心代码
			write.close();
			//由于流在未关闭/刷新之前会有数据滞留，所以要关闭流，让其流区域刷新。
		} catch (IOException e) {
			e.printStackTrace();
		}
	
}
```

### JSONArray 

JSONArray 是一个数组容器，其中装载的是一堆JSON对象，就像Java的数组一样，以[{},{},{}],表示，{}是其中一个JSON对象。

JSONArray对象与JSONObject对象的使用方式一样，可以将Map，字符串、JavaBean等数据都转换为数组形式的JSON数据。

JSONObject 与JSONArray应用不同的地方就在于前者是将指定对象转换为另一个对象，后者是将指定对象转换为数组。

语法：

传统：

```java
JSONArray arr = new JSONArray(map);
//需要注意的是，传统的JSONArray不能转换Map集合，只能转换List数组
```

新版：

```java
JSONArray arr = JSONArray.fromObject(map);
```

##### 常用API

Object  ---  json.get(index); 

​	作用：根据传递指定索引值index，返回在该索引值处的JSON对象。

​	返回：Object 类型

int  ---  json.size();

​	作用： 返回此JSONArray 长度。

Set<?>  ---  json.keySet();

​	作用：获取到此JSONArray 中的所有JSON对象中的 键 。

​	返回：Set<?> 用于存储 键，可用于后期根据Set集合存储的键指定对应的属性值。

代码示例：

```java
//JSON数据转换为Map集合
public static void demo() {
	//JSON数据
	String  str = "["
					+ "{\"id\":1,\"name\":\"Ajax\",\"age\":13},"
					+ "{\"id\":2,\"name\":\"Gson\",\"age\":17},"
					+ "{\"id\":3,\"name\":\"Fastson\",\"age\":65}"
					+ "]";
		JSONArray arr  = JSONArray.fromObject(str);
		Map<String,Object> map  = new HashMap<>();
		for(int i=0;i<arr.size();i++) {
			//遍历JSONArray数组
			Object  obj = arr.get(i);//根据遍历，获取每一个JSON对象
			JSONObject json = (JSONObject) obj;//将每个遍历出来的JSON对象转换为JSON对象
			System.out.println(arr);
			Set<String>  keys = json.keySet();//将每个JSON对象存储到对应的Set集合中
			System.out.println(keys);
			for(String key : keys){
				Object value = json.get(key);//根据键获取到指定的属性值
				map.put(key, value);
				/*弊端：如果JSON数据中是统一键不同属性的形式，那么使用此方式，
			 * 此方式是按照指定键获取属性值然后分别存储在集合当中，而这样的话，如果是多个相同键的话，
				 * 那么就会一直根据此相同的键获取到最后一个属性值，则数据不对正。
				 */
			}
		/**输出：
			* [{"id":1,"name":"Ajax","age":13},{"id":2,"name":"Gson","age":17},{"id":3,"name":"Fastson","age":65}]
			[id, name, age]
			[{"id":1,"name":"Ajax","age":13},{"id":2,"name":"Gson","age":17},{"id":3,"name":"Fastson","age":65}]
			[id, name, age]
			[{"id":1,"name":"Ajax","age":13},{"id":2,"name":"Gson","age":17},{"id":3,"name":"Fastson","age":65}]
			[id, name, age]
			{name=Fastson, id=3, age=65}
			* */
		}
		System.out.println(map);
}
```



JSON解析技术

JSON的解析技术一共有三种，Android原生技术，Gson框架技术，FastJson框架技术，此三种技术主要都是用于JSON格式的数据与其他编程语言的数据传输过程中方便其进行数据交换。

Android原生技术

此技术是Google 公司推出的一款应用范围比较广的一套API技术，用于许多JSON进行数据传输时所需要的应用场景。