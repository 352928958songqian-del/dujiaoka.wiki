前景概要
⚠️正式上线后一定要将.env配置里面的APP_DEBUG设置为false⚠️
⚠️正式上线后一定要将.env配置里面的APP_DEBUG设置为false⚠️
⚠️正式上线后一定要将.env配置里面的APP_DEBUG设置为false⚠️

搭配视频教程食用更佳
请自备梯子🪜科学上网
[视频教程👉🏻https://t.me/dujiaoshuka/22](https://t.me/dujiaoshuka/22)

首先： 你需要一台内存512M或以上为最佳的vps或云服务器
其次 你的服务器操作系统要为 linux 内核，我可不管你是什么centos党还是ubuntu党

什么？ 没有？ 那请点击浏览器右上角的X号!

宝塔安装
直接自己去看吧: [bt.cn](https://bt.cn/).
如果宝塔都不会玩我建议你放弃~

必装环境
接下来我们安装一下下图六个软件：
<img width="781" height="358" alt="1" src="https://github.com/user-attachments/assets/58b0c2c1-986e-4555-ac2a-57da18303d9c" />
必装软件

最好是编译安装哦，性能更好。
🙋由于在之前版本很多同学不会使用supervisor，所以2.0.+版本我们会采用较为简单的堡塔应用管理器来实现守护进程。

PHP环境确认
一、 接下来我们按照步骤删除一下php的禁用函数
（ps:宝塔默认会禁用一些php的函数，导致artisan命令无法正确运行）

点击【软件商店】->【PHP设置】->【禁用函数列表】 将以下函数删除！！
putenv，proc_open，pcntl_signal，pcntl_alarm
<img width="672" height="612" alt="2" src="https://github.com/user-attachments/assets/252426d1-3003-41b4-8b7a-1a75804a8416" />

禁用函数列表.png

二、 我们再装一下必要的两个扩展
点击【软件商店】->【PHP设置】->【安装扩展】
安装以下三个扩展：
fileinfo、redis、opcache(可选安装，性能加强)
<img width="653" height="603" alt="3" src="https://github.com/user-attachments/assets/038e278a-0063-4906-b78a-315c8c532830" />

安装扩展.png

新建一个网站
一、在宝塔里新建一个网站用于运行本项目
新建一个网站.png
<img width="866" height="758" alt="4" src="https://github.com/user-attachments/assets/b149be35-86fc-43cf-8b74-377a2f9f718f" />

二、上传我们的项目代码
请选择xxx_build.tar.gz压缩包。
⚠️一定要选择带build字样的包，才有依赖！
独角数卡发行版本下载地址：[独角数卡各发行版本](https://github.com/assimon/dujiaoka/releases)

三、设置项目伪静态和运行目录
解压项目代码后，我们点击网站的设置
设置运行目录： 设置网站运行目录.png 
设置伪静态：
伪静态.png

<img width="573" height="386" alt="5" src="https://github.com/user-attachments/assets/2592e0e8-4998-4a8b-b8f5-b4d3a4bb93dd" />

<img width="621" height="485" alt="6" src="https://github.com/user-attachments/assets/a538d331-b054-4505-8a99-6fd697fd276f" />

开始安装
一、访问你的网站域名，进入安装流程
二、按实际情况填写网站配置信息
安装页面
<img width="679" height="973" alt="7" src="https://github.com/user-attachments/assets/aa3ad73d-5157-4e5e-a94e-85ed44a879d0" />

配置守护进程
注意，很多人嫌麻烦不配置这一步，那你出了问题别哔哔！⚠ ⚠ ⚠
注意，很多人嫌麻烦不配置这一步，那你出了问题别哔哔！⚠ ⚠ ⚠
注意，很多人嫌麻烦不配置这一步，那你出了问题别哔哔！⚠ ⚠ ⚠

堡塔应用管理器是我们用来管理laravel队列进程的工具。

很多同学喜欢问可不可以不执行这一步。

现在我明确的告诉你，不可以！请按照教程来，不然可以选择不使用。🙅‍♀️

没有它的话你的程序执行会异常！

如果不喜欢使用堡塔应用管理器，那么使用1.x版本supervisor也是可以的，两个必须选一个！ 必选题！

一、堡塔应用管理器配置教程
进入宝塔控制面板： 步骤：【软件商店】->【堡塔应用管理器设置】->【添加应用】 如图： 守护进程配置
<img width="563" height="592" alt="8" src="https://github.com/user-attachments/assets/07c2c075-1504-493f-85d1-55a7f77055ac" />

名称：随意，如dujiao
应用环境: 选择php7.4
启动文件: 网站根目录 + /artisan
执行目录: 网站根目录
启动参数:  queue:work

保存即可!

如果遇到没有自己的php版本怎么办？或者系统有多个php版本，但是应用环境没有自己想要的那个php版本怎么办？

请看下一步新增应用环境

新增应用环境
新增应用环境
<img width="470" height="525" alt="9" src="https://github.com/user-attachments/assets/85a0cf6f-40b1-453f-995d-69cd8a32b3fd" />

环境名称可以随便填。

启动文件一般是 /www/server/php/72/bin/php

⚠️注意哦，我这里是72就是php7.2，你可能是73或者74。按照自己来，我这里只是举例！

二、supervisor配置教程
步骤：【软件商店】->【Supervisor设置】->【添加守护进程】 如图： 守护进程配置
<img width="964" height="603" alt="10" src="https://github.com/user-attachments/assets/e8a7ade9-057a-4cee-bd4e-bbbfc9818c89" />

命令参考：

/www/server/php/74/bin/php /www/wwwroot/dujiaoka/artisan queue:work
名称：随意填写
启动用户：选择www
运行目录：选择程序根目录
启动命令：/www/server/php/你的php版本/bin/php /www/wwwroot/你的网站根目录/artisan queue:work

请注意你自己的php版本和网站根目录。不要瞎抄照着我的写？ 注意命令之间的空格。