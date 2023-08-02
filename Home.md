# Welcome to the Cloudlog wiki!
# 欢迎来到Cloudlog WIKI!

## 用户手册

### 译者的话
本篇wiki是对Cloudlog Wiki的翻译，原文地址：[https://github.com/magicbug/Cloudlog/wiki](https://github.com/magicbug/Cloudlog/wiki)。由于本人水平有限，翻译中难免有不准确的地方，欢迎大家指正。
### 序言
Cloudlog运行在web服务器之上，通常称为[LAMP](https://lamp.sh/) ，它包括**L**inux操作系统以及**A**pache web服务器、**M**ySQL关系数据库和**P**HP语言。应该注意的是，任何不了解LAMP和如何解决错误的人都可能会在部署使用Cloudllog伤遇到困难，因为Cloudlog是一个使用AMP服务的接口。

选择托管服务的成本很低，其中LAMP管理和Cloudlog更新由托管公司管理。（这是作者在推销他的托管服务）
* **安装教程** 
    * [在Linux服务器上安装](https://github.com/magicbug/Cloudlog/wiki/Installation)
    * 在docker容器中安装
      * [从头开始构建Docker镜像](https://github.com/magicbug/Cloudlog/wiki/Building-a-Docker-image-from-scratch)
      * [使用 Docker Hub 中的预生成镜像](https://github.com/magicbug/Cloudlog/wiki/Use-a-prebuilt-image-from-Docker-Hub)
      * [执行完整的独立Cloudlog堆栈](https://github.com/magicbug/Cloudlog/wiki/Executing-the-full-standalone-Cloudlog-stack) (最佳选择)
    * [在windows服务器上安装](https://github.com/magicbug/Cloudlog/wiki/Installation-on-Windows-Server-(WAMP))
    * [安装在装有Diet Pi的树莓派上](https://github.com/magicbug/Cloudlog/wiki/Installation-on-a-Raspberry-Pi-using-Diet-Pi-Distro)
    * [安装在FreeBSD上](https://github.com/magicbug/Cloudlog/wiki/Installation-on-a-FreeBSD-Server)
    * [安装在OpenBSD上](https://github.com/magicbug/Cloudlog/wiki/Installation-on-an-OpenBSD-Server)
* [更新](https://github.com/magicbug/Cloudlog/wiki/Updating)
* [一些提示和技巧](https://github.com/magicbug/Cloudlog/wiki/Hints-&-Tips)
* **配置**
    * [cloudlog.php 设置](https://github.com/magicbug/Cloudlog/wiki/Cloudlog.php-Configuration-File)
    * [[推荐的 cron 作业]]
* **管理**
    * [[认证]]
    * [[俱乐部日志上传]]
    * [[备份]]
    * [[更新国家/地区文件]]
    * [[调试]]
    * [[重置密码]]
* **用户下拉列表**
    * [[API]]
    * [[台站资料]]
    * [[QSO 模式]]
    * [[比赛]]
    * [无线电接口](https://github.com/magicbug/Cloudlog/wiki/Radio-Interface)
    * [[ADIF 导入/导出]
    * [Logbook of The World](https://github.com/magicbug/Cloudlog/wiki/LoTW-Import-&-Export-Documentation)
    * [[eQSL]]
    * [[OQRS]]
    * [[打印请求的QSL]]
    * [[SOTA CSV 导出]]
* [[仪表盘]]
* [[日志]]
* [[登录QSO]]
    * [[QSO 详细信息]
* [[笔记]]
* [[分析]]
* [[奖项]]
* [[搜索]]
* [[打印标签]]
* [[快速查找]]
* [QRB 计算](https://github.com/magicbug/Cloudlog/wiki/QRB-Calculator-(V2-only))
* [[主题]]


## 第三方日志
* [日志簿 (HamQTH, QRZ) ](https://github.com/magicbug/Cloudlog/wiki/Callsign-Lookup)
* [Club Log ](https://github.com/magicbug/Cloudlog/wiki/Setup-Club-Log-Integration)
* [QRZ 日志簿](https://github.com/magicbug/Cloudlog/wiki/QRZ-Logbook-Synchronisation)
* [HRDLOG.net](https://github.com/magicbug/Cloudlog/wiki/HRDLOG.net)
* [第三方工具](https://github.com/magicbug/Cloudlog/wiki/Third-Party-Tools)

## 开发者信息

* 开发者
    * [[开发所吗]]
    * [[KML文件]]
    * [[接口]]

### 未来的功能
* [REST 硬件接口](https://github.com/magicbug/Cloudlog/wiki/Remote-Interfaces)

## 常见问题 (FAQ)
* [无法导入ADIF文件](ADIF-file-can't-be-imported)
* [数据库错误：表'cloudlog.options'不存在](error-Table-'cloudlog.options'-doesn't-exist)
* [[为啥我是开发者模式？]]
* [[如何从SQL的转储文件恢复Cloudlog？]]