这里记录了搞openfire遇到的一些问题，有些是从网上收集，有些是自己整理的。文章是基于3.8.2版本开发演示的。

1.      openfire部署

下载源码：http://www.igniterealtime.org/downloads/source.jsp

下载源码后，解压，将工程导入，这个就不用说了，最好是建立新工程，然后选择已有工程导入，工程名字openfire_src，因为直接import，找不到工程，需要.classpath和.project文件。导入工程后两个plugins会冲突，一个是clustring插件，一个是Hazelcast插件这两个是冲突的，这两个插件都是用于集群的，所以要删掉一个，建议删掉clustring，因为官方称clustring的集群方式只维护支持到版本3.7.1之后就不支持维护了，而最新版的集成方式Hazelcast,支持的最低版本是3.8.1所以建议保留这个，另外，如果保留clustring还需要导入两个jar包，分别是coherence.jar、coherence-work.jar下载jar包后copy到目录：/openfire_src/src/plugins/clustering/lib 下。下一步就是编译，从来没有用过ant编译，一般写web工程都是编译后，直至拷贝编译后的文件到tomcat下，然后改写配置文件就OK了，然后才知道这是最低级幼稚的方法，呵呵。闲言少叙。我们继续，无论您用的是eclipse合适Myeclipse都是集成了ant的，（但是ant版本不对，也是不能编译的，个人建议不要选择版本太高的Myeclipse）。

openfire是用ant构建的，所以要先设置使得eclipse中每次编译都使用内置的ant工具，保证编译的正确执行。同时，要在Eclipse中设置为使用JDK作为JVM，如果使用JRE作为JVM，编译就会失败。编译过程如下：

(1) 在eclipse中点击Window->Show View->Ant，打开Ant窗口 
(2) 在Ant 视图中，单击右键，在弹出的快捷菜单中选择Add Buildfiles.. 
(3) 在弹出的对话框中，展开openfire_src/build文件夹，选择build目录下的build.xml，点击OK 
(4) 在Ant视图中, 展开Openfire XMPP Server，双击 openfire_src（default）编译工程 
如果在Console视图中显示“BUILD SUCCESSFUL”就表示编译成功，此时你在ant的目录下会看见如下图：

