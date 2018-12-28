## opencv安装分为两种方式
### 1.利用Anaconda安装或者pip安装
在安装Anaconda安装时，会提示是否将Anaconda和其中自带的python放到环境变量中，选择后，可以在cmd环境下检验，如下图

![python版本](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228130328.png)

![conda版本](https://github.com/qiaobotao/MyDailyRecord/blob/master/github-img/TimLine%E5%9B%BE%E7%89%8720181228141843.png)

如果这样安装，指定的Python版本及一些第三方lib包就是Anaconda统一管理，安装后放在其安装包下的Lib\site-packages下。
执行如下指令安装opencv及拓展包

`pip install opencv-python`  
`pip install opencv-contrib-python`

或者利用Anaconda可视化安装