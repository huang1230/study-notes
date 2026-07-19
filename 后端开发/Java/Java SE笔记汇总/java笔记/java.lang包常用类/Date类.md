Date类：

	此类将日期封装成对象，并针对日期做出操作。最大的特点是可以将数据值转换为日期格式的形式输出，比如说将毫秒值

通过Date构造器或者settime(timeMilis)方法转换为日期格式的结果。这样就可以将该日期通过Date转成为对象的形式对日期的具

体字段进行操作。也可以通过gettime()方法将日期对象转换为毫秒值，这样就可以对具体的数值进行运算。

而获取到日期对象之后，想要对其日期对象中的值的具体字段进行操作，可建立DateFormat类来实现日期格式化。

Date类：

	DateFormat此类是日期/时间格式化子类的抽象类，它以与语言无关的方式格式化并解析日期或时间。DateFormat 可帮助

进行格式化并解析任何语言环境的日期。对于月、星期，甚至日历格式（阴历和阳历），其代码可完全与语言环境的约定无关。 

	并且此类还提供了许多代表风格的常量。由这些常量可以更改格式器的风格，如FULL【加上星期】，LONG【只显示年月日

】

	格式化是指将某个事物按照指定的格式重新转化，并将此事物重新建立。

	注意：	要格式化一个当前语言环境下的日期，可使用某个静态工厂方法： myString = DateFormat.getDateInstance

().format(myDate);

	工厂设计模式指的是能直接生产某个事物的设计方法，比如说返回对象，就像单例模式的返回唯一对象方法，也可以称之

为工厂设计模式，此设计模式可以使不能实例化的类自己获取自己定义的方法返回的对象来实现获取此类对象。

	注意：要格式化不同语言环境的日期，可在 getDateInstance() 的调用中指定它。 

	DateFormat df = DateFormat.getDateInstance(DateFormat.LONG, Locale.FRANCE);

常见方法：

	format();此方法可以将日期对象进行格式化。并返回一个格式器。

	getDateInstance();获取日期格式器，并且此格式器的格式风格为默认的yyyy-mm-ddd，年-月-日风格

	getDatetimeInstance();可指定风格形式，包括时间字段常量值获取指定的格式器日期。

	例：dateformat.getDatetimeInstance(DateFormat.LONG,DateFormat.LONG);

自定义格式器风格：

	如果不想用函数库提供的格式常量的话，因为DateFormat类不能被直接实例化，所以可以使用DateFormat的子类

SimpleDateFormat类来进行格式自定义。其实DateFormat类的格式来源都是来自于其子类SimpleDateFormat

SimpleDateFormat类：

	此类为DateFormat 的子类，SimpleDateFormat 是一个以与语言环境有关的方式来格式化和解析日期的具体类。也就是说

SimpleDateFormat 使得可以选择任何用户定义的日期-时间格式的模式。
	
	并且此类还提供了A-Z字母来表示的相关日期格式化字符。

	字符串转日期对象：使用parse()方法，注意：当字符串的格式与建立的格式器格式不一时，要么通过SimpleDateFormat子

类进行自定义日期格式，要么直接使用函数库提供的格式常量

	日期对象转字符串：使用format()方法

DateFormatSymbols类：

	此类为公共类，并不抽象，其实在DateFormat以及SimpleDateFormat创建的格式器动作中，创建的是此类的格式器，也就是

说此类才是真正的格式器类，DateFormat以及SimpleDateFormat只不过是引用了此类的结构功能。

	但是通常不应直接使用 DateFormatSymbols。建议最好使用 DateFormat 类的工厂方法创建日期-时间格式器，这些方法自

动为格式器创建一个 DateFormatSymbols
