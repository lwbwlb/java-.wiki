1.创建文件(夹)

    import java.io.File;								// 引入使用的类
    import java.io.IOException;

    public class Main {
	  public static void main(String [] Args){
		String path=File.separator + "storage" + File.
			separator + "emulated"+File.separator + "0" + File.
			separator + "JAVA";
		File directory=new File(path);
		if(directory.exists()&&directory.isDirectory()){System.out.println("文件夹已存在");}
		else{
			boolean b1=directory.mkdirs();  //创建一层或多层文件夹
			if(b1)System.out.println("文件夹创建成功");
		}
		String fileName="selfDefinedFile.txt";
		File file=new File(directory,fileName);
		if(file.exists()&&file.isFile()){
			boolean b2= file.delete();
			if(b2)System.out.println("删除原文件");
		}
		try{
			file.createNewFile();
			System.out.println("新文件创建完毕");
		}catch(IOException i){
			System.out.println("创建文件异常:"+i.getMessage());
		}
		System.out.println("Path:"+directory.getPath());//得到文件夹(文件)路径
		File[] files=directory.listFiles();//列出文件夹中所有文件
		System.out.println("文件名分别为:");
		for(File f:files)System.out.println(f.getName());//得到文件名

	}
    }