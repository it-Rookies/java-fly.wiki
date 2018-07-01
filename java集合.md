# java集合
java集合大致分为4大类：Set、List、Queue、Map

java集合类主要有两个接口派生：Collection和Map
![](https://img-blog.csdn.net/20160909083620956?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

![](https://img-blog.csdn.net/20160909083646398?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)
## 使用Lambda表达式遍历集合
java8为Iterable接口新增了一个forEach（Consumer action）默认方法，该方法所需参数的类型是一个函数式接口。当程序调用Iterable的forEach（Consumers action）遍历集合元素时，程序会将集合元素传给Consumer的accept（T t）方法。
```
 public class CollectionEach{
  public static void main(String[] args){
    Collection book=new HashSet();
    book.add("集合测试1");
    book.add("集合测试2");
    book.forEach(obj->System.out.println("迭代集合元素："+obj));
 }
}
```
## 使用foreach遍历集合元素
```
for(Object obj:books){
  String book=(String)obj
}
```
## 使用java8新建的Predicate操作集合
java8为Collection集合新增了一个removeIf（Predicate fileter）方法，该方法将会批量删除符合filter条件的所有元素。该方法需要一个Predicate（谓词）对象作为参数，也是一个函数式接口。
```
books.removeIf(ele->((String)ele.length()<10);
```
# Set集合
## HashSet类
1.不能保证元素的排列顺序
2.不是同步的
3.集合元素可以null
注意：如果需要把某个类的对象保存到HashSet集合中，重写这个类的equals（）方法和hashCode（）方法时，应该尽量保证两个对象通过equals（）方法返回true时，他们的hashCode（）返回值也是相等的。
## LinkedHashSet
HashSet还有一个子类LinkedHashSet，它也是根据元素的hashCode来决定元素的存储位置，但是它同时使用链表来维护元素的次序。依然不允许集合元素相同。
## TreeSet
TreeSet是SortedSet即可的实现类。可以确保集合元素处于排序状态，与HashSet集合相比，提供了额外的方法。
1.Comparator comparator():如果TreeSet采用了定制排序，则该方法返回定制排序所使用的Comparator；如果采用自然排序返回null。
2.Object first（）返回集合第一个元素
3.Object last（）返回集合最后一个元素
其他略
### TreeSet的排序规则
1.自然排序：TreeSet调用集合元素的compareTo（Object obj）来比较元素之间的大小，然后将集合元素按升序排列。如果试图把一个类添加到TreeSet，则该对象的类必须实现Comparable接口。
2.定制排序：如果要实现定制排序，需要在创建TreeSet对象的时候，提供一个Comparator对象与改TreeSet集合关联。Comparator是一个函数式接口
```
TreeSet ts= new TreeSet((o1,o2)->{
  M m1=(M)o1;
  M m2=(M)o2;
  return m1.age>m2.age?-1:0;
});
```
# List集合
ArrayList和Vector：都是基于数组实现。
# Queue集合
1. void add (Object obj)元素加入队尾
2.Object element（）获取队头元，不删除
3. boolean offer（Object e）元素加入队列尾部
4. Object peek（）获取队列头部元素，不删除元素
5. Object poll（）获取队头元素并删除元素
6.Object remove（）获取队头元素并删除元素
Queue接口有一个PriorityQueue实现类，Queue有一个Deque接口，它是一个双端队列，提供ArrayD额却和LinkedList两个实现类。
## PriorityQueue
它是一个比较标准的队列实现类，保存的元素顺序是按照大小进行重新排序。自然排序和定制排序。
## Deque和ArrayDeque实现类
ArrayDeque也可以当做栈来使用
## LinkedList实现类
LinkedList是List接口的实现类，同时实现了Deque。内部是以链表形式来保存集合元素。
# Map
HashMap、Hashtable、LinkedHashMap（双向链表维护key-Value对次序）、TreeMap（实现SortedMap）、IdentityHashMap