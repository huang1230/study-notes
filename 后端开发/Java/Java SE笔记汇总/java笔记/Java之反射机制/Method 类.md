Method 类

此类的作用是获取到反射对象的方法，将方法单独封装成对象来操作。此类可以通过Class对象的getMethod()方法或getMethod[]()获取到。其允许在匹配要调用的实参与底层方法的形参时进行扩展转换；但如果要进行收缩转换，则会抛出  `IllegalArgumentException`。 

而在使用getMethod()方法获取到单独的方法对象的时候，必须明确无参以及有参方法的区别。并且使用此方法不但会获取到本类的方法，还会获取到来自父类继承下来的所有方法，但不包含父类的私有成员方法。

~~~java
Method getDeclaredMethod(String name, Class<?>... parameterTypes) 
          返回一个 Method 对象，该对象反映此 Class 对象所表示的类或接口的指定已声明方法。 
Method[] getDeclaredMethods()  
          返回 Method 对象的一个数组，这些对象反映此 Class 对象表示的类或接口声明的所有方法，包括公共、保护、默认（包）访问和私有方法，但不包括继承的方法 

~~~

此对象能对抽象方法，私有方法，公共以及默认等级别的方法做出开发者想要的操作。

将方法单独封装成Field对象之后。可以使用invoke()方法来执行指定的无参或带参方法。并且就像Field一样，要明确方法的所属类，就好比【对象】.【方法()】。

~~~java
public Object invoke(Object obj,
                     Object... args)
              throws IllegalAccessException,
                     IllegalArgumentException,
                     InvocationTargetException对带有指定参数的指定对象调用由此 Method 对象表示的底层方法。个别参数被自动解包，以便与基本形参相匹配，基本参数和引用参数都随需服从方法调用转换。 
如果底层方法是静态的，那么可以忽略指定的 obj 参数。该参数可以为 null。 

如果底层方法所需的形参数为 0，则所提供的 args 数组长度可以为 0 或 null。 

如果底层方法是实例方法，则使用动态方法查找来调用它，这一点记录在 Java Language Specification, Second Edition 的第 15.12.4.4 节中；在发生基于目标对象的运行时类型的重写时更应该这样做。 

如果底层方法是静态的，并且尚未初始化声明此方法的类，则会将其初始化。 

如果方法正常完成，则将该方法返回的值返回给调用者；如果该值为基本类型，则首先适当地将其包装在对象中。但是，如果该值的类型为一组基本类型，则数组元素不 被包装在对象中；换句话说，将返回基本类型的数组。如果底层方法返回类型为 void，则该调用返回 null。 

~~~

~~~java
Class<?> getReturnType() 
          返回一个 Class 对象，该对象描述了此 Method 对象所表示的方法的正式返回类型。 
          接收有值的返回结果。
~~~

