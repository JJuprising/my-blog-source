---
title: 云服务器搭建mc服务器经验总结
date: 2022-03-04 23:49:58
tags:
- 教程
- 服务器
- 云服务器
- minecraft
categories: 
- 经验
cover: ../../img/mc.jpg
---

## 首先

​	我的云服务器是轻量化服务器2核4G，ubuntu，指令不同就是`yum`要改成`apt` hhh

刚开始照这网上做就是因为这个导致一开始就失败哈啊哈哈哈。

温馨提示：以下只是很粗糙的总结，如果真要动手的话建议还是直接到文章最下面去看看一些大佬的教程

## 配置一下服务器叭

1.密钥、密码设置好

2.添加一个端口25565（阿里云是没有开这个的）

3.重启

## 下几个软件连接服务器

​	我这边用的是Xshell 6和FlashFXP 5。通过服务器公网ip和账号密码连接上就可以了

## 安装JAVA 17.0.1

这里千万注意！

1.装的是linux的，不要把自己电脑windows的放上去啊

2.版本！Linux x64 Compressed Archive

否则：unable to access jarfile

3.我是在电脑下载好安装包，用flashxp放上去根目录然后在Xshell解压

​	`tar -zxvf [文件名加.gz]`

## 直接把自己原来的整个服务端文件打包上传上去

如果你用过自己的电脑开过服的就很方便了，因为启动脚本全部已经都写好了（ 比如start.sh ）！利用FlashFXP上传文件到服务器里。（但是要开放执行权限！！！）上传后--文件右键--属性 权限全部勾上简单粗暴

## 开搞！

装screen,后台运行用

`apt install screen`

然后开窗口

`screen -S [自定义窗口名]`

cd到start.sh的文件夹下

`./start.sh`

这里有可能会遇到打不开的问题：bad interpreter

这就需要把start.sh的doc改成unix。怎么改网上都有

然后重新

`./start.sh`

看到Done!就搞定了！

在mc多人游戏里直接连接-输入ip就能成功连接了！

这里screen还是有一些其他指令的，比如

`screen -ls`

可以查看现在在运行的指令。

连接screen



其他的上网查查看吧

【参考资料】

1.[零基础！使用云服务器搭建Minecraft服务器 - 哔哩哔哩 (bilibili.com)](https://www.bilibili.com/read/cv12182680)

2.[【MC开服教程】十分钟手把手教你怎么用白嫖来的阿里云ECS搭建一台mc服务器|Linux搭建mc服务器_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1PE411c7t9?from=search&seid=16777632017936702084&spm_id_from=333.337.0.0)

3.[我的世界百分百成功搭建 阿里云 百度云 腾讯云服务器教程，超简单！！！！_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV13N411o7TU?from=search&seid=16777632017936702084&spm_id_from=333.337.0.0)

这里上几张和舍友联机的截图吧，取名就是我们的宿舍号G318。其中大部分建筑都是FireEgg搭建的，他是MC骨灰级玩家了。

![image.png](https://s2.loli.net/2022/11/14/M4THJ3EGXKFuBQ7.png)

![image.png](https://s2.loli.net/2022/11/14/h6iJoU3CX1PyTOS.png)

![image.png](https://s2.loli.net/2022/11/14/hTa8FjprsiPbwYD.png)

![image.png](https://s2.loli.net/2022/11/14/jWkLn4vxqa9DXyS.png)
