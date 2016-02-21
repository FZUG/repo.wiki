# 安装指南

## Fedora/RHEL/openSUSE

1.下载 vivaldi.repo 并保存

```
$ wget http://repo.fdzh.org/vivaldi/vivaldi.repo -P /etc/yum.repos.d/   # Fedora/RHEL  
$ wget http://repo.fdzh.org/vivaldi/vivaldi.repo -P /etc/zypp/repos.d/  # openSUSE  
或使用 zypper ar URL NAME 添加源  
```

2.安装 Vivaldi   
```
$ dnf install vivaldi-snapshot      (Fedora 22+) 
$ yum install vivaldi-snapshot      (RHEL/Fedora 21-) 
$ zypper install vivaldi-snapshot   (openSUSE)
```

## Debian/Ubuntu

1.下载 vivaldi.list 并保存

`$ wget http://repo.fdzh.org/vivaldi/vivaldi.list -P /etc/apt/sources.list.d/`

2.安装 Vivaldi

`$ apt-get install vivaldi-snapshot`

# 反馈
https://github.com/FZUG/repo/issues