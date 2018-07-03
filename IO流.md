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

```