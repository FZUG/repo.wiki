# 安装 Oracle JDK

学习 Android, Java 开发的同学，肯定都配置过 Oracle JDK 开发环境。许多网上的教程，都建议在 /etc/profile 添加环境变量。但非登陆 Shell 不读取该配置，导致系统无法找到 JDK。

现在，社区源添加了 oracle-jdk 安装包，从此无需再配置烦人的环境变量了。

```
$ sudo dnf install oracle-jdk
```

该包在安装时，从 Oracle 官网下载 JDK。  
/etc/sysconfig/oracle-jdk 是 JDK 环境变量配置文件，~/.bashrc 包含载入环境变量配置的脚本。