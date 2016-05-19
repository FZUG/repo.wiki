# Installation Guide

## Note

Some applications depend on applications in the [RPM Fusion](http://rpmfusion.org/) repository. To install them, you need to first [add the rpmfusion repository](http://hack.fdzh.org/item?id=594) on your own.

## 1.Add FZUG repository

    # dnf config-manager --add-repo=http://repo.fdzh.org/FZUG/FZUG.repo

Or

    # dnf install http://repo.fdzh.org/FZUG/free/23/x86_64/fzug-release-23-0.1.noarch.rpm

Or

    # wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/


## 2.Install Software   

    # dnf install [PackageName]


## 3.Package list   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## Feedback

https://github.com/FZUG/repo/issues/new