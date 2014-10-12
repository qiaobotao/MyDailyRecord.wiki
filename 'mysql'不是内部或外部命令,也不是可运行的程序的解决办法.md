运行bat文件

@ECHO OFF
cd C:\Program Files\MySQL\MySQL Server 5.1\bin
:begin
mysql -uroot -p333 < D:\ynnyspace\数据文件\createdb.sql

@echo MySql数据库配置完成
pause
:end

 

时，报'mysql'不是内部或外部命令,也不是可运行的程序的错误。

解决方法：

原因是因为,我们没有在配置环境变量,


步骤如下:


我的电脑-右击->属性->高级->环境变量->在系统变量中的Path目录,找到你mysql的安装目录,

比我我的目录为:C:\Program Files\MySQL\MySQL Server 5.1\bin\指定到此目录即可.


配置完之后,即可运行