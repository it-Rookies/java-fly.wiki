# 序列化和反序列化
序列化：将堆内存中的java对象转换为字节序列，使其持久化存储（磁盘）或网络传输。

反序列化：将字节序列恢复为java对象。
**为什么需要序列化和反序列化**
1. 永久保存对象，保存对象字节序列到本地磁盘
2. 通过序列化以字节流的形式是对象在网络中进行传递和接收
3. 通过序列化在进程间传递对象
##实现 Serializable 接口
实现序列化，必须实现Serializable接口
```
public class Person implements Serializable {

    private static final long serialVersionUID = 987884045085285050L;

    private static String des = "序列化";
    private int age;
    private String name;
    private transient Double height =12.21;
}

```
## 使用 ObjectOutputStream ObjectInputStream 存储读取Java对象
```
public static void main(String[] args){
  Person person=new Person();
  person.setAge(12);
  person.setHeight(122.00);
  person.setName("xiaoming");
  ObjectOutputStream outputstream=new ObjectOutputStream(new FileOutputStream("1.txt"));
  outputstream.writeObject(person);

 ObjectInputStream inputstream=new ObjectIntputStream(new FileOutputStream("1.txt"));
 Person person=(Person)inputstream.readObject();

}
```
## transient
transient修饰的变量不会被序列化，但是transient对实现了Externalizable的对象无效。

java类中static修饰的字段不会被序列化，但是进行反序列化时，仍然可以取出该对象的值，该数据并不是从序列化二进制数据中所得，而是从 JVM 中得到。
## serialVersionUID
如果Java 对象中没有指定 serialVersionUID 的值，则该值会自动根据对象中的属性计算赋值，即属性改变后 serialVersionUID 也会改变。
这样就可能导致序列化版本不一致问题：在完成序列化操作后，生成初始 serialVersionUID，.class 和 序列化二进制数据均可计算出该相同的serialVersionUID 。
由于项目的升级或修改，可能我们会对序列化对象进行修改，比如增加某个字段，.class文件改变。那么我们在进行反序列化时根据.class 计算得到的时 new serialVersionUID,而根据序列化生成的二进制数据得到的是 初始 serialVersionUID，不一致，就会报错。

解决：为每个序列化的对象手动指定serialVersionUID
## 实现序列化条件
只有实现了Serializable或Externalizable接口的类的对象才能被序列化，否则抛出异常！

Externalizable继承了Serializable，该接口中定义了两个抽象方法：writeExternal()与readExternal()。当使用Externalizable接口来进行序列化与反序列化的时候需要开发人员重写writeExternal()与readExternal()方法。如果没有在这两个方法中定义序列化实现细节，输出的内容为空，反序列化出来的对象中的属性将会是默认值。还有一点值得注意：在使用Externalizable进行序列化的时候，在读取对象时，会调用被序列化类的无参构造器去创建一个新的对象，然后再将被保存对象的字段的值分别填充到新对象中。所以，实现Externalizable接口的类必须要提供一个public的无参的构造器，如果没有无参数的构造函数，在运行时会抛出异常：java.io.InvalidClassException。

