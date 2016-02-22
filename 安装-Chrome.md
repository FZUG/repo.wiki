# 安装指南

## Fedora/RHEL/openSUSE

1.下载 google-chrome.repo 并保存

```
$ wget https://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/yum.repos.d/  # Fedora/RHEL  
$ wget https://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/zypp/repos.d/ # openSUSE  
或使用 zypper ar URL NAME 添加源  
```

2.安装 Chrome   
```
$ dnf install google-chrome-{stable,beta,unstable}      (Fedora 22+) 
$ yum install google-chrome-{stable,beta,unstable}      (RHEL/Fedora 21-) 
$ zypper install google-chrome-{stable,beta,unstable}   (openSUSE)
```


## Debian/Ubuntu

1.下载 google-chrome.list 并保存

`$ wget https://repo.fdzh.org/chrome/google-chrome.list -P /etc/apt/sources.list.d/`

2.安装 Chrome

`$ apt-get install google-chrome-{stable,beta,unstable}`


## Microsoft Windows

访问 https://repo.fdzh.org/chrome/exe , 并选择相应版本下载安装即可.


## Macintosh OS X

访问 https://repo.fdzh.org/chrome/dmg , 并选择相应版本下载安装即可.


## Andorid

访问 https://apps.evozi.com/apk-downloader/?id=com.android.chrome   
点击 Generate 后点击 `Click here` 按钮下载最新版离线安装包。

国外用户可直接访问 [Stable](https://play.google.com/store/apps/details?id=com.android.chrome), [Beta](https://play.google.com/store/apps/details?id=com.chrome.beta), [Dev](https://play.google.com/store/apps/details?id=com.chrome.dev), [Chromium](https://storage.googleapis.com/chromium-browser-continuous/index.html?prefix=Android/) 下载。


## iOS

访问 [AppStore](http://itunes.apple.com/cn/app/chrome/id535886823) 下载安装即可。


## Version API

可通过 [version.csv](https://repo.fdzh.org/chrome/version.csv), [version.json](https://repo.fdzh.org/chrome/version.json), [getchrome](https://api.shuax.com/tools/getchrome) 检查 Chrome 版本。


## Changelog

查看更新日志：https://googlechromereleases.blogspot.com/  ([RSS订阅](https://feeds.feedburner.com/GoogleChromeReleases))


# 反馈
https://github.com/FZUG/repo/issues