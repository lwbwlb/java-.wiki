1.
2.接口List学习

    import java.util.List;
    import java.util.*;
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