图片![](http://b271.photo.store.qq.com/psb?/V13KB1HV4BuANN/KVag6cK4w0hKcs.s7nRrzTBi33xSk3j4nSzj8L7YEJs!/b/dL7si6HiIgAA&ek=1&kp=1&pt=0&bo=vQEPAQAAAAABAJU!&su=011500369&sce=0-12-12&rf=2-9)

其中openfire[default] 是用来编译整openfire源码工程的，plugins是编译所有插件的，其他的不知道，可以自己去看build文件。

创建builder，过程如下：

(1) 在eclipse的菜单栏中，选择Run->Open Run Dialog...，在弹出的对话框左侧的树形结构中选择JavaApplication，单击右键，选择New创建启动配置 

图片![](http://b270.photo.store.qq.com/psb?/V13KB1HV4BuANN/Oe0.5eNQx7fnglqv7NvrO70wjvRGKAUuSPyiM6CfukQ!/b/dF9l9qDyIQAA&ek=1&kp=1&pt=0&bo=LgKUAQAAAAABAJ4!&su=099505377&sce=0-12-12&rf=2-9)

(2) 在Run窗口的Main选项卡中, 修改Name文本框中的值，改成包含要启动的类的工程名openfire_src 
(3) 在Run窗口的Main选项卡中，点Browse按钮，选择openfire_src 
(4) 在Run窗口的Main选项卡中，点Search按钮，选择Main class为org.jivesoftware.openfire.starter.ServerStarter，单击Apply按钮。（这是openfire的启动类） 
(5) 点击进入Arguments选项卡，在VM arguments文本框中输入 
-DopenfireHome="${workspace_loc:openfire}/target/openfire" 
单击Apply按钮。 
这个是用于eclipse执行java命令时传递的参数，这样openfire程序可以通过 System.getProperty(“openfireHome”)得到openfire的本地位置。 
图片![](http://b270.photo.store.qq.com/psb?/V13KB1HV4BuANN/6rk2IkRy1pI04mRdEvikheeiWlBuGSdZrjWNFR28228!/b/dERx86DJHQAA&ek=1&kp=1&pt=0&bo=LgKSAQAAAAABAJg!&su=065554033&sce=0-12-12&rf=2-9)

(6) 点击进入Classpath选项卡，选中User Entries，这样Advanced...就处于可用状态；点击Advanced...按钮，在Advanced Options页面，选择Add Folders, 单击OK。（默认情况下，已经将工程openfire添加到了这里，而不需要进行该项操作，如果有多个工程的时候才需要执行该项操作。）选择 openfire_src\src\i18n, 点OK按钮将这个文件夹加入到Classpath选项卡中；同样的方式把openfire_src\src\resources\jar目录也加到 Classpath选项卡中。


图片![](http://b272.photo.store.qq.com/psb?/V13KB1HV4BuANN/WxbvVeWCN6FX.47Lua.SviodABnHRhmHIzECtqVBNko!/b/dC0EI6LxHwAA&ek=1&kp=1&pt=0&bo=LgKRAQAAAAABAJs!&su=0147978241&sce=0-12-12&rf=2-9)

(7) 在Common选项卡中，勾选Run复选框和debug Run 复选框（如果需要调试），单击Apply按钮。 
然后在操作页面点击Run就可以运行openfire了，在浏览器输入http://127.0.0.1:9090就可以进入openfire，第一次进入需要配置信息，按照流程去配置就可以了，但是在配置数据库的时候，一定要在数据库连接的地方，写上数据库编码。否则很有可能出现乱码。

2.      openfire群组实现
openfire是不支持群组消息的，群组和会议室的区别是群组的人员是相对固定的，只要加入了该群，不退出的话，是永远可以收到这群组里的消息的。但是会议室的概念好像就是你参与该会议了就可以收到消息，但是退出登录后，就接受不到了，体现了实时性。我这里实现的群组其实有点偷懒的概念，就是将groupchat（群组消息类型）传过来的数据都拦截解析出来， 然后转化成chat（单对单的聊天）类型，然后从discuz端去获取群组的人员信息，之后一个for循环，发送。其实，openfire内部的会议室的概念也是这样发送的，这样处理的好处就是在线状态和离线状态都是利用openfire原来的机制，所以不用单独处理离线状态的消息了。
主要涉及到的源码类有org.jivesoftware.openfire.MessageRouter.java 里面的 public void route(Message packet)方法，其实这个方法就是审核信息完整性然后去发送的方法，开始想着这里获取到groupchat信息后，直接return，把信息扔掉，然后写插件去处理发送信息的事情，但是尝试了几次发现XMPPserver不能在别的地方调用（也许是没有找到方法，不过这个以后必将用插件去实现）

//拦截信息，下面将conference信息拦截，拦截后，给插件处理，在有插件做分发。 change by joe
            Packet copyPacket = packet.createCopy();
            if (packet instanceof Message) {
                Message message = (Message) copyPacket;//将数据包转化成Message类型
message.getType() == Message.Type.groupchat;//检查是不是群组消息类型。
如果是群组消息，就拦截下来，通过message的一些属性，来获取信息，最后将他的message type 转化成chat类型（必须转化），然后在走openfire原来的方法。另外，有个地方是设置离线信息存储的大小的，当初不知道这还限制，所以信息老是被bounce，是由于我们的音频传输只是做了base64的转换，没有进行压缩，所以都很大，在OfflineMessageStrategy的类里有个private static int quota = 10000*1024;这个原来是100，大于这个值时，信息就被bounce了。所以改大一点。