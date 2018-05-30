# 希遇-软件开发规范

## MAVEN库命名规约

1.【强制】定义 GAV遵从以下规则：

1） GroupID格式：com.rent

2） ArtifactID格式：产品线名[-模块名]。


2.【建议】版本号命名方式：主版本号.次版本号.修订号

1） 主版本号：当做了不兼容的 API 修改，或者增加了能改变产品方向的新功能。

2） 次版本号：当做了向下兼容的功能性新增（新增类、接口等）。

3） 修订号：修复 bug，没有修改方法签名的功能加强，保持 API 兼容性。

3.【强制】线上应用不要依赖 SNAPSHOT版本

## JAVA编程规约

### 命名规约

1.【强制】工程命名均以小写字母 + 下划线法命名。

2.【强制】java包名均已小写字母命名，如果需要多个词，用小写字母 + 下划线法命名。

3.【强制】java类名均以大驼峰命名格式命名。

4.【强制】java类中方法名、参数名、成员变量、局部变量都以小驼峰命名格式命名。

5.【强制】常量命名全部大写，单词间用下划线隔开，力求语义表达完整清楚，不要嫌名字长。

正例： MAX\_STOCK\_COUNT

6.【强制】对于 Service和 DAO类，基于 SOA的理念，暴露出来的服务一定是接口，内部

的实现类用 Impl的后缀与接口区别。

正例：CacheServiceImpl实现 ICacheService接口。

7.【参考】枚举类名建议带上 Enum后缀，枚举成员名称需要全大写，单词间用下划线隔开。

8.【推荐】如果使用到了设计模式，建议在类名中体现出具体模式。

说明：将设计模式体现在名字中，有利于阅读者快速理解架构设计思想。

正例：

public class OrderFactory;

public class LoginProxy;

public class ResourceObserver;

9.【参考】Service/DAO层方法命名规约

1） 获取单个对象的方法用 get做前缀。

2） 获取多个对象的方法用 list做后缀。

3） 获取统计值的方法用 count做后缀。

4） 插入的方法用 save（推荐）或 insert做前缀。

5） 删除的方法用 remove（推荐）或 delete做前缀。

6） 修改的方法用 update做前缀。

### OOP规约

1.【强制】避免通过一个类的对象引用访问此类的静态变量或静态方法，无谓增加编译器解析成本，直接用类名来访问即可。

2【建议】所有的覆写方法，必须加@Override注解。

反例：getObject()与 get0bject()的问题。一个是字母的 O，一个是数字的 0，加@Override

可以准确判断是否覆盖成功。另外，如果在抽象类中对方法签名进行修改，其实现类会马上编译报错。

3.【强制】相同参数类型，相同业务含义，才可以使用 Java的可变参数，避免使用 Object。

说明：可变参数必须放置在参数列表的最后。（提倡同学们尽量不用可变参数编程）

正例：public User getUsers(String type, Integer... ids)


4.不能使用过时的类或方法。

说明：java.net.URLDecoder 中的方法 decode(StringencodeStr) 这个方法已经过时，应

该使用双参数 decode(String source, String encode)。接口提供方既然明确是过时接口，

那么有义务同时提供新的接口；作为调用方来说，有义务去考证过时方法的新实现是什么。

6.【建议】Object的 equals方法容易抛空指针异常，应使用常量或确定有值的对象来调用

equals。

正例： &quot;test&quot;.equals(object);

反例： object.equals(&quot;test&quot;);

说明：推荐使用 java.util.Objects#equals （JDK7引入的工具类）。
字符串比较，采用apache的common-lang3包中StringUtils来判断

7.【建议】所有的相同类型的包装类对象之间值的比较，全部使用 equals方法比较。

说明：对于 Integer var = ?在-128至 127之间的赋值，Integer对象是在IntegerCache.cache产生，会复用已有对象，这个区间内的 Integer值可以直接使用==进行判断，但是这个区间之外的所有数据，都会在堆上产生，并不会复用已有对象，这是一个大坑，推荐使用 equals方法进行判断。

8.【建议】关于基本数据类型与包装数据类型的使用标准如下：

1） 所有的 POJO类属性必须使用包装数据类型。

2） RPC方法的返回值和参数必须使用包装数据类型。

3） 所有的局部变量使用基本数据类型。

说明：POJO类属性没有初值是提醒使用者在需要使用时，必须自己显式地进行赋值，任何

NPE问题，或者入库检查，都由使用者来保证。

正例：数据库的查询结果可能是 null，因为自动拆箱，用基本数据类型接收有 NPE风险。

