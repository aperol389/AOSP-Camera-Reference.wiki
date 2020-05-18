### 单独编译和打包Android应用程序模块
第一次编译android源码，在源代码根目录下执行make命令，得到android系统镜像文件system.img。
如果以后修改了android源代码工程中的某个模块或者在android源代码中新增了一个模块，可以执行名**mmm**单独编译这个模块。
可以使用命令**make snod**命令来纯粹执行打包android系统镜像system.img。