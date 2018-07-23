# IO流
根据方向：输入流和输出流。根据读取方式：字节流和字符流。字节流以Stream结尾，读取视频、声音、图片等二进制文件，字符流含有Reader和Writer，适合读取纯文本文件。字符流一次读取2个字节。
## 字节流
![](https://upload-images.jianshu.io/upload_images/7756923-d5d83510884e9f28.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

抽象类InputStream实现了接口Closeable，FileInputStream继承了InputStream类。

## FileInputStream
创建FileInputStream有2种构造方法：FileInputStream(File file)、FileInputStream(String name)
### 读取字节流
### read()方法，每次读取一个字节
read()方法每次读取一个字节，当无数据可读取时，会返回-1，注意汉字占2个字节缺点:频繁访问磁盘且效率低
```
int temp=0;
while((temp=fis.read())!=-1){
 System.out.println(temp);
}
```
###  read(byte[] b)
将数据读取至byte数组中，方法表示每次读取多个字节。方法返回int类型值，表示这次读取多少个字节，已经读到末尾，返回-1
```
byte[] bytes=new byte[1024];//每次读取1kb
int temp=0；
while((temp=fis.read(bytes))!=-1){
 System.out.println(temp);
}
```
### 关闭流
```
finally{
    try{
        if(fis!=null){
            fis.close();
        }
    }catch(Exception e){
        e.printStackTrace();
    }
}
```
## FileOutputStream
### 创建FileOutputStream
1.构造方法1，传入表示文件路径的字符串：public FileOutputStream(String name) 
2.public FileOutputStream(String name, boolean append)，apeend表示是否可以向文件中追加内容
3.构造方法3，传入File对象：public FileOutputStream(File file)
4.构造方法4：public FileOutputStream(File file, boolean append)
### 写入数据
```
String msg="Hello java";
//将字符串转换为byte数组
byte[] bytes=msg.getBytes();
fos.write(bytes);
//推荐最后为了保证数据完全写入硬盘，因此需要执行刷新操作
fos.flush();//强制写入
```
# 字符流

![](https://upload-images.jianshu.io/upload_images/7756923-d5aa405147147cb6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700)

## FileReader
### 创建FileReader
FileReader(File file)和FileReader(String fileName) 
```
FileReader fr=new FileReader(filepath);
```
### 读取
```
char[] chars=new char[512];//读取1kb
int temp=0;
while((temp=fr.read(chars))!=-1){
  System.out.println(new String(charts,0,temp));
}
```
## FileWriter 
### 创建FileWriter
构造函数同FileOutputStream
### 写入数据
void write(String str);//写入字符串。当执行完此方法后，字符数据还并没有写入到目的文件中去。此时字符数据会保存在缓冲区中,若想使数据保存到目的文件中去，则需要适应刷新缓冲的的方法flush();
# 缓冲流
```
BufferedReader br=new BufferedReader(new FileReader(filename));
String tem=null;
//调用readLine()读取一行数据流
while((tem=br.readLine())!=null){
 System.out.println(tem);
}
br.close();


BufferedWriter bw=new BufferedWriter(new FileWriter(filename));
String str="test";
bw.write(str);
bw.newLine();//写入行分隔符
bw.flush();
//关闭流
bw.close();
```
# 转换流
```
FileInputStream fis=new FileInputStream(filePath);
InputStreamReader isr=new InputStreamReader(fis);
BufferedReader br=new BufferedReader(isr);
Strint temp=null;
//调用readLine()读取一行数据流
while((temp=br.readLine())!=null){
    System.out.println(temp)
}

//关闭流
br.close();//只用关闭最外层的包装流
```
# 序列化
```
//创建对象,这里的对象需要序列化（序列化：在Java中使我们的类实现Serilizable）
User user=new User();
ObjectOutputStream oos=new ObjectOutputStream(new FileOutputStream(filepath));
ooa.writeObject(oos);
oos.flush();
oos.close();

//反序列
ObjectInputStream ois=new ObjectInputStream(new FileInputSteam(filepath));
ois.readObject();
ois.close();
```
# File
1. file和流无关，不能通过完成读写操作
2. file是文件和目录路径名的抽象变现形式
3.File构造方法：
4.File(Sting pathname);
5.File(URI uri );

其他方法：
1.File.exists();//判断文件或目录是否存在

2.File.mkdir()//创建目录

3.File.createnewFile()//创建文件

4.File.canExecute()// 测试应用程序是否可以执行此抽象路径名表示的文件。

5.File.canRead()// 测试应用程序是否可以读取此抽象路径名表示的文件。

6.File.canWrite()·试应用程序是否可以修改此抽象路径名表示的文件。

7.File.delete()// 删除此抽象路径名表示的文件或目录。

8.File.getAbsoluteFile()// 返回此抽象路径名的绝对路径名形式。

9.File.getAbsolutePath()// 返回此抽象路径名的绝对路径名字符串。

10.File.getName()// 返回由此抽象路径名表示的文件或目录的名称。

11.File. getParent()返回此抽象路径名父目录的路径名字符串；如果此路径名没有指定父目录，则返回 null。

13.File.isDirectory()测试此抽象路径名表示的文件是否是一个目录。

14.File.isFile() 测试此抽象路径名表示的文件是否是一个标准文件。

15.File.listFiles()返回一个抽象路径名数组，这些路径名表示此抽象路径名表示的目录中的文件。

参考：https://www.jianshu.com/p/cf0e0e79ccef

进一步学习：https://www.cnblogs.com/ygj0930/p/5827509.html

# 案例
## 字节流
### FileInputStream&FileOutputStream
```
public class FileStream {
    public static void main(String[] args) throws Exception {
        FileInputStream in = new FileInputStream("from.txt");

        //准备缓冲字节数组，大小为1024个字节
        byte[] buf = new byte[1024];

        //开始时间
        long start = System.currentTimeMillis();

        //in读取字节，将读取的字节保存到buf中。len为in向buf中保存的字节数
        int len = in.read(buf);

        //读取完成之后，释放资源
        in.close();

        //通过buf打印结果
        System.out.println(new String(buf, 0, len));

        FileOutputStream out = new FileOutputStream("to.txt");

        //将buf中的字节数组写入到to.txt中
        out.write(buf, 0, len);

        //释放资源
        out.close();

        //结束时间
        long end = System.currentTimeMillis();

        //打印运行时间
        System.out.println("运行时间为："+(end - start));
    }
}
```
```

        FileInputStream fis=new FileInputStream("E:\\读取文件.txt");
        byte[]bytes=new byte[1024];
        int data;
        while((data=fis.read(bytes))!=-1)
        {
            String str=new String(bytes,0,data);
            System.out.println(str);
        }
        fis.close();
    }
```

```
FileOutputStream fos=new FileOutputStream("E:\\1.txt");
        String word="高考是人生的分水岭";
        byte[] bytes = word.getBytes();
        fos.write(bytes);
        fos.close();
        System.out.println("写入成功!");        
    }
}
```
### BufferedInputStream&BufferedOutputStream
```
public class BufferedStream {
    public static void main(String[] args) throws Exception {
        BufferedInputStream in = new BufferedInputStream(
                new FileInputStream("from.txt"));

        //字节数组
        byte[] buf = new byte[1024];

        //开始时间
        long start = System.currentTimeMillis();

        //len为已读取的字节数
        int len = in.read(buf);

        //读取完成后，释放资源
        in.close();

        //打印读取的数据
        System.out.println(new String(buf, 0, len));

        BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream("to.txt"));

        //写入数据到to.txt
        out.write(buf, 0, len);

        //写入完成后，释放资源
        out.close();

        //结束时间
        long end = System.currentTimeMillis();

        //打印运行时间
        System.out.println("运行时间为："+(end - start));
    }
}
```
## 字符流
### FileReader&FileWriter
```
public class FileReaderAndWriter {
    public static void main(String[] args) throws IOException {
        FileReader reader = new FileReader("from.txt");

        //1024大小的字符数组
        char[] buf = new char[1024];

        //reader读取字符，将读取的字符存入buf中。len为读取的字符数。
        int len = reader.read(buf);

        //读取完毕后。释放资源
        reader.close();

        //打印读取的信息
        String str = new String(buf, 0, len);
        System.out.println();

        FileWriter writer = new FileWriter("to.txt");

        //将读取的信息写入to.txt
        writer.write(str);

        //写入完成后，释放资源
        writer.close();
    }
}
```
### BufferedReader&BufferedWriter

```
public class BufferedReaderAndWriter {
    public static void main(String[] args) throws Exception{
        BufferedReader test = new BufferedReader(new FileReader("from.txt"));

        //BufferedReader中有一个readLine方法，返回一行字符串。循环打印
        String line = null;
        while ((line=test.readLine())!=null) {
            System.out.println(line);
        }

        BufferedReader reader = new BufferedReader(new FileReader("from.txt"));

        char[] buf = new char[1024];

        //len为写入到buf的字符数
        int len = reader.read(buf);

        //读取完成了，释放资源
        reader.close();

        //通过buf字符获取字符串
        String str = new String(buf, 0, len);

        BufferedWriter writer = new BufferedWriter(new FileWriter("to.txt"));

        //写入数据到to.txt
        writer.write(str);

        //写入完成后，释放资源
        writer.close();
    }
}
```