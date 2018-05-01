# 安装指南

## 注意事项

一些软件依赖 [RPM Fusion](http://rpmfusion.org) 源，请事先[自行添加](http://rpmfusion.org/Configuration)。

## 1.添加 FZUG 源

Fedora 27 用户：

    # dnf install https://repo.fdzh.org/FZUG/free/27/x86_64/noarch/fzug-release-27-0.2.noarch.rpm

Fedora 26 用户：

    # dnf install https://repo.fdzh.org/FZUG/free/26/x86_64/fzug-release-26-0.2.noarch.rpm

Fedora 25 用户：

    # dnf install https://repo.fdzh.org/FZUG/free/25/x86_64/fzug-release-25-0.1.noarch.rpm

其他方法：

    # dnf config-manager --add-repo=https://repo.fdzh.org/FZUG/FZUG.repo

或

    # wget https://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/ 


## 2.安装软件   

    # dnf install [PackageName]


## 3.查看软件包列表   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## 反馈问题/建议

请用 [GitHub Issues](https://github.com/FZUG/repo/issues) 汇报问题。新建 (New Issue) 之前请先搜索问题是否已经被汇报。