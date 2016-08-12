# 安装指南

## 版本分支介绍
（摘自 http://gethosts.sinaapp.com/help/download.html）

1. Stable Channel / 稳定版／正式版，为追求稳定的普通用户使用，更新很慢；

2. Beta Channel / 测试版，用于稳定版发布前的公开测试。基本不会添加新功能，主要进行 Bug 修正/安全测试，可能会存在不稳定情况，适合喜欢较稳定又可尝鲜的朋友下载使用；

3. Dev Channel / 开发版，主要为功能上的测试，可能存在稳定性问题，更新速度为一周一次，适合开发人员使用；

4. Canary Build / 金丝雀版，2010 年 7 月加入，比开发版更不稳定，但会加入更多测试性的新功能，仅适合开发人员或追求最新版本的用户使用。Canary Build 特色是它可以独立安装，不覆盖原来的 “Google Chrome” 版本，系统中可以同时共存两个安装版本。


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

注：本站会保存部分历史版本的 rpm 包。   
其他镜像站： [mirror.pcbeta.com](http://mirror.pcbeta.com/google/rpm/), [orion.lcg.ufrj.br](http://orion.lcg.ufrj.br/RPMS/myrpms/google/), [dist.control.lth.se](http://dist.control.lth.se/public/Fedora-22/x86_64/)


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

可通过 [version.csv](https://repo.fdzh.org/chrome/version.csv), [version.json](https://repo.fdzh.org/chrome/version.json), [api/v1.0/chrome](https://repo.fdzh.org/api/v1.0/chrome), [getchrome](https://api.shuax.com/tools/getchrome) 检查 Chrome 版本。

```
$ curl https://repo.fdzh.org/api/v1.0/chrome?os=win&channel=dev&arch=x64
{
    "results": [
        {
            "arch": "x64",
            "channel": "dev",
            "name": "54.0.2824.0_chrome_installer_win64.exe",
            "os": "win",
            "sha256": "3c968c4d600bc49d790ec02536f1d1caf4e19aa2afd71cb5470b5734e5219ad5",
            "size": "56873560",
            "timestamp": "1471007676",
            "urls": [
                "http://redirector.gvt1.com/edgedl/release2/y1ohcksphjn6fqvtxpd9vvz5pdp2c2utygecn7m7hd8cgpneubbo56gxl51ztvba90qm1ji0k4bfw3c8jvk10pslg9vplqp7a8d/54.0.2824.0_chrome_installer.exe",
                "http://dl.google.com/release2/y1ohcksphjn6fqvtxpd9vvz5pdp2c2utygecn7m7hd8cgpneubbo56gxl51ztvba90qm1ji0k4bfw3c8jvk10pslg9vplqp7a8d/54.0.2824.0_chrome_installer.exe",
                "https://dl.google.com/release2/y1ohcksphjn6fqvtxpd9vvz5pdp2c2utygecn7m7hd8cgpneubbo56gxl51ztvba90qm1ji0k4bfw3c8jvk10pslg9vplqp7a8d/54.0.2824.0_chrome_installer.exe",
                "http://www.google.com/dl/release2/y1ohcksphjn6fqvtxpd9vvz5pdp2c2utygecn7m7hd8cgpneubbo56gxl51ztvba90qm1ji0k4bfw3c8jvk10pslg9vplqp7a8d/54.0.2824.0_chrome_installer.exe",
                "https://www.google.com/dl/release2/y1ohcksphjn6fqvtxpd9vvz5pdp2c2utygecn7m7hd8cgpneubbo56gxl51ztvba90qm1ji0k4bfw3c8jvk10pslg9vplqp7a8d/54.0.2824.0_chrome_installer.exe",
                "https://repo.fdzh.org/chrome/exe/54.0.2824.0_chrome_installer_win64.exe"
            ],
            "version": "54.0.2824.0"
        }
    ]
}
```

## Changelog

更新日志：https://googlechromereleases.blogspot.com/  ([RSS订阅](https://feeds.feedburner.com/GoogleChromeReleases))   
Chromium 源代码：https://chromium.googlesource.com/chromium/src.git   
Chromium Packager：[linux_chromium_packages.md](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_chromium_packages.md)   
Chrome 开发文档：https://developer.chrome.com/extensions/autoupdate   
ChromeOS Chroot 环境：https://github.com/dnschneid/crouton   


# 反馈
https://github.com/FZUG/repo/issues