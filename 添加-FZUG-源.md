# 安装指南

## 注意事项

一些软件依赖 [RPM Fusion](http://rpmfusion.org) 源，请事先[添加 RPMFusion 源](http://rpmfusion.org/Configuration)。

## 1.添加 FZUG 源

Fedora 30 用户

    # dnf install https://mirrors.tuna.tsinghua.edu.cn/fzug/free/30/x86_64/fzug-release-30-0.1.noarch.rpm

Fedora 31 用户，暂时可用以上链接。虽然版本叫 30, 但是在 31 的系统上是能够正确选择 Fedora 31 的仓库的。

## 2.安装软件   

    # dnf install [PackageName]


## 3.查看软件包列表   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## 反馈问题/建议

请用 [GitHub Issues](https://github.com/FZUG/repo/issues) 汇报问题。新建 (New Issue) 之前请先搜索问题是否已经被汇报。