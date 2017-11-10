## 本篇笔记用于学习多线程
1. 理解:简单输出栗子
 
        import java.util.*;
        public class Main
        {
	    public static void main(String[] args)
	    {
		    System.out.println("这里是main()方法");
		    XThread xthread=new XThread();
		    //通过覆盖父类Thread中run()方法添加线程
		    xthread.start();
		    Thread ythread=new Thread(new ImpRunnable());
		    //构造方法二:通过为Thread类型中target赋值添加线程
		    ythread.start();
	    }
        }
        class XThread extends Thread
        {
	    public void run()
	    {
		    System.out.println("这是第二条线程");
	    }
        }
        class ImpRunnable implements Runnable{
	    public void run(){
		    System.out.println("这是第三条线程");
	    }
        }
  
java平台的线程控制被封装在Thread类型里。
第一条线程是主线程
第二条线程，子类XThread通过继承Thread并覆盖其方法，创建出新线程。当子类实例调用start()方法时，自定义的新线程被启动。
第三条线程，Thread类型中决定start()运行哪条线程的是其成员属性target,实现接口Runnable.它通过构造方法直接传递引用。因此此处Thread对象参数为Runnable实例，且在其run方法添加新线程

2. 当然，也可以给线程起名字


        public class Main
        {
	    public static void main(String[] args)
	    {
		    XThread xthread=new XThread("第一副线程");
		    
		    xthread.start();
			
			Runnable ImpRunnable=new Runnable(){
				public void run(){
					new PrintCurrentName().printCurrentName();
				}
			};//此处创建了匿名类，实现接口
		    Thread ythread=new Thread(ImpRunnable,"第二副线程");
            
		    ythread.start();
			System.out.println("这里是main()方法\n线程"+Thread.currentThread().getName());
			//各个线程之间互不影响
			
	    }
        }
        class XThread extends Thread
        {
		public XThread(){super();}//调用父类相应的构造方法
		public XThread(String name){
			super(name);
		}
	    public void run()
	    {
		    System.out.println("当前线程名称为:"+this.getName());
	    }
        }
	
        class PrintCurrentName{
		public void printCurrentName(){
		 System.out.println("当前线程名称为:"+Thread.currentThread().getName());
			//Thread类的静态方法currentThread()返回“执行当前代码的线程的引用”
         }
	 }

### Thread 类构造方法参数可以为(String name)或者(Runnable ImpRunnable,String name)

3.让当前线程(Thread.currentThread())挂起

    public class Main {
	    public static void main(String[] args){
			Runnable runn=new Runnable(){
				public void run(){
					new Multiplication().giveMulti();
				}
			};
			Thread xTh=new Thread (runn,"乘数运算线程");
			xTh.start();
		    
	    } 
    }
	class Multiplication{
		public void giveMulti(){
		int a = (int) (10 * Math.random());	// 生成一个0～100的随机数
		int b = (int) (10 * Math.random());	// 生成另一个0～100的随机数
		System.out.println("请在3秒钟内计算出下面两个整数的乘积：" + a + "x" + b);
		// 输出两个随机数
		try {
			Thread.sleep(3000);					// （1）让线程挂起3秒钟
			} catch (InterruptedException e) {		// sleep()方法可能抛出InterruptedException异常
			System.out.println("对不起，程序运行出错，错误信息为：" + e.getMessage());
			return;								// 程序出错，不再向下执行
		}
			System.out.println(a + "x" + b + "的运算结果是" + a*b);
		
	}}

4.多线程的管理，通过synchronized修饰符控制

    public class Main
    {
	    public static void main(String[] args)
	    {
	    	Toilet t=new Toilet("Man's Toilet");
	    	XThread x=new XThread("David",2,t);  //每个人拥有一条线程
	    	XThread y=new XThread("Alex",2,t);
		    x.start();
		    y.start();
	    }
    }
    class Toilet{
	    private String name;
	    public Toilet(String x){name=x;}
	    public String getName(){
	     	return name;
	    }
	    public synchronized void useToilet(int i){  //synchronized同步，用以控制方法一次仅允许一个线程进入
	     	System.out.println(Thread.currentThread().getName()+"开始使用"+getName());
	    	int time=i*1000;
	    	try{

	    		Thread.sleep(time);
		    }catch(InterruptedException In){
		    	System.out.println("不小心掉坑里了");
	    	}
	    	System.out.println(Thread.currentThread().getName()+"使用完毕");
	    }  
    }
    class XThread extends Thread{
	    int minutes;
	    Toilet toilet;
	    public XThread(String name,int minutes,Toilet t){
	    	super(name);
	    	this.minutes=minutes;
	    	this.toilet=t;
	    }
	    public void run()
	    {
	    	System.out.println(Thread.currentThread().getName()+"申请使用"+toilet.getName());
	    	toilet.useToilet(minutes);
	    }
     }

5.下面是wait()方法和notify()方法的使用，常可用来处理某些条件下的线程挂起


    public class Main
    {
	    public static void main(String[] args)
	    {
		    UseWait waitRef=new UseWait();
		    WaitThread w=new WaitThread(waitRef,"A——等待线程");
		    NotifyThread n=new NotifyThread(waitRef,"B——唤醒线程");
		    w.start();
		    n.start();
	    }
    }
    class UseWait{}
    class WaitThread extends Thread{
	    private UseWait waitRef;
	    public WaitThread(UseWait waitRef,String name){
		    super(name);
		    this.waitRef=waitRef;
	    }
	    public void run(){
		    try{
			    System.out.println(getName()+"即将等待……");
			    synchronized(waitRef){
			    	waitRef.wait();
			    }
		    }
		    catch(InterruptedException e){}
		    System.out.println(getName()+"已经被唤醒");
	     }
    }

    class NotifyThread extends Thread{
	    private UseWait notifyRef;
	    public NotifyThread(UseWait notifyRef,String name){
	    	super(name);
		    this.notifyRef=notifyRef;
	    }
	
		public void run(){
		    try{
			    System.out.println(getName()+"即将sleep一秒");
			    Thread.sleep(1000);
			    System.out.println(getName()+"sleep完毕");
		    }
		    catch(InterruptedException e){}
		    System.out.println(getName()+"即将唤醒");
		    synchronized(notifyRef){
			    notifyRef.notify();
		    }
		    System.out.println(getName()+"唤醒完毕");
	    }
    }

