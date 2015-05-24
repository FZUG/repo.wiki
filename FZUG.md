# Installation Guide
1.下载 FZUG.repo 并保存

`$ wget http://repo.fdzh.org/FZUG/FZUG.repo -P /etc/yum.repos.d/`


2.使用 dnf/yum 安装需要的软件即可   

`$ dnf install [PackageName]`


3.查看软件包列表   

`$ dnf list --disablerepo=* --enablerepo=FZUG`

**Bug report**: https://github.com/FZUG/repo/issues