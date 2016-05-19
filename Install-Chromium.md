1.Add fedora-chromium-stable.repo
```
$ wget https://repos.fedorapeople.org/repos/spot/chromium/fedora-chromium-stable.repo -P /etc/yum.repos.d/
```

2.Update cache
```
$ dnf makecache
```

3.Install Chromium
```
$ dnf install chromium
```

### Reference
- [Fedora Wiki](https://fedoraproject.org/wiki/Chromium)
- [openSUSE Wiki](https://en.opensuse.org/Chromium)