反例：比如显示成交总额涨跌情况，即正负 x%，x为基本数据类型，调用的 RPC服务，调用不成功时，返回的是默认值，页面显示：0%，这是不合理的，应该显示成中划线-。所以包装数据类型的 null值，能够表示额外的信息，如：远程调用失败，异常退出。

9.【强制】定义 DO/DTO/VO等 POJO类时，不要设定任何属性默认值。

反例：POJO类的 gmtCreate默认值为 new Date();但是这个属性在数据提取时并没有置入具

体值，在更新其它字段时又附带更新了此字段，导致创建时间被修改成当前时间。

10.【强制】序列化类新增属性时，请不要修改 serialVersionUID字段，避免反序列失败；如果完全不兼容升级，避免反序列化混乱，那么请修改 serialVersionUID值。

说明：注意 serialVersionUID不一致会抛出序列化运行时异常。

11.【强制】构造方法里面禁止加入任何业务逻辑，如果有初始化逻辑，请放在 init方法中。

12.【参考】POJO类必须写 toString方法。使用 IDE的中工具：source&gt;generate toString时，如果继承了另一个 POJO类，注意在前面加一下 super.toString。

说明：在方法执行抛出异常时，可以直接调用 POJO的 toString()方法打印其属性值，便于排查问题。

13.【参考】使用索引访问用 String的 split方法得到的数组时，需做最后一个分隔符后有无

内容的检查，否则会有抛 IndexOutOfBoundsException的风险。

说明：

String str = &quot;a,b,c,,&quot;;

String[] ary = str.split(&quot;,&quot;);

//预期大于 3，结果是 3

System.out.println(ary.length);

14.【推荐】当一个类有多个构造方法，或者多个同名方法，这些方法应该按顺序放置在一起，便于阅读。

15.【推荐】 类内方法定义顺序依次是：公有方法或保护方法 &gt; 私有方法 &gt; getter/setter

方法。

说明：公有方法是类的调用者和维护者最关心的方法，首屏展示最好；保护方法虽然只是子类关心，也可能是&quot;模板设计模式&quot;下的核心方法；而私有方法外部一般不需要特别关心，是一个黑盒实现；因为方法信息价值较低，所有 Service和 DAO的 getter/setter方法放在类体最后。

16.【推荐】setter方法中，参数名称与类成员变量名称一致，this.成员名 = 参数名。在

getter/setter方法中，尽量不要增加业务逻辑，增加排查问题的难度。

反例：

public Integer getData() {

if (true) {

return data + 100;

} else {

return data - 100;

}

}

17.【推荐】循环体内，字符串的连接方式，使用 StringBuilder的 append方法进行扩展。

反例：

String str = &quot;start&quot;;

for (int I = 0; I &lt; 100; i++) {

str = str + &quot;hello&quot;;

}

说明：反编译出的字节码文件显示每次循环都会 new出一个 StringBuilder对象，然后进行

append操作，最后通过 toString方法返回 String对象，造成内存资源浪费。

18.【推荐】下列情况，声明成 final会更有提示性：

1） 不需要重新赋值的变量，包括类属性、局部变量。

2） 对象参数前加 final，表示不允许修改引用的指向。

3） 类方法确定不允许被重写。

19.【推荐】慎用 Object的 clone方法来拷贝对象。

说明：对象的 clone方法默认是浅拷贝，若想实现深拷贝需要重写 clone方法实现属性对象

的拷贝。

20.【推荐】类成员与方法访问控制从严：

1） 如果不允许外部直接通过 new来创建对象，那么构造方法必须是 private。

2） 工具类不允许有 public或 default构造方法。

3） 类非 static成员变量并且与子类共享，必须是 protected。

4） 类非 static成员变量并且仅在本类使用，必须是 private。

5） 类 static成员变量如果仅在本类使用，必须是 private。

6） 若是 static成员变量，必须考虑是否为 final。

7） 类成员方法只供类内部调用，必须是 private。

8） 类成员方法只对继承类公开，那么限制为 protected。

21.【强制】接口改变后,文档要同步更新，并在技术群中全员广播3次。

目前开发人员对接主要靠接口文档，所以接口一旦开始使用（上到测试环境）。后续调整在通知到相关人外，还要在群里进行广播3次。

22.【强制】程序中所有service层的public类型的方法 均需要增加 “注释调用方法参数”（如果是map，需要确定里面都有哪些key，必填项是哪些）。

程序代码以后会多人调用和维护，需要让使用的人清晰知道参数有哪些（如果参数（或者Map类型key），如果超过10个，可以标注参数获取规则，如：见元数据文档、某个Bean等）

23.【推荐】处理时间超过30秒的程序，需要增加sleep。避免进行无畏的扫描，和CPU的过多占用。

24.【强制】大任务、循环监听任务 和 定时任务，需要单独部署，不能和业务模块混杂在一起。


### 并发处理

1.【强制】获取单例对象需要保证线程安全，其中的方法也要保证线程安全。

说明：资源驱动类、工具类、单例工厂类都需要注意。

2.【强制】创建线程或线程池时请指定有意义的线程名称，方便出错时回溯。

正例：

public class TimerTaskThread extends Thread {

public TimerTaskThread() {

super.setName(&quot;TimerTaskThread&quot;); ...

}

3.【强制】线程资源必须通过线程池提供，不允许在应用中自行显式创建线程。

说明：使用线程池的好处是减少在创建和销毁线程上所花的时间以及系统资源的开销，解决资源不足的问题。如果不使用线程池，有可能造成系统创建大量同类线程而导致消耗完内存或者&quot;过度切换&quot;的问题。

4.【建议】线程池不允许使用 Executors去创建，而是通过 ThreadPoolExecutor的方式，这样的处理方式让写的同学更加明确线程池的运行规则，规避资源耗尽的风险。

说明：Executors返回的线程池对象的弊端如下：

1）FixedThreadPool和 SingleThreadPool:

允许的请求队列长度为 Integer.MAX\_VALUE，可能会堆积大量的请求，从而导致 OOM。

2）CachedThreadPool和 ScheduledThreadPool:

允许的创建线程数量为 Integer.MAX\_VALUE，可能会创建大量的线程，从而导致 OOM。

5.【参考】SimpleDateFormat 是线程不安全的类，一般不要定义为 static变量，如果定义为static，必须加锁，或者使用 DateUtils工具类。

正例：注意线程安全，使用 DateUtils。亦推荐如下处理：

private static final ThreadLocal&lt;DateFormat&gt; df
 = new ThreadLocal&lt;DateFormat&gt;() {

@Override

protected DateFormat initialValue() {

return new SimpleDateFormat(&quot;yyyy-MM-dd&quot;);

}

};

说明：如果是JDK8的应用，可以使用Instant代替Date，LocalDateTime代替Calendar，

DateTimeFormatter代替Simpledateformatter，官方给出的解释：simple beautiful strong

immutablethread-safe。

6.【推荐】高并发时，同步调用应该去考量锁的性能损耗。能用无锁数据结构，就不要用锁；能锁区块，就不要锁整个方法体；能用对象锁，就不要用类锁。

7.【强制】对多个资源、数据库表、对象同时加锁时，需要保持一致的加锁顺序，否则可能会造成死锁。说明：线程一需要对表 A、B、C依次全部加锁后才可以进行更新操作，那么线程二的加锁顺序也必须是 A、B、C，否则可能出现死锁。

8.【强制】并发修改同一记录时，避免更新丢失，需要加锁。要么在应用层加锁，要么在缓存加锁，要么在数据库层使用乐观锁，使用 version作为更新依据。

说明：如果每次访问冲突概率小于 20%，推荐使用乐观锁，否则使用悲观锁。乐观锁的重试次数不得小于 3次。

9.【参考】多线程并行处理定时任务时，Timer运行多个 TimeTask时，只要其中之一没有捕获抛出的异常，其它任务便会自动终止运行，使用 ScheduledExecutorService则没有这个问题。

10.【参考】volatile解决多线程内存不可见问题。对于一写多读，是可以解决变量同步问题，

但是如果多写，同样无法解决线程安全问题。如果是 count++操作，使用如下类实现：

AtomicInteger count = new AtomicInteger(); count.addAndGet(1); 如果是 JDK8，推

荐使用 LongAdder对象，比 AtomicLong性能更好（减少乐观锁的重试次数）。

11.【参考】 HashMap在容量不够进行 resize时由于高并发可能出现死链，导致 CPU飙升，在开发过程中注意规避此风险。

12.【参考】ThreadLocal无法解决共享对象的更新问题，ThreadLocal对象建议使用 static修饰。这个变量是针对一个线程内所有操作共有的，所以设置为静态变量，所有此类实例共享此静态变量 ，也就是说在类第一次被使用时装载，只分配一块存储空间，所有此类的对象(只要是这个线程内定义的)都可以操控这个变量。

