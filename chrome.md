# Installation Guide

## Fedora/RHEL/openSUSE

1.下载 google-chrome.repo 并保存

```
$ wget http://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/yum.repos.d/  # Fedora/RHEL  
$ wget http://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/zypp/repos.d/  # openSUSE  
或使用 zypper ar URL NAME 添加源  
```

2.安装 Chrome   
```
$ dnf install google-chrome-{stable,beta,unstable}      (FOR Fedora 22+) 
$ yum install google-chrome-{stable,beta,unstable}      (FOR RHEL/Fedora 21-) 
$ zypper install google-chrome-{stable,beta,unstable}   (FOR openSUSE)
```


## Debian/Ubuntu

1.下载 google-chrome.list 并保存

`$ wget http://repo.fdzh.org/chrome/google-chrome.list -P /etc/apt/sources.list.d/`

2.安装 Chrome
   
`$ apt-get install google-chrome-{stable,beta,unstable}`


## Microsoft Windows

访问 http://repo.fdzh.org/chrome/exe , 并选择相应版本下载安装即可.


## Macintosh OS X

访问 http://repo.fdzh.org/chrome/dmg , 并选择相应版本下载安装即可.


## Andorid

访问 http://apps.evozi.com/apk-downloader/?id=com.android.chrome 
点击 Generate 后点击 Click here 按钮下载最新版离线安装包

**Bug report**
- 
https://github.com/FZUG/repo/issues