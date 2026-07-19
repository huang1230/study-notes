java 1.7新特性：try-with-resource结构

​	try-with-resource结构是java 7 新推出来的一种异常处理优化结构，此结构不同于try-catch-finally结构。一般异常都是用于管理本地底层资源调用的，所以也专门针对于资源抛出的异常结构进行了优化。

​	由于在旧版本中的try-catch-finally结构当中，finally块中的内容无论如何都会执行，如果当try块抛出了异常，finally块也同时抛出了异常，这时候就会导致无法选择到底哪个异常先进栈内存进行异常传播，是先结束finally块的资源使用权限还是先处理try块资源在使用的权限。并且在很多时候，有可能try块在使用资源的过程中发生了异常，但是finally块关闭资源的作用因为try块抛出异常也导致资源关闭失败抛出异常。所以为了避免这种问题，采用了新模式try-with-resource结构：

java1.7新版本

~~~java
try(FileInputStream file = new FileInputStream("x.txt")；BufferedInputStream bu =new BufferedInputStream()){}
  Stringcount = bu.readLine();
    ...
}catch (FileNotFoundException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
}
与旧版本异常结构不同的是，新结构将有可能使用资源的区域放在了try关键字后的括号中(..）在此括号中开启的资源会在此结构使用完之后自动关闭使用的资源FileInputStream，并且如果此时在此处开启了多个资源，那么就会按照代码的顺序的逆序逐个进行自动关闭。而之所以此结构能在使用完之后自动关闭，是因为这些资源类在java1.7都实现了java.lang.AutoCloseable接口，此接口的唯一作用就是关闭资源，调用close()方法，而也只有实现了这个接口的类才能在try-with-resource结构当中使用。可以看到新结构与就结构最大的表面不同就是去除了finally块。而且新版本结构代码量也必旧版本结构要少。

Interface AutoCloseable
void close()【唯一方法】 throws 异常
	关闭此资源，放弃任何潜在资源。 在try -with-resources语句管理的对象上自动调用此方法。 
除了java内置类实现此接口可以在ry -with-resources语句管理的对象上自动调用此方法外，也可以自定义类来实现此接口在ry -with-resources语句运用。

~~~

旧版本

~~~java
try {
BufferedReader	bi = new BufferedReader(new InputStreamReader(System.in, "GBK"));
			String line  = bi .readLine();
			if("true".equals(line)){
				SplitFile();
			}
			else 
				System.exit(1000);
		} catch ( IOException e) {
			e.printStackTrace();
		}finally{
            bi.close();
		}
~~~

