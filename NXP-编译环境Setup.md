# Linux+QT编译环境下载【百度网盘，对方开通了企业网盘，所以下载速度很快】

网址：https://pan.baidu.com/e/verify?surl=TY4R5BrAnjAuTTJj9fNGWw  
提取码：7qc8  

源码位置在：OKMX8MP-C_Linux5.4.70+Qt5.15.0_用户资料_2022.06.23\Linux\源码  
下载OK8MP-linux-sdk.tar.bz2* 4个文件  
![1674014748758(1)](https://user-images.githubusercontent.com/22252972/213081322-60c71f04-9fba-49af-a64f-ed916671b976.png)

# 编译源码

编译文档在：OKMX8MP-C_Linux5.4.70+Qt5.15.0_用户资料_2022.06.23\手册\OKMX8MPQ-C_编译手册_V1.1_20220623.pdf  

文档【第四章Linux编译篇】一步步讲述如何编译，按照步骤就可编译镜像文件

## 安装依赖包  
sudo apt-get update  
sudo apt-get install openssh-server vim git fakeroot libssl-dev bc dosfstools mtools parted kmod  

## 解压源码包
cat OK8MP-linux-sdk.tar.bz2.0* > OK8MP-SDK.tar.bz2
tar xvf OK8MP-SDK.tar.bz2

