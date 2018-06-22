# spring-ContextRefreshedEvent事件监听器
 注意這個事件是spring容器初始化完成后，zhixing
在Spring中可以通过ApplicationListener来实现相关的功能，加载完成后触发contextrefreshedevent事件（上下文件刷新事件）
有时候我们在spring容器启动完成后，我们需要做一些处理动作，这个时候怎么做呢？
spring提供了事件监听器的处理机制。
spring提供了内置的几类的事件：
ContextClosedEvent   、ContextRefreshedEvent  、ContextStartedEvent  、ContextStoppedEvent   、RequestHandleEvent
在spring容器启动完成后会触发ContextRefreshedEvent事件。
我们可以创建一个ContextRefreshedEvent事件监听器。

public class DataSourceInitListener  implements ApplicationListener<ContextRefreshedEvent> {
     
    protected static final Logger LOGGER = LoggerFactory.getLogger(DataSourceInitListener.class);
     
    @SuppressWarnings("unchecked")
    @Override
    public void onApplicationEvent(ContextRefreshedEvent ev) {
        //防止重复执行。
        if(ev.getApplicationContext().getParent() == null){
         
             
        }
    }
 
}
# AtomicBoolean介绍与使用
java.lang.Object      
extended by 

java.util.concurrent.atomic.AtomicBoolean
继承自Object。

介绍：

在这个Boolean值的变化的时候不允许在之间插入，保持操作的原子性

方法和举例：compareAndSet(boolean expect, boolean update)

这个方法主要两个作用
1. 比较AtomicBoolean和expect的值，如果一致，执行方法内的语句。其实就是一个if语句  
     
2. 把AtomicBoolean的值设成update 
        
比较最要的是这两件事是一气呵成的，这连个动作之间不会被打断，任何内部或者外部的语句都不可能在两个动作之间运行。为多线程的控制提供了解决的方案。

