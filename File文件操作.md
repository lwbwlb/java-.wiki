1.创建文件(夹)

    import java.io.File;								// 引入使用的类
    import java.io.IOException;

    public class Main {
	public static void main(String [] Args){
		String path=File.separator + "storage" + File.
			separator + "emulated"+File.separator + "0" + File.
			separator + "JAVA";
		
		
		File directory=new File(path);
		if(directory.exists()&&directory.isDirectory()){
			System.out.println("文件夹已存在");
		}
		else{
			boolean b1=directory.mkdirs();  //创建一层或多层文件夹
			if(b1)System.out.println("文件夹创建成功");
		}
		
		String fileName="selfDefinedFile.txt";
		
		File file=new File(directory,fileName);
		if(file.exists()&&file.isFile()){
			boolean b2= file.delete();
			if(b2)System.out.println("删除原文件");
			else return;
		}
		try{
			file.createNewFile();
			System.out.println("新文件创建完毕");
		}catch(IOException i){
			System.out.println("创建文件异常:"+i.getMessage());
			return;
		}
		System.out.println("Files Path:"+directory.getPath());//得到文件夹(文件)路径
		
		File[] files=directory.listFiles();//列出文件夹中所有文件
		System.out.println("文件名分别为:");
		for(File f:files)System.out.println(f.getName());//得到文件名
		
		reName(file.getPath(),"新文件.txt");
		files=directory.listFiles();//必须更新目录
		for(File f:files)System.out.println(f.getName());	
		
	}
	public static void reName(String filePath,String newName){//重命名
		File file=new File(filePath);
		if(!file.exists()){
			System.out.println("请输入正确文件路径");
			return;
		}
		if(!file.isFile()){
			System.out.println("请确认文件");
			return;
		}
		//判断文件全路径
		File newFile=new File(file.getParentFile(),newName);
		if(newFile.exists()){
			System.out.println("文件名已存在");
			return;
		}
		if(file.renameTo(newFile)){
			System.out.println("文件名更改完毕");
		}
		else{
			System.out.println("文件名更改失败");
		}
	  }
    }

2.写入和读出文件

    import java.io.*;
    public class Main
    {
    public static void main(String[] args)
    {
		String path=File.separator + "storage" + File.
			separator + "emulated"+File.separator + "0" + File.
			separator + "JAVA"+File.separator + "WriteIn.txt";
		File file=new File(path);
		if(file.exists()&&file.isFile()){
			System.out.println("文件已存在");
		}
		else{
			try{
				file.createNewFile();
				System.out.println("新建文件成功");
			}catch(IOException i){
				System.out.println("新建文件出错"+i.getMessage());
				return;
			}
		}    //创建文件完毕
		//writeOut(file);
		//readIn(file);
		//readAndWrite(file);
                // streamWrite(file,str);
		   streamRead(file);
		  

	}
        public static void writeOut(File file){
		try{
		    PrintWriter pW=new PrintWriter(file);
			pW.write("双11\ttmtmtm\n双11\tjdjdjd");
			System.out.println("信息写入成功");
			pW.close();//文件及时关闭
		}catch(FileNotFoundException f){
			System.out.println("文件未找到"+f.getMessage());
			return;
		}  //文件写入完毕
	}
	public static void readIn(File file){
		System.out.println("下面开始读取数据:");
		try{
			FileReader fR=new FileReader(file);
			BufferedReader bR=new BufferedReader(fR);
			String str=null;
			while((str=bR.readLine())!=null){
				System.out.println(str);
			}
			bR.close();
			fR.close();		//文件及时关闭
		}catch(FileNotFoundException f){
			System.out.println("文件未找到"+f.getMessage());
			return;
		}catch(IOException i){
			System.out.println("读取错误");
			i.printStackTrace();
			return;
		}}//文件读取完毕
	 public static void readAndWrite(File file){
		InputStreamReader In=new InputStreamReader(System.in);
		BufferedReader bR=new  BufferedReader(In);

		System.out.println("请输入写入文件的内容，以end结束");

		String str=null;
		String end="end";
		try{
			PrintWriter pW=new PrintWriter(file);

			while((str=bR.readLine())!=null){
				if(str.equalsIgnoreCase(end)) break;  //敲黑板:是break而非return.
				else {pW.write(str);System.out.println();}
			}
			bR.close();
			In.close();
			pW.close();
			System.out.println("文件写入完毕");
		}catch(FileNotFoundException f){
			System.out.println("文件未找到"+f.getMessage());return;
		}catch(IOException i){
			i.printStackTrace();return;
		}
	}
         	
    }

3.直接使用输入输出流(接续2.)

           //利用FileOutputStream写入文件
           
	   public static void streamWrite(File file,String str){
		   byte[] strByte=str.getBytes();
		   try{
		       FileOutputStream fOS=new FileOutputStream(file);
			   fOS.write(strByte);
			   fOS.close();
			   System.out.println("文件已写入");
		   }catch(IOException i){
			   i.printStackTrace();return;
		   }
	   }
	   //利用FileInputStream读取文件
	   public static void streamRead(File file){
		  byte[] strByte=new byte[1024];  
		  StringBuffer strB=new StringBuffer();
		  int len;
		  try{	  
		      FileInputStream fIS=new FileInputStream(file);
			  while((len=fIS.read(strByte))!=-1){  //len值记录数组长度，结束时返回-1
				  String s=new String(strByte,0,len);
			      strB.append(s);		  
			  }
			  String str=strB.toString();
			  System.out.println("文件中内容为:\n"+str);
			  
		  }catch(FileNotFoundException f){
			  f.printStackTrace();return;
		  }catch(IOException i){
			  i.printStackTrace();return;
		  }
	   }
           //复制源文件中的内容至目标文件
           public static void copyFile(File sourceFile,File targetFile){
		byte[] strByte=new byte[1024];
		int len;
		try{
			FileInputStream fIS=new FileInputStream(sourceFile);
			FileOutputStream fOS=new FileOutputStream(targetFile);
			while((len=fIS.read(strByte))!=-1){
				fOS.write(strByte);
			}
			fIS.close();
			fOS.close();
			System.out.println("文件写入完毕");
		}catch(IOException i){
			i.printStackTrace();return;
		}
	    }