如果您希望在本地执行编译/打包操作，可以使用 [`cibuild.py`](https://github.com/FZUG/repo/blob/master/repos/cibuild.py) 脚本方便的完成。

## 准备环境

```
$ sudo dnf install redhat-rpm-config rpm-build mock rpmdevtools rpmlint
$ sudo usermod -a -G mock <用户名>  # 将您的账户加入 mock 组
$ git clone https://github.com/FZUG/repo/
```

## 执行打包

```
$ cd repo
$ ./repos/cibuild.py -a x86_64 -r 24 --mock-opts '--no-cleanup-after --no-clean' rpms/atom/atom.spec
$ find -name "*.spec" | xargs ./repos/cibuild.py -a x86_64 -r 24 --mock-opts '--no-cleanup-after --no-clean'
```

RPM 包将保存至 `output` 目录，您也可以使用 `-o` 选项设置输出目录。其他选项请执行 `./repos/cibuild.py -h` 查看。