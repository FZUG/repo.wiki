# Installation Guide

## Note

Some applications depend on applications in the [RPM Fusion](http://rpmfusion.org/) repository. To install them, you need to first [add the rpmfusion repository](http://hack.fdzh.org/item?id=594) on your own.

## 1.Add FZUG repository

Fedora 29

    # dnf install https://mirrors.tuna.tsinghua.edu.cn/fzug/free/29/x86_64/fzug-release-29-0.1.noarch.rpm

Fedora 28

    # dnf install https://mirrors.tuna.tsinghua.edu.cn/fzug/free/28/x86_64/fzug-release-28-0.1.noarch.rpm


## 2.Install Software   

    # dnf install [PackageName]


## 3.Package list   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## Feedback

https://github.com/FZUG/repo/issues/new