Math类：

	此类提供了一些用于数学运算的方法。

常见方法：

	ceil(float a);返回大于此参数最大值

	floor(float a):返回小于此参数最大值

	round(float a):返回此参数四舍五入的最大值

	pow(double a,double b):指定参数为某个参数的次方值，返回参数a的b次方。例：Math.pow(10,2):10的2次方

	random():返回0以内的伪随机数，【伪随机数指的是有规律的随机，真随机是无规律随机】，想要进行定义随机范围，直

接添加声明范围值即可，例：random()*100，可以发现，其实随机数方法的原始类型是double值。

Random类：

	此类为随机数类，java将Math.random()方法当中出现的随机数封装成了对象，意味着能直接利用此类进行随机数的设定。

	例：Random r = new Random(); r.nextdouble();此方法相当于Math.random();只是做了简写方式并且能对随机数做更多

的操作。