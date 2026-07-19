Scanner 类

	next 与nextLine的区别

	next（）：

	一定要读取到有效字符后才可以结束输入，对输入有效字符之前遇到的空格键、Tab键或Enter键等结束符，next（）方法会

自动将其去掉，只有在输入有效字符之后，next（）方法才将其后输入的空格键、Tab键或Enter键等视为分隔符或结束符。简单地说

，next（）查找并返回来自此扫描器的下一个完整标记。完整标记的前后是与分隔模式匹配的输入信息，所以next方法不能得到带空

格的字符串

	nextLine（）：

	方法的结束符只是Enter键，即nextLine（）方法返回的是Enter键之前的所有字符，它是可以得到带空格的字符串的。

	如果在next()方法后紧跟nextLine()方法，nextLine()方法会吃掉next()的回车符，造成第二个字符串接受了回车符，所以

通常在next()等方法后加上一个，scanner.nextLine()；用作标记，来吞掉回车符，如next()，nextInt()，nextFloat()，

nextDouble()等。