## opencv安装分为两种方式
### 1.利用Anaconda安装或者pip安装
在安装Anaconda安装时，会提示是否将Anaconda和其中自带的python放到环境变量中，选择后，可以在cmd环境下检验，如下图

![python版本](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228130328.png)

![conda版本](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228141843.png)

如果这样安装，指定的Python版本及一些第三方lib包就是Anaconda统一管理，安装后放在其安装包下的Lib\site-packages下。
执行如下指令安装opencv及拓展包

`pip install opencv-python`  
`pip install opencv-contrib-python`

或者利用Anaconda可视化安装，这里可以自己创建一个虚拟环境，在引用的时候直接引用自己需要到的lib包，也可以直接安装到系统环境中，这里叫base（root），但是在引用的时候可能会把没有用到的lib一起引用到项目的环境中。

![Anaconda安装界面](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228145909.jpg)

安装opencv后，如果在调用的时候一切顺利还好，如果报如下错误，则需要下载depends.exe 这个软件，

![错误样例](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228145702.png)

打开这个软件选择Anaconda\Lib\site-packages\cv2\cv2.cp37-win_amd64.pyd,来查看缺少那些DLL文件，然后下载相应的文件，放到Anaconda\Lib\site-packages\cv2\文件夹下即可

![查看缺少DLL文件](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228145738.png)
