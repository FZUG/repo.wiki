# Installation Guide

## Fedora/RHEL/openSUSE

1.Add vivaldi.repo

```
$ wget http://repo.fdzh.org/vivaldi/vivaldi.repo -P /etc/yum.repos.d/   # Fedora/RHEL
$ wget http://repo.fdzh.org/vivaldi/vivaldi.repo -P /etc/zypp/repos.d/  # openSUSE
```

2.Install Vivaldi   
```
$ dnf install vivaldi-snapshot      (Fedora 22+) 
$ yum install vivaldi-snapshot      (RHEL/Fedora 21-) 
$ zypper install vivaldi-snapshot   (openSUSE)
```

## Debian/Ubuntu

1.Add vivaldi.list

`$ wget http://repo.fdzh.org/vivaldi/vivaldi.list -P /etc/apt/sources.list.d/`

2.Install Vivaldi

`$ apt-get install vivaldi-snapshot`

# Feedback
https://github.com/FZUG/repo/issues