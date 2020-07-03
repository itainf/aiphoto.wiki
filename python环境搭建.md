**一.安装 anaconda**

anaconda 提供了包管理与环境管理的功能，可以很方便地解决多版本python并存、切换以及各种第三方包安装问题。

> 下载地址

https://www.anaconda.com/products/individual

打开网站拖到最下方

![](https://raw.githubusercontent.com/wiki/itainf/aiphoto/python%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87.assets/image-1.png)

根据自己的开发环境继续选择要安装的版本

我这边安装的是 ：[64-Bit Graphical Installer (466 MB)](https://repo.anaconda.com/archive/Anaconda3-2020.02-Windows-x86_64.exe)



**二.创建一个自己的开发环境**

依次点击 Environments->Create  选择python 版本，我这选择的是的 3.7版本，最新版本3.8，有些python 库不支持。



![](https://raw.githubusercontent.com/wiki/itainf/aiphoto/python%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87.assets/image-2.png)

点击创建之后，会在anaconda 的安装目录下的envs 中创建一个python环境，这里多了个 idphoto文件夹，是我们刚才创建环境的时候输入的名字，文件夹内容就是我们的python环境

![image-20200527193752688](https://raw.githubusercontent.com/wiki/itainf/aiphoto/python%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87.assets/image-20200527193752688.png)



**三.开发第一个python程序**

我这边使用的开发工具是IDEA, 依次进入 File -> Settings ->Plugins 搜索python 安装python开发插件

![image-3](https://raw.githubusercontent.com/wiki/itainf/aiphoto/python%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87.assets/image-3.png)



使用刚才创建的python开发环境，创建一个python项目，执行python文件，环境基本算搭建好

![image-4](https://raw.githubusercontent.com/wiki/itainf/aiphoto/python%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87.assets/image-4.png)