1.equals()方法和hashCode()方法
——制造两个对象相等的场景

    import java.util.*;
    public class Main
    {
	    public static void main(String[] args)
	    {
        Student st1=new Student("张三", 55);
		Student st2=new Student("李四", 55);
		Student st3=new Student("张三", 55);
		System.out.println("st1与st2相等:" + st1.equals(st2));
		System.out.println("st1与st3相等:" + st1.equals(st3));
		System.out.println("三个学生的hashCode:" + st1.hashCode() + "\t" + st2.hashCode() + "\t" + st3.hashCode());
	    }
		}

    class Student
	{								// 类名
	private String name;							// 姓名
	private int number;								// 编号
	public Student(String name, int number)
	{		// 构造方法
		this.name = name;
		this.number = number;
	}
	public String getName()
	{
		return name;
	}

	public int getNumber()
	{
		return number;
	}
	// 此处省略对于属性name和number的get 和 set方法

	public boolean equals(Object objStu)
	{		// 覆盖Object类的equals()
		// 方法
		if (!(objStu instanceof Student))
		{	// 首先判断对方是不是Student
			// 类的对象
			return false;						// 不是则直接判定两个对象不等
		}
		Student other = (Student) objStu;		// 强制类型转换为Student
		// 比较两者的name属性和number属性是否都相等，是则返回true，否则返回false
		return (name.equals(other.name)) && (number == other.number);
	}
	public int hashCode()
	{
		final int prime = 31;					// 使用素数生成其hashCode
		int result = 1;
		result = prime * result + ((name == null) ? 0 : name.hashCode());
		result = prime * result + number;
		return result;
	}
	}

### 下面学习集合框架类，用以制造 引用 的集合
2.把一切类型引用装进集合——通过ArrayList学习接口List

    import java.util.List;
    import java.util.ArrayList;//使用LinkedList也可以实现List接口
    public class Main
	{ 
	public static void main(String[] args)
	{
		String st1=""+123;
		String st2="abc";
		String st3="xyz";
		List list=new ArrayList();
		list.add(st1);
		list.add(st3);printList(list);
		list.add(1,st2);printList(list);//插入，int 值不能超出边界
		list.remove(0);printList(list);//删除，int 值不能超出边界
		list.set(0,st1);printList(list);//更改，int 值不能超出边界
		class X{public String toString(){return " WeAreInX";}}
		X x=new X();
		list.add(x);printList(list);
	}
	public static void printList(List list){
		int size=list.size();
		System.out.println("List长度为:"+size);
		for (int i=0;i<size;i++){
			System.out.print(list.get(i)+" ");
		}
		System.out.println();
	}

    }

3.数学集合的写实——通过HashSet使用Set接口

    import java.util.Set;//Set类中元素不重复，无序
    import java.util.HashSet;
    public class Main
    { 
	public static void main(String[] args)
	{
		String st1=""+123;
		String st2="abc";
		String st3="xyz";
		String st4="xyz";
		Set set=new HashSet();
		set.add(st1);
		set.add(st2);printSet(set);
		boolean b=set.add(st3);//String类型覆盖了Object类中的对应方法，若可以加入则返回true
		System.out.println("加入xyz结果为:"+b);printSet(set);
		boolean b2=set.add(st3);
		System.out.println("再次加入xyz结果为:"+b2);printSet(set);
		boolean b3=set.remove(st3);//若存在并减去则返回true
		System.out.println("减去xyz结果为:"+b3);printSet(set);
		boolean b4=set.contains(st4);//若存在则返回true
		System.out.println("判断是否含有xyz结果为:"+b4);printSet(set);
		class X{public String toString(){return " WeAreInX";}}
		X x=new X();
		set.add(x);printSet(set);
	    }
	    public static void printSet(Set set){
		int size=set.size();
		Object[] elements=set.toArray();//转化为数组而后遍历
		System.out.println("set长度为:"+size);
		for (int i=0;i<size;i++){
			System.out.print(elements[i]+" ");
		 }
		System.out.println();
	    }

    }

4.无需进行强制转换——练习泛型的使用，将引用类型作为参数传递



    import java.util.*;
    public class Main
    {   
	public static class X{static  Random R=new Random(10);int x=R.nextInt(100);}
	public static void main(String[] args)
	{	
		List<X> list=new ArrayList<X>(); //只接受类型为X的引用
		list.add(new X());
		list.add(new X());printList(list);
		//! String s="abc";  list.add(s);
	}
	public static void printList(List<X> list){//只接受类型为X的引用
		int size=list.size();
		System.out.println("List长度为:"+size);
		for (int i=0;i<size;i++){
			int x=(list.get(i)).x; //无需进行类型转换可直接调用相应对象
			System.out.print(x+" \t");
		}
		System.out.println();
	}
    }

5.找出含有同值的对象——通过HashMap学习使用Map接口
	
	import java.util.*;
    public class Main
    {
	    public static void main(String[] args)
	    {
        Student st1=new Student("张三", 55);
		Student st2=new Student("李四", 55);
		Map<String,Student> Students=new HashMap<String,Student>();//<键,值>
		Students.put(st1.getName(),st1);
		Students.put(st2.getName(),st2);
		Student st3=Students.get("张三");
		System.out.println("姓名为"+st3.getName()+";成绩为"+st3.getNumber());
		}
	static class Student{								// 类名
		private String name;							// 姓名
		private int number;								// 编号
		public Student(String name, int number){		// 构造方法
			this.name = name;
			this.number = number;
		}
		public String getName(){
			return name;
		}
		public int getNumber(){
			return number;
		}
	}
	}

    