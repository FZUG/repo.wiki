# Still a draft
# Package build order
The following package names are based on the ones that is in Fedora repo. To distinguish with retired packages, deepin-movie is listed as the upstream name in the following section.

Build requires only listed the ones in the nearest bulk.
## Bulk 1
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| gsettings-qt |  |  |
| deepin-qt-dbus-factory |  |  |
| deepin-gettext-tools |  |  |
| golang-github-BurntSushi-xgb |  |  |
| deepin-icon-theme |  | Y |
| golang-github-howeyc-fsnotify |  |  |
| deepin-wallpapers |  | Y |
| deepin-desktop-base |  |  |
| deepin-sound-theme |  | Y |
| deepin-account-faces |  | Y |
| deepin-mutter |  |  |
| deepin-metacity |  | Y |
| deepin-wm-switcher |  | Y |
| deepin-gir-generator |  |  |
| deepin-terminal |  | Y |
| golang-github-axgle-mahonia |  |  |

## Bulk 2

| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| golang-github-burntsushi-xgbutil | golang-github-burntsushi-xgb |  |
| deepin-wm | deepin-mutter | Y |
| deepin-desktop-schemas | deepin-desktop-base | Y |
| dtkcore | gsettings-qt |  |

## Bulk 3

| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| golang-deepin-go-lib | golang-github-burntsushi-xgbutil, deepin-gir-generator, golang-github-howeyc-fsnotify |  |
| dtkwm | dtkcore |  |
| dtkwidget | dtkcore |  |

## Bulk 4
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| deepin-dbus-generator | deepin-go-lib |  |
| deepin-qt5integration | dtkwidget | Y |
| deepin-music | dtkwidget | Y |
| deepin-system-monitor | dtkwidget | Y |
| deepin-shortcut-viewer | dtkwidget | Y |
| deepin-menu | dtkwidget | Y |
| deepin-polkit-agent | dtkwidget | Y |
| deepin-launcher | dtkwidget | Y |
| deepin-notifications | dtkwidget | Y |
| deepin-calculator | dtkwidget | Y |
| deepin-image-viewer | dtkwidget | Y |
| deepin-picker | dtkwidget | Y |
| deepin-movie-reborn | dtkwidget | Y |
| deepin-voice-recorder | dtkwidget | Y |
| deepin-calendar | dtkwidget, deepin-gettext-tools | Y |
| deepin-draw | dtkwidget, deepin-gettext-tools | Y |
| deepin-clone | dtkwidget, deepin-gettext-tools | Y |
| deepin-screen-recorder | dtkwidget, dtkwm | Y |
| deepin-screenshot | dtkwm, deepin-gettext-tools | Y |
| deepin-dock | dtkwm |  |
| deepin-session-ui | dtkwidget, deepin-gettext-tools, deepin-qt-dbus-factory | Y |
| deepin-file-manager | dtkcore, deepin-gettext-tools | Y |

## Bulk 5
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| deepin-go-dbus-factory | deepin-go-dbus-generator |  |

## Bulk 6
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| deepin-api | deepin-go-dbus-factory |  |

## Bulk 7
| Name | Build Requires | Is leaf package? |
| --- | --- | --- |
| deepin-daemon | deepin-api | Y |
| startdde | deepin-api | Y |
