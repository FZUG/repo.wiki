# 安装指南

## 注意事项

一些软件依赖 [RPM Fusion](http://rpmfusion.org) 源，请事先[自行添加](http://rpmfusion.org/Configuration)。Fedora 24 请添加 [RPMFusion-FZUG](https://repo.fdzh.org/FZUG/rpmfusion) 源。

## 1.添加 FZUG 源

    # dnf config-manager --add-repo=http://repo.fdzh.org/FZUG/FZUG.repo

或

    # dnf install http://repo.fdzh.org/FZUG/free/23/x86_64/fzug-release-23-0.1.noarch.rpm

或

    # wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/` 


## 2.安装软件   

    # dnf install [PackageName]


## 3.查看软件包列表   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## 反馈问题/建议

请用 [GitHub Issues](https://github.com/FZUG/repo/issues) 汇报问题。新建 (New Issue) 之前请先搜索问题是否已经被汇报。