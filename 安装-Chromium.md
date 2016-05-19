1.添加 fedora-chromium-stable.repo
```
$ wget https://repos.fedorapeople.org/repos/spot/chromium/fedora-chromium-stable.repo -P /etc/yum.repos.d/
```

2.更新缓存
```
$ dnf makecache
```

3.安装 Chromium
```
$ dnf install chromium
```

### 参考
- [Fedora Wiki](https://fedoraproject.org/wiki/Chromium/zh-cn)
- [openSUSE Wiki](https://zh.opensuse.org/Chromium)