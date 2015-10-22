# Installation Guide

1.Add FZUG repository

`$ dnf config-manager --add-repo=http://repo.fdzh.org/FZUG/FZUG.repo` (For Fedora 22+)

Or `$ dnf install http://repo.fdzh.org/FZUG/free/23/x86_64/fzug-release-23-0.1.noarch.rpm`

Or `$ wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/` 


2.Install Software   

`$ dnf install [PackageName]`(For Fedora 22+)

`$ yum install [PackageName]`


3.Package list   

`$ dnf list --disablerepo=* --enablerepo=FZUG`(For Fedora 22+)

>Note:
Some software requires rpmfusion repository, [add their own](http://hack.fdzh.org/item?id=594).


Feedback
-
https://github.com/FZUG/repo/issues/new