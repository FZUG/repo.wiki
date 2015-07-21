# Installation Guide
1.下载 FZUG 源并保存

`$ dnf config-manager --add-repo=http://repo.fdzh.org/FZUG/FZUG.repo` (For Fedora 22+)

或 `$ wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/` 


2.安装软件   

`$ dnf install [PackageName]`(For Fedora 22+)

`$ yum install [PackageName]`


3.查看软件包列表   

`$ dnf list --disablerepo=* --enablerepo=FZUG`(For Fedora 22+)

>注：
一些软件依赖 rpmfusion 源，请[自行添加](http://hack.fdzh.org/item?id=594)。


反馈问题/建议
-
https://github.com/FZUG/repo/issues/new