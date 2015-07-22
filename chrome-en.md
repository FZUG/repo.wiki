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

# Feedback
https://github.com/FZUG/repo/issues