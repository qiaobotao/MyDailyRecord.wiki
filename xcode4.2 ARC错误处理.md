伴随这iOS5的发布，xcode中加入了一个振奋人心的新特性：ARC(Automatic Reference Counting,俗称自动引用计数)。
![](http://b216.photo.store.qq.com/psb?/3a5fff8c-67d4-4303-b5f9-e186a2604444/ktquTfS0Jfjok7N27iEActKcn.yuz2i*bKdavQFCXLs!/b/YQqvxoDLQQAAYhw1yIDjQQAA&ek=1&kp=1&pt=0&su=0219863569&sce=0-12-12&rf=2-9)
图片来源：http://developer.apple.com/library/ios/#releasenotes/ObjectiveC/RN-TransitioningToARC/_index.html
开启了这个特性之后，我们就不用在管理内存了。llvm3.0在编译期会自动把retain神马的加上。这就省去了很多麻烦事儿，可以把更加多的精力放在功能的实现上。 如何开启arc： 在创建项目的时候开启arc：
![](http://b217.photo.store.qq.com/psb?/3a5fff8c-67d4-4303-b5f9-e186a2604444/KPS9uAu9EhkSOEPWylSgT42HTBl9qoyc0vkmPiQswIw!/b/YSsrWYHZQQAAYgzIY4GBQgAA&ek=1&kp=1&pt=0&su=0109249937&sce=0-12-12&rf=2-9)
在创建完后开启arc： 在target的bulid setting中找到objective-C Automatic Reference Counting，选择YES：
![](http://b215.photo.store.qq.com/psb?/3a5fff8c-67d4-4303-b5f9-e186a2604444/*tHN.iqFOKR9HvDnVD7YKY8XKyLOL94IxRz21LXS*Ps!/b/Yeb8KoAqQgAAYs.0NYA2QQAA&ek=1&kp=1&pt=0&su=087441377&sce=0-12-12&rf=2-9)
如何让没有使用ARC的代码和使用了ARC的代码共存？ 目前很多开源的框架，和我们之前写的代码中，都是手动管理内存的。代码中有很多retain,release,autorelease等和内存管理相关的代码。如果开启了arc特性后，xcode在没有就会报错。一个办法是手动把这部分的代码去掉，同时还要加各种__unsafe_retained之类的标记。这将是一个繁重的体力活。 其实我们llvm3.0中支持手动管理内存的代码和使用arc技术的代码共存的。 首先，需要开启arc特性。 然后我们可以告诉编译器那些代码没有使用arc。 具体操作如下，在target的bulid phases中展开compile source s中为不需要arc的代码加上-fno-objc-arc的参数。
![](http://b217.photo.store.qq.com/psb?/3a5fff8c-67d4-4303-b5f9-e186a2604444/W5TIBQg7ULkppBSu7eKBL1lH*KqUrA7KM3nRrNmYZYA!/b/YYQ5XIFpQgAAYga5XYFdQgAA&ek=1&kp=1&pt=0&su=0213988369&sce=0-12-12&rf=2-9)
上图就是我在一个arc的工程中加入了ASIHttpRequest。 如果想Three20这样添加框架的方式，可以不用设置这个参数，因为是用proj之间的依赖