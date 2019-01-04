# 安装指南

## 注意事项

一些软件依赖 [RPM Fusion](http://rpmfusion.org) 源，请事先[添加 RPMFusion 源](http://rpmfusion.org/Configuration)。

## 1.添加 FZUG 源

Fedora 29 用户

    # dnf install https://mirrors.tuna.tsinghua.edu.cn/fzug/free/29/x86_64/fzug-release-29-0.1.noarch.rpm

Fedora 28 用户

    # dnf install https://mirrors.tuna.tsinghua.edu.cn/fzug/free/28/x86_64/fzug-release-28-0.1.noarch.rpm

## 2.安装软件   

    # dnf install [PackageName]


## 3.查看软件包列表   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## 反馈问题/建议

请用 [GitHub Issues](https://github.com/FZUG/repo/issues) 汇报问题。新建 (New Issue) 之前请先搜索问题是否已经被汇报。