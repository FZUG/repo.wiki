# Installation Guide

## Fedora/RHEL/openSUSE

1.Add google-chrome.repo

```
$ wget http://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/yum.repos.d/  # Fedora/RHEL  
$ wget http://repo.fdzh.org/chrome/google-chrome-mirrors.repo -P /etc/zypp/repos.d/  # openSUSE  
```

2.Install Chrome   
```
$ dnf install google-chrome-{stable,beta,unstable}      (FOR Fedora 22+) 
$ yum install google-chrome-{stable,beta,unstable}      (FOR RHEL/Fedora 21-) 
$ zypper install google-chrome-{stable,beta,unstable}   (FOR openSUSE)
```


## Debian/Ubuntu

1.Add google-chrome.list

`$ wget http://repo.fdzh.org/chrome/google-chrome.list -P /etc/apt/sources.list.d/`

2.Install Chrome

`$ apt-get install google-chrome-{stable,beta,unstable}`


## Microsoft Windows

Visit http://repo.fdzh.org/chrome/exe , and choose to download and install the appropriate version.


## Macintosh OS X

Visit http://repo.fdzh.org/chrome/dmg , and choose to download and install the appropriate version.


## Andorid

Visit http://apps.evozi.com/apk-downloader/?id=com.android.chrome  
Click `Generate` and then Click `Click here` button to download the latest version of the offline installation package.


## Version API

Check chrome version by [version.csv](https://repo.fdzh.org/chrome/version.csv), [version.json](https://repo.fdzh.org/chrome/version.json), [api/v1.0/chrome](https://repo.fdzh.org/api/v1.0/chrome), [getchrome](https://api.shuax.com/tools/getchrome).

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

# Feedback
https://github.com/FZUG/repo/issues