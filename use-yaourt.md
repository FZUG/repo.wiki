# Use yaourt in Fedora

1.What yaourt?

Yaourt is a command line interface program which complete pacman for installing software on Archlinux.   
Now, Fedora can easily use yaourt that installation AUR's packages.

$ Overview
- AUR support (search, install, check conflict and dependency)
- Interactive search and install
- Building packages directly from ABS source
- Handling backup files: .pac*
- Save, restore alpm database. Query directly from a backup file.
- Search orphans and test local database
- Support splitted packages

2.Installation yaourt

Add FZUG repository, execution follow command:   
`$ dnf install yaourt`

3.Configuration yaourt/pacman

Configuration pacman:
```
$ vim /etc/pacman.conf
[options]
RootDir = /opt/arch/         # Very important!!!
DBPath = /var/lib/pacman/
LogFile = /var/log/pacman.log

# Add Archlinux's Core、Community、Multilib、Extra repository info
[core]
SigLevel = Optional TrustedOnly
Include = /etc/pacman.d/mirrorlist

[community]
SigLevel = Never
Include = /etc/pacman.d/mirrorlist

[multilib]
SigLevel = Never
Include = /etc/pacman.d/mirrorlist

[extra]
SigLevel = Never
Include = /etc/pacman.d/mirrorlist

[archlinuxfr]
SigLevel = Optional TrustedOnly
Server = http://repo.archlinux.fr/$arch
```

sync repository：
`$ pacman -Sy`

4.Example

For example, we will be install ppsspp.

```
$ yaourt -Sdd ppsspp  # skip all dependency version checks
$ yaourt -Qi ppsspp   # view package information, if the lack of dependency, you should use of DNF for installation
$ yaourt-link -s ppsspp  # The related files symbolic links to the system
```

remove ppsspp.
```
$ yaourt-link -r ppsspp  # remove symbolic links in system
$ yaourt -R ppsspp   # remove ppsspp
$ yaourt -Q   # query installed packages
```

5.Why installation Archlinux's package? Why not Ubuntu? 

Archlinux strictly abide by the FHS, the file system directory structure is very standard, compatible with Fedora. At the same time, Archlinux and Fedora's development speed is very fast, basic can guarantee two software ABI compatibility in the repository.

Now, Look about AUR what interesting software. Fedora + Archlinux limit your only your mind.