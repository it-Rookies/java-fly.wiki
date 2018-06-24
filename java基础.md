# 前言
学习任何一门语言，需要持之以恒，心平气和，勿心浮气躁，自勉！
# java基础
## 数据类型
### 数据类型分类
![](https://upload-images.jianshu.io/upload_images/10470305-1c339d671c86fefd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/544)
### 基本数据类型
基本数据类型分配的内存空间在stack上，只有在类的属性中才有默认初始化值。
#### 8个基本数据类型
byte: byte占8位二进制、有符号的，以二进制补码表示的整数 最小值是 -128（-2^7）； 最大值是 127（2^7-1）； 默认值是 0； byte 类型用在大型数组中节约空间，主要代替整数，因为 byte 变量占用的空间只有 int 类型的四分之一，默认值是 0。

short：16位二进制，有符号的，以二进制补码表示的整数。取值范围 -32768~32767（15次方），默认值是 0。

int：32位二进制，有符号的，以二进制补码表示的整数。取值范围-2147483648~2147483647 （31次方），默认值是 0。

long：64位二进制，有符号的，以二进制补码表示的整数。-9223372036854775808~9223372036854775807（63次方），默认值是 0L。

float：32位二进制，符合IEEE 754标准的浮点数。在储存大型浮点数组的时候可节省内存空间。浮点数不能用来表示精确的值，如货币。表示时最好加后缀f,如：1.0f，默认值是 0.0f。

double 数据类型是双精度、64 位、符合IEEE 754标准的浮点数；浮点数的默认类型为double类型；表示时可 加后缀d,如：1.0d，默认值是 0.0d。

boolean只有true和false两个值，默认值是 false。

char类型是一个单一的 16 位 Unicode 字符，char 数据类型可以储存任何字符。

**引用数据类型**
引用数据类型存储空间分为两部分，一个在stack中，一个在heap中。一般在stack（栈）中存放堆中内存地址，堆里面存放实际的数据。引用数据类型在类中初始化为null。

**基本数据类型和引用类型的差异**
1. 基本数据类型变量名指向具体的数值。引用数据类型变量名指向->内存地址
2. 基础数据类型在变量声明后，立刻就会分配内存空间。引用数据类型变量声明后，分配的是内存地址，不分配内存。
3. 基本数据内存分配在栈上。引用数据类型在堆上。
4. 基本数据类型使用==比较相等，比较的是值是否相等。引用数据类型使用==比较的是内存地址是否相等，使用equals也是比较内存地址是否相同，可以重写equals方法判断对象值相同即可。

**注意：==和equals的区别**
1. 对于字符串变量：“==”比较两个变量本身的值，即两个对象在内存中的首地址。“equals()”比较字符串中所包含的内容是否相同
2. 对于非字符串变量来说，"=="和"equals"方法的作用是相同的都是用来比较其对象在堆内存的首地址，即用来比较两个引用变量是否指向同一个对象

**基本数据类型的包装类**
![](https://upload-images.jianshu.io/upload_images/6649960-4c99d433800ff90f?imageMogr2/auto-orient/strip%7CimageView2/2/w/606)
**常用方法**
1. xxxValue（）

包装类转换为基本类型
![](https://img-blog.csdn.net/20160822231814354)
2. valueOf()

基本数据类型转换为包装类
![](https://img-blog.csdn.net/20160822232313079)
3. parseXXX（）

将字符串变成基本数据类型
例如 String str="123";int i=Integer.parseInt(str);
4. 基本数据类型转换为字符串三种方法

a)String.valueOf(数据类型)方法

b)任何基本数据类型与字符串使用了"+"操作后都表示变为字符,但是会存在内存垃圾，+操作会创建一下新的对象。

c)使用包装类的toString()
**注意**
[-128,127]缓存问题，自动装箱时，对于-128-127之间的值, 为了提高效率Integer类会进行缓存处理， 这个区间的值仍然会当做基本数据类型处理，这个范围之外当做对象来处理。
## 运算符
java运算符是来操纵变量：算术运算符、关系运算符、位运算符、逻辑运算符、赋值运算符、条件运算符和instanceof运算符。
### 算术运算符
![](https://img.alicdn.com/tfs/TB1Rtb9yQyWBuNjy0FpXXassXXa-1084-656.png)
### 关系运算符
![](https://img.alicdn.com/tfs/TB1ngoayKSSBuNjy0FlXXbBpVXa-629-404.png)
### 位运算符
![](https://img.alicdn.com/tfs/TB1KJL2yHGYBuNjy0FoXXciBFXa-625-496.png)
### 逻辑运算符
![](https://img.alicdn.com/tfs/TB1O4VJyWmWBuNjy1XaXXXCbXXa-656-263.png)
### 赋值运算符
![](https://img.alicdn.com/tfs/TB1AF.byKSSBuNjy0FlXXbBpVXa-642-680.png)
### 条件运算符
条件运算符也被称为三元运算符。该运算符有3个操作数，并且需要判断布尔表达式的值。该运算符的主要是决定哪个值应该赋值给变量。
### instanceof
该运算符用于操作对象实例，检查该对象是否是一个特定类型（类类型或接口类型）。
## 表达式
表达式是由一个或多个操作数通过运算符组合而成。最简单的表达式仅由一个运算符和一个操作数构成，较复杂的表达式则由多个运算符以及多个操作数构成。表达式的计算结果为一个值，如果是逻辑运算表达式，其计算结果为逻辑值结果，即真或假，在java编程中，逻辑值为boolean类型。
## 选择和循环
### 选择
1. if语句对条件表达式进行一次测试，若测试为真，则执行下面的语句，否则跳过该语句:if(判断条件){}
2. 当条件表达式为真时，执行语句块1，否则，执行语句块2。即else部分:if(判断条件){}else{}
3. if-else if-else
4. Switch语句：case标签必须是整数(byte,short,char,int)或者枚举，不能是字符串（JDK7之前),一般在每个case后面都要加break，防止出现case穿透现象.JDK7中的switch新特性：Switch语句case标签可以是字符串
### 循环
1. while(判断条件){}，特点：先判断，后执行
2. do{}while(判断条件)，特点：先执行，后判断
## 类与对象
类是事物的抽象描述，对象是类的实例化，具体的事物。
类有属性和行为来构成。

面向对象三大特性：封装、继承和多态
1. 封装：1）将某些东西包装在一起，然后以新的完整形式呈现出来；
2）隐藏属性、方法或实现细节的处理方式称为封装；
3）封装其实就是有选择性地公开或隐藏某些信息，它解决了数据的安全性问题
2. 继承：就是重用现有的类来生成新类的一种特征。
3. 多态：指同一函数在不同的类中有不同的实现。
### 普通类
基础声明形式

```
[访问权限修饰符][修饰符] class 类名{
    成员列表
}
如：public final class Test{}
```
1. 访问权限修饰符

public：公有的，完全公开的。类内部&本包&子类&外部包均可以使用

protected：本包和所有子类。类内部&本包&子类可以使用，外部包不可以使用

private：私有的，不公开的。类内部可以使用

default：默认的。类内部&本包可以使用

2. 修饰符
1. final：修饰一个类，称为终态类或终极类，终态类不能有子类。修饰一个方法：称为终态方法或终极方法，终态方法不能被重写。修饰一个变量：是常量，其值在程序中只能设定一次，之后不能再被改变。
2. abstract：abstract可以修饰类或成员方法，表明被修饰的成分是抽象的，分别称为抽象类或抽象方法。抽象方法只需给出原型说明，方法体是空的。含有抽象方法的类必须说明为抽象类。
3. native：java 中的 native 修饰符表示被修饰的方法由本地语言实现；java应用需要与java外面的环境交互。这是本地方法存在的主要原因；
JVM支持着java语言本身和运行时库，它是java程序赖以生存的平台，通过使用本地方法，我们得以用java实现了jre的与底层系统的交互；
4. synchronized：synchronized 关键字声明的方法同一时间只能被一个线程访问，可以应用于四个访问修饰符。
5. transient：transient修饰的实例变量，不会被持久化。
6. volatile：修饰的成员变量在每次被线程访问时，都强制从共享内存中重新读取该成员变量的值。而且，当成员变量发生变化时，会强制线程将变化值回写到共享内存。
7. static：无论一个类实例化多少对象，它的静态变量只有一份拷贝;局部变量不能被声明为 static 变量；static方法是类方法，是可以直接用类名调用；在类方法中不能使用this，原因很简单，就像OC当中的self。类方法是可以直接用类名来调用的，该过程总不存在对象，因此是没有该类的实例化对象的，所以不存在self；
### 接口
什么是接口？接口是规范，是模板，是统一标准。

接口是比抽象类更进一步的抽象，实现该接口的实现类必须要实现该接口的所有方法。

```interface 接口名称{
全局常量；
抽象方法
}
```
**特性**
1. 接口中所有方法的访问权限public
2. 接口中所有成员变量自动变为：public static final，在interface中一般不定义数据成员
3. 接口中不存在实现的方法
4. 不能使用new实例化一个接口，但是可以声明一个接口变量，该变量必须引用一个实现该接口的类的对象。可以使用instanceof检查一个对象是否实现了特定的接口。


**接口与抽象类的区别**
抽象类是对类抽象，而接口是对行为的抽象。抽象类是对整个类整体进行抽象，包括属性、行为，但是接口却是对类局部（行为）进行抽象。 抽象类所代表的是“is-a”的关系，而接口所代表的是“like-a”的关系。
**接口和抽象类设计时考虑案例**
参考：[接口和抽象类设计案例](https://www.jianshu.com/p/cc3850d7b5e2)
**面向对象设计的5个基本原则**
1. 单一职责原则（Single-Resposibility Principle）
2. 开放封闭原则（Open-Closed principle）： 实现开开放封闭原则的核心思想就是对抽象编程，而不对具体编程，因为抽象相对稳定。让类依赖于固定的抽象，所以修改就是封闭的；而通过面向对象的继承和多态机制，又可以实现对抽象类的继承，通过覆写其方法来改变固有行为，实现新的拓展方法，所以就是开放的。
3. Liskov替换原则（Liskov-Substituion Princile）：Liskov替换原则，主要着眼于对抽象和多态建立在继承的基础上，因此只有遵循了Liskov替换原则，才能保证继承复用是可靠地。实现的方法是面向接口编程：将公共部分抽象为基类接口或抽象类，通过Extract Abstract Class，在子类中通过覆写父类的方法实现新的方式支持同样的职责。 
4. 依赖倒置原则（Dependecy-Inversion Principle）：
其核心思想是：依赖于抽象。具体而言就是高层模块不依赖于底层模块，二者都同依赖于抽象；抽象不依赖于具体，具体依赖于抽象。
5. 接口隔离原则（Interface-Segregation Principle）：其核心思想是：使用多个小的专门的接口，而不要使用一个大的总接口，接口有效地将细节和抽象隔离，体现了对抽象编程的一切好处，接口隔离强调接口的单一性。而胖接口存在明显的弊端，会导致实现的类型必须完全实现接口的所有方法、属性等；而某些时候，实现类型并非需要所有的接口定义，在设计上这是“浪费”，而且在实施上这会带来潜在的问题，对胖接口的修改将导致一连串的客户端程序需要修改，有时候这是一种灾难。
### 抽象类
面向对象中所有的对象都可以用类来描述，但是并不是所有的类都是用来描绘对象的，如果一个类中没有包含足够的信息来描述一个对象，这个类就是抽象类。抽象类往往用来表征我们对问题领域进行分析、设计中得出的抽象概念，是对一系列看上去不同，但是本质上相同的具体概念的抽象。

```
抽象类体现了数据抽象的思想，是实现多态的一种机制。它定义了一组抽象的方法，至于这组抽象方法的具体表现形式有派生类来实现。同时抽象类提供了继承的概念，它的出发点就是为了继承，否则它没有存在的任何意义。所以说定义的抽象类一定是用来继承的，同时在一个以抽象类为节点的继承关系等级链中，叶子节点一定是具体的实现类。
```
抽象类不能实例化，存在的意义就是被继承，其中的抽象方法只能由子类来具体实现。

抽象类
```
abstract class Instrument{
  public int i;
  public abstract void play();
  public String what(){
    return "good";
  }
}
```
抽象方法
```
abstract void f();
```
### 枚举
```
public enum Weekday{
  SUN,MON,TUS,WED,THU,FRI,SAT
 }
class Test{
public static void main(String[] args){
  Weekday sun=Weekday.SUN;
  system.out.println(sun);
 }
}
```
```
public enum Weekday {
    SUN(0),MON(1),TUS(2),WED(3),THU(4),FRI(5),SAT(6);

    private int value;

    private Weekday(int value){
        this.value = value;
    }

    public static Weekday getNextDay(Weekday nowDay){
        int nextDayValue = nowDay.value;

        if (++nextDayValue == 7){
            nextDayValue =0;
        }

        return getWeekdayByValue(nextDayValue);
    }

    public static Weekday getWeekdayByValue(int value) {
        for (Weekday c : Weekday.values()) {
            if (c.value == value) {
                return c;
            }
        }
        return null;
    }
}

class Test2{
    public static void main(String[] args) {
        System.out.println("nowday ====> " + Weekday.SAT);
        System.out.println("nowday int ====> " + Weekday.SAT.ordinal());
        System.out.println("nextday ====> " + Weekday.getNextDay(Weekday.SAT)); // 输出 SUN

        //输出：
        //nowday ====> SAT
        //nowday int ====> 6
        //nextday ====> SUN
    }
}
```

**常用方法和功能**
1. WeekDay.valueOf():它的作用是传来一个字符串，然后将它转变为对应的枚举变量。前提是你传的字符串和定义枚举变量的字符串一抹一样，区分大小写。如果你传了一个不存在的字符串，那么会抛出异常。
2. Weekday.values():这个方法会返回包括所有枚举变量的数组。在该例中，返回的就是包含了七个星期的Weekday[]
3. 枚举变量的toString（）：该方法直接返回枚举定义枚举变量的字符串，比如MON就返回【”MON”】。
4. 枚举变量的ordinal（）：默认请款下，枚举类会给所有的枚举变量一个默认的次序，该次序从0开始，类似于数组的下标。而.ordinal()方法就是获取这个次序（或者说下标）
5. 枚举变量的compareTo()：该方法用来比较两个枚举变量的”大小”，实际上比较的是两个枚举变量的次序，返回两个次序相减后的结果，如果为负数
6. 枚举类的name()：它和toString()方法的返回值一样
**枚举类的实现原理**
```
public enum Weekday {
    SUN,MON,TUS,WED,THU,FRI,SAT
}
```
编译后
![](https://img-blog.csdn.net/20170213142104385?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvcXFfMzE2NTU5NjU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
1. 枚举类继承了java.lang.Enum类！所以说，枚举类不能再继承其他类了，因为默认已经继承了Enum类并且，这个类是final的！所以它不能被继承！
2. 枚举变量：SUN,MON,TUS,WED,THU,FRI,SAT就是类WeekDay的对象。
### 内部类
**内部类作用**
1. 提供更好的封装，可以把内部类隐藏在外部类之内，不允许同一个包中其他类访问
2. 内部类成员可以直接访问外部类的私有数据，但是外部类不能访问内部类的实现细节如内部类的成员
3. 匿名内部类适合用于创建那些仅需要使用一次的类
4. 内部类比外部类多使用三个修饰符：private、protected、static
5. 非静态内部类不能拥有静态成员
内部类分为静态内部类和非静态内部类。用static修饰一个内部类，则它属于外部类本身，而不属于类的某个对象，使用static修饰的内部类称为类内部类，有的地方也称为静态内部类，静态内部类只能访问外部类的类成员，不能访问外部类的实例成员，（静态成员不能访问非静态成语）
![](https://upload-images.jianshu.io/upload_images/11282935-a602083f6be9da04?imageMogr2/auto-orient/strip%7CimageView2/2/w/425)
编译后：两个class文件：Outer.clas和Outer$Inner.class
学习参考[内部类](https://www.jianshu.com/p/7ec50a69ea89)
## 数组
### 定义数组
type[] arrayName;
### 数组初始化
**静态初始化数组**
arrayName=new Type[]{element1,element2,...}

或者

Type[] arrayName={e1,e2,..}
**动态初始化**
arrayName=new type[length];
执行动态初始化时，只需指定数组的长度，为每个数组元素分配内存空间，系统为数组元素初始化值。整数类型默认0，浮点型默认0.0，字符型：'\u0000',布尔型：false，引用：null
**foreach**
遍历数组可以只用foreach循环for（type a ： array）{}
[数组学习](https://www.jianshu.com/p/4c80a972aedb)

## 异常
java的异常机制主要依赖于try、catch、finally、throws、throw。
**异常处理机制**
try{}catch（）{}

finally一般用来处理资源的回收。


使用throws处理异常：当前方法不知道如何处理异常，可以throws异常。
[异常](https://www.jianshu.com/p/3304b0a94701)

## 重载和重写
### 重写（override）
子类继承父类，可以重写父类中方法。是指子类中的方法和父类中继承的方法有完全相同的返回值类型、方法名、参数个数和参数类型。这样就可以实现对父类方法的覆盖。
### 重载
重载是指在一个类中，多个方法的方法名相同，但是参数列表不同。参数列表不同指的是参数个数、参数类型或者参数的顺序不同。