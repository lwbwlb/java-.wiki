# 此程序用于练习异常的使用

    import java.util.*;

    public class Main
    {
	    public static void main(String [] args) throws IntTooSmallException{
		    Scanner input=new Scanner(System.in);
		    int i=input.nextInt();
		    System.out.println("即将登记成绩值："+i);
		    try{new SetGrades(i);}                    //try语句为可能出现异常的代码
		    catch(IntTooBigException big){                 //catch语句用于处理匹配了类型的异常，多个catch语句按顺序执行
			    System.out.println("捕捉到异常:\n"+big.getMessage()+"\n异常处理:将赋予最大值100");
			    try{new SetGrades(100);}catch(IntTooBigException bigg){}
		    }finally{System.out.println("这儿是finally语句");}                 //finally语句是肯定会被执行的语句
	    }
    }
    class SetGrades{
	    public SetGrades(int i)throws IntTooSmallException,IntTooBigException{
		    System.out.println("开始登记成绩...");
		    new Grades().setGrades(i);
		System.out.println("学生成绩登记完毕");
	}
    }
    class Grades{
	    private int grades;
	    public void setGrades(int grades)throws IntTooSmallException,IntTooBigException{
		    if(grades<0){
			    IntTooSmallException ex=new IntTooSmallException("错误，输入的值小于零： "+grades);
			    throw ex;
		    }
		    if(grades>100){
			    IntTooBigException big=new IntTooBigException("错误，输入的值大于100: "+grades);
			    throw big;
		    }
		    this.grades=grades;
		    System.out.println("当前学生成绩为："+grades);
	    }
    }
    class IntTooSmallException extends Exception{        //自定义异常类型,用异常类名表示错误性质。多调用父类构造方法
	    public IntTooSmallException(String Message){
		    super(Message);
	    }
    }
    class IntTooBigException extends Exception{
	    public IntTooBigException(String Message){
		    super(Message);
	    }
    }