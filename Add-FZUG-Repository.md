# Installation Guide

## Note

Some applications depend on applications in the [RPM Fusion](http://rpmfusion.org/) repository. To install them, you need to first [add the rpmfusion repository](http://hack.fdzh.org/item?id=594) on your own.

## 1.Add FZUG repository

If you are using Fedora 26, issue

    # dnf install https://repo.fdzh.org/FZUG/free/26/x86_64/fzug-release-26-0.2.noarch.rpm

If you are using Fedora 25, issue

    # dnf install https://repo.fdzh.org/FZUG/free/25/x86_64/fzug-release-25-0.1.noarch.rpm

Alternative method:

    # dnf config-manager --add-repo=https://repo.fdzh.org/FZUG/FZUG.repo

Or:

    # wget https://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/ 

## 2.Install Software   

    # dnf install [PackageName]


## 3.Package list   

    $ dnf list --disablerepo=* --enablerepo=fzug-free --enablerepo=fzug-nonfree | grep -i fzug

## Feedback

https://github.com/FZUG/repo/issues/new