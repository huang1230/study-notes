java.lang.reflect  类 Constructor<T>

`Constructor` 此类提供了对类的单个构造器方法的信息以及访问权限。

`Constructor` 允许在将实参与带有底层构造方法的形参的 newInstance()  匹配时进行扩展转换，但是如果发生收缩转换，则抛出 `IllegalArgumentException`。 

此类可以通过其自己的newInstance()方法来获取类所有指定的构造器。

~~~java 
public T newInstance(Object... initargs)
              throws InstantiationException,
                     IllegalAccessException,
                     IllegalArgumentException,
                     InvocationTargetException
                     使用此 Constructor 对象表示的构造方法来创建该构造方法的声明类的新实例，并用指定的初始化参数初始化该实例。个别参数会自动解包，以匹配基本形参，必要时，基本参数和引用参数都要进行方法调用转换。 
如果底层构造方法所需形参数为 0，则所提供的 initargs 数组的长度可能为 0 或 null。 

如果构造方法的声明类是非静态上下文的内部类，则构造方法的第一个参数需要是封闭实例；请参阅Java 语言规范 第 15.9.3 节。 

如果所需的访问检查和参数检查获得成功并且实例化继续进行，这时构造方法的声明类尚未初始化，则初始化这个类。 

如果构造方法正常完成，则返回新创建且已初始化的实例。 
~~~

但是通过此方法获取多参数构造器的时候，要获取指定类的指定多参数构造器明确参数类型的时候，使用的也是基本数据类型所对应的Class类。相当于是用Class类来表示所有Class参数成员。这样就能获取到相应的构造器并给定具体的实参创建相应的对象。例如：

~~~java 
Constructor c = clazz.getConstructor(String.class,int.class);

Object obj = Constructor .newInstance("黄开军",30);

而以上方式等同于  Demo  demo = new Demo("黄开军",30);
~~~

