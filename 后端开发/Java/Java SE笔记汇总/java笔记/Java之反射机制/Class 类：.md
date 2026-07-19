Class 类：

此类的实例表示正在运行的java程序中的类或者接口。数组类也可以属于为映射Class类，并且数组存储的所有对象都共享此数组的CLass类、并且所有的基本数据类型包括void都属于Class对象。

此类没有公共构造方法。此类的对象是在加载类时由 Java 虚拟机以及通过调用类加载器中的  `defineClass` 方法自动构造的。

而实现反射技术的方式有三种，

​	一种是由类的实例对象来通过Object类的getClass()方法获取到其类的Class字节码对象，但是此方式比较麻烦，且类必须创建实例对象。

```java
Demo demo  = new Demo();
Class <? extends Object> clazz = demo.getClass();
```

​	一种是通过类在编译出Class字节码文件之后就自带的静态属性，.class，来表示此类的字节码文件对象，但是此方式要明确类名称来获取静态成员才能得到，没有扩展性。

```java
Class <? extends Object> clazz =Demo.class;
```

​	一种是通过Class类的静态forname()方法，通过指定类名称的字符串表现形式来完成对指定类名的class文件寻找并获取到此类的class文件对象。但是需要注意的是，通过此方法获取字节码文件对象的时候，指定的类，必须为包含了包名的完整类名称，因为此方法是依据其java安装的默认path路径，且因为java源代码文件都是位于java安装的路径，所以也可以说是在当前目录下去找【java源代码文件的默认路径】相应的Class文件来获取此类文件对象，所以必须明确包名【路径】。

~~~java
Class <? extends Object>clazz = Class.forname("com.huang.Demo.【类名称】");
~~~

在早期的时候，创建对象都是先找寻此类的字节码文件，先让字节码文件对象加载进内存当中，然后依据字节码文件对象创建类的实例。例：

```java 
com.huang.Demo.Demo1 demo = new com.huang.Demo.Demo1();
```

但是这种方式创建实例，扩展性不强，而且必须明确类名。到了反射技术的时候，可以使用Class文件对象来进行扩展性更强的方式。直接给定名称，去寻找相应的字节码文件，然后获取到字节码文件对象之后，通过字节码文件对象来操作构造器以及new表达式。获取到字节码对之后，就可以通过newInstance();来创建指定类的对象，但是此方法也仅仅相当于是空参构造函数。例：

~~~java
public T newInstance()
              throws InstantiationException,
                     IllegalAccessException创建此 Class 对象所表示的类的一个新实例。如同用一个带有一个空参数列表的 new 表达式实例化该类。如果该类尚未初始化，则初始化这个类。 
~~~

~~~java
String strname = "com.huang.Demo.Demo1";
CLass <? extends Object> clazz = Class.forname(strname);
Object obj = clazz.newInstance();//只获取空参数构造器
~~~

通过这种方式获取的类实例，虽然代码行数比较多，但是扩展性高，并且要求低，不需要直接导入名称，只需将要获取的类名称参数暴露在xml配置文件当中，通过读取配置文件当中所包含的类名称来进行获取类名称字符串并进行实例创建。简单理解就是，开发者向xml配置文件写入类名称信息，程序源码暴露出Class.forname();此方法，并指定程序读取xml配置文件中开发者后期所存储的类名称将其作为参数传入此方法作为要寻找到字节码文件即可，此方式耦合性比较低，内聚比较高。

但是通过Class类自己的newInstance()方法仅仅是针对于空参数构造器而言，如果指定的类并没有提供空参构造器，或者将其私有化变为单例模式类的话，那么此方法也获取不到类的构造器，并且会抛出IllegalAccessException等异常 

所以为了更好的获取到指定类文件的构造器，就需要单独对构造器此概念进行单独的处理。就需要用到反射体系当中的成员子类来对反射字节码文件对象当中的成员进行单独处理。

在Class类当中，

能高效安全的获取构造器的方法为getConstructor()返回此反射对象的构造器类，以及getConstructors()返回此反射对象的构造器对象数组。

获取字段信息的方法则为getField或getField[](),

获取方法信息的方法则为getMethod(String name, Class<?>... parameterTypes)或getMethods() 

~~~java 
如果当想要获取到的构造器为私有的，也可以直接在Class类当中使用getDeclaredxxxxx()方法获取到私有成员。
Constructor<T> getDeclaredConstructor(Class<?>... parameterTypes) 
          返回一个 Constructor 对象，该对象反映此 Class 对象所表示的类或接口的指定构造方法。 
Field getDeclaredField(String name) 
          返回一个 Field 对象，该对象反映此 Class 对象所表示的类或接口的指定已声明字段。 
 Method getDeclaredMethod(String name, Class<?>... parameterTypes) 
          返回一个 Method 对象，该对象反映此 Class 对象所表示的类或接口的指定已声明方法。 
~~~

