# Still a draft
# Package build order
The following package names are based on the ones that is in Fedora repo. To distinguish with retired packages, deepin-movie is listed as the upstream name in the following section.
## Bulk 1
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| gsettings-qt |  |  |
| Deepin-qt-dbus-factory |  |  |
| Deepin-gettext-tools |  |  |
| Golang-github-BurntSushi-xgb |  |  |
| Deepin-icon-theme |  | Y |
| Golang-github-howeyc-fsnotify |  |  |
| Deepin-wallpapers |  | Y |
| Deepin-desktop-base |  |  |
| Deepin-sound-theme |  | Y |
| Deepin-account-faces |  | Y |
| Deepin-mutter |  |  |
| Deepin-metacity |  | Y |
| Deepin-wm-switcher |  | Y |
| Deepin-gir-generator |  |  |
| Deepin-terminal |  | Y |
| Golang-github-axgle-mahonia |  |  |

## Bulk 2

| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Golang-github-BurntSushi-xgbutil | Golang-github-BurntSushi-xgb |  |
| Deepin-wm | Deepin-mutter | Y |
| Deepin-desktop-schemas | Deepin-desktop-base | Y |
| dtkcore | Gsettings-qt |  |

## Bulk 3

| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Golang-deepin-go-lib | Golang-github-BurntSushi-xgbutil, deepin-gir-generator, Golang-github-howeyc-fsnotify |  |
| dtkwm | dtkcore |  |
| dtkwidget | dtkcore |  |

## Bulk 4
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Deepin-dbus-generator | Deepin-go-lib |  |
| Deepin-qt5integration | dtkwidget | Y |
| Deepin-music | dtkwidget | Y |
| Deepin-system-monitor | dtkwidget | Y |
| Deepin-shortcut-viewer | dtkwidget | Y |
| Deepin-menu | dtkwidget | Y |
| Deepin-polkit-agent | dtkwidget | Y |
| Deepin-launcher | dtkwidget | Y |
| Deepin-notifications | dtkwidget | Y |
| Deepin-calculator | dtkwidget | Y |
| Deepin-image-viewer | dtkwidget | Y |
| Deepin-picker | dtkwidget | Y |
| Deepin-movie-reborn | dtkwidget | Y |
| Deepin-voice-recorder | dtkwidget | Y |
| Deepin-calendar | dtkwidget, deepin-gettext-tools | Y |
| Deepin-draw | dtkwidget, deepin-gettext-tools | Y |
| Deepin-clone | dtkwidget, deepin-gettext-tools | Y |
| Deepin-screen-recorder | dtkwidget, dtkwm | Y |
| Deepin-screenshot | dtkwm, deepin-gettext-tools | Y |
| Deepin-dock | dtkwm |  |
| Deepin-session-ui | dtkwidget, deepin-gettext-tools, deepin-qt-dbus-factory | Y |
| Deepin-file-manager | dtkcore, deepin-gettext-tools | Y |

## Bulk 5
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Deepin-go-dbus-factory | Deepin-go-dbus-generator |  |

## Bulk 6
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Deepin-api | Deepin-go-dbus-factory |  |

## Bulk 7
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| Deepin-daemon | Deepin-api | Y |
| startdde | Deepin-api | Y |
