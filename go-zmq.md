## Install

    go get github.com/pebbe/zmq4

##  编译错误处理

1. **cc1.exe: sorry, unimplemented: 64-bit mode not compiled in**

     使用mingw64位的还是有错误，最后再stackouverflow查到解决办法，下载安装64位tdm-gcc解决

2. **.\auth.go:19:17: fatal error: zmq.h: No such file or directory**

    使用gcc编译时需要用到几个环境变量`C_INCLUDEDE_PATH` c的头文件包含目录 `CPLUS_INCLUDE_PATH` c++的头文件包含目录. 
`LIBRARY_PATH` 为libzmq.dll所在目录.这些目录必须在系统环境变量里设置,如果在终端临时设置则不起作用

    **ps:** `%~dp0`环境变量表示当前执行命令的目录,包括最后的`\`符号

## zeromq参考资料

1. [设置参数](http://api.zeromq.org/3-2:zmq-setsockopt)- 可以设置队列大小等
2. [zmq指南](https://github.com/anjuke/zguide-cn)