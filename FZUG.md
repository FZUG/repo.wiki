# Installation Guide
1.下载 FZUG.repo 并保存

`$ wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/`


2.安装软件   

`$ dnf install [PackageName]`

`$ yum localinstall [PackageName]`


3.查看软件包列表   

`$ dnf list --disablerepo=* --enablerepo=FZUG`


Bug report
-
https://github.com/FZUG/repo/issues