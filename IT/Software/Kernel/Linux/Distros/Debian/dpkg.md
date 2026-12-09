---
tags:
  - PackageManager
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.opsmx.com%2Fblog%2Fwp-content%2Fuploads%2F2021%2F03%2FDebian-Package.png&f=1&nofb=1&ipt=6b04fdbdb682ef683305fc4a457f21530acf1e4b52571d5c983933345aa48eb8&ipo=images
Content:
  - Commands
Description: The Debian Package Manager
---

The **Debian Package tool** (*dpkg*) is the essential utility to *install*, *configure*, *maintain* and *remove* software packages on [[Debian]]-based systems. 

***
# Introduction:

>[!example] The most basic operation is to install a *.deb* package, which can be done with:
>```bash
>dpkg -i PACKAGENAME
>```
Where *PACKAGENAME* is the name of the *.deb* file you want to install.

Package **upgrades** are handled the *same way*. Before installing a package, *dpkg* will check if a previous version already exists in the system. If so, the package will be upgraded to the new version. If not, a fresh copy will be installed.

***
# Dealing with Dependencies:

More often than not, a package may depend on others to work as intended. For example, an image editor may need libraries to open *JPEG* files, or another utility may need a widget toolkit like *Qt* or *GTK* for its user interface.

dpkg will check if those dependencies are installed on your system, and will fail to install the package if they are not. In this case, dpkg will list which packages are missing. However it cannot solve dependencies by itself. It is up to the user to find the *.deb* packages with the corresponding dependencies and install them.

>[!example] In the example below, the user tries to install the *OpenShot* video editor package, but some dependencies were missing:
>```bash
>dpkg -i openshot-qt_2.4.3+dfsg1-1_all.deb
>
>(Reading database ... 269630 files and directories currently installed.)
>Preparing to unpack openshot-qt_2.4.3+dfsg1-1_all.deb ...
>Unpacking openshot-qt (2.4.3+dfsg1-1) over (2.4.3+dfsg1-1) ...
>dpkg: dependency problems prevent configuration of openshot-qt:
>	openshot-qt depends on fonts-cantarell; however:
>	Package fonts-cantarell is not installed.
>	openshot-qt depends on python3-openshot; however:
>	Package python3-openshot is not installed.
>	openshot-qt depends on python3-pyqt5; however:
>	Package python3-pyqt5 is not installed.
>	openshot-qt depends on python3-pyqt5.qtsvg; however:
>	Package python3-pyqt5.qtsvg is not installed.
>	openshot-qt depends on python3-pyqt5.qtwebkit; however:
>	Package python3-pyqt5.qtwebkit is not installed.
>	openshot-qt depends on python3-zmq; however:
>	Package python3-zmq is not installed.
>dpkg: error processing package openshot-qt (--install):
>	dependency problems - leaving unconfigured
>Processing triggers for mime-support (3.60ubuntu1) ...
>Processing triggers for gnome-menus (3.32.0-1ubuntu1) ...
>Processing triggers for desktop-file-utils (0.23-4ubuntu1) ...
>Processing triggers for hicolor-icon-theme (0.17-2) ...
>Processing triggers for man-db (2.8.5-2) ...
>Errors were encountered while processing:
>	openshot-qt
>```
As shown above, *OpenShot* depends on the *fonts-cantarell*, *python3-openshot*, *python3-pyqt5*, *python3-pyqt5.qtsvg*, *python3-pyqt5.qtwebkit* and *python3-zmq* packages. All of those need to be installed before the installation of *OpenShot* can succeed.

***
## Removing Packages:
To remove a package, pass the `-r` parameter to dpkg, followed by the package name. 

>[!example] For example, the following command will **remove** the *unrar* package from the system:
>```bash
>dpkg -r unrar
>
>(Reading database ... 269630 files and directories currently installed.)
>Removing unrar (1:5.6.6-2) ...
>Processing triggers for man-db (2.8.5-2) ...
>```
>
>The removal operation also runs a dependency check, and a package cannot be removed unless every other package that depends on it is also removed.
>
>If you try to do so, you will get an error message like the one below:
>```bash
>dpkg -r p7zip
>
>dpkg: dependency problems prevent removal of p7zip:
>winetricks depends on p7zip; however:
>Package p7zip is to be removed.
>p7zip-full depends on p7zip (= 16.02+dfsg-6).
>dpkg: error processing package p7zip (--remove):
>dependency problems - not removing
>Errors were encountered while processing:
p7zip
>```
You can pass multiple package names to `dpkg -r`, so they will all be removed at once.

When a package is removed, the corresponding configuration files are left on the system. If you want to *remove everything associated* with the package, use the `-P` (*purge*) option instead of  `-r`.

>[!Note:]
>You can force dpkg to install or remove a package, even if dependencies are not met, by adding the `--force` parameter like in `dpkg -i --force PACKAGENAME`. However, doing so will most likely leave the installed package, or even your system, in a broken state. Do not use `--force` unless you are absolutely sure of what you are doing.

***
## Getting Package information:

To get information about a *.deb* package, such as its *version*, *architecture*, *maintainer*, *dependencies* and *more*, use the `dpkg` command with the `-I` parameter, followed by the filename of the package you want to inspect.

>[!example]
>```bash
>dpkg -I google-chrome-stable_current_amd64.deb
>
>new Debian package, version 2.0.
>size 59477810 bytes: control archive=10394 bytes.
>1222 bytes, 13 lines control
>16906 bytes, 457 lines * postinst #!/bin/sh
>12983 bytes, 344 lines * postrm #!/bin/sh
>1385 bytes, 42 lines * prerm #!/bin/sh
>Package: google-chrome-stable
>Version: 76.0.3809.100-1
>Architecture: amd64
>Maintainer: Chrome Linux Team <chromium-dev@chromium.org>
>Installed-Size: 205436
>Pre-Depends: dpkg (>= 1.14.0)
>Depends: ca-certificates, fonts-liberation, libappindicator3-1, libasound2 (>= 1.0.16),
>libatk-bridge2.0-0 (>= 2.5.3), libatk1.0-0 (>= 2.2.0), libatspi2.0-0 (>= 2.9.90), libc6 (>=
>2.16), libcairo2 (>= 1.6.0), libcups2 (>= 1.4.0), libdbus-1-3 (>= 1.5.12), libexpat1 (>= 2.0.1), libgcc1 (>= 1:3.0), libgdk-pixbuf2.0-0 (>= 2.22.0), libglib2.0-0 (>= 2.31.8),
>libgtk-3-0 (>= 3.9.10), libnspr4 (>= 2:4.9-2~), libnss3 (>= 2:3.22), libpango-1.0-0 (>=
>1.14.0), libpangocairo-1.0-0 (>= 1.14.0), libuuid1 (>= 2.16), libx11-6 (>= 2:1.4.99.1),
>libx11-xcb1, libxcb1 (>= 1.6), libxcomposite1 (>= 1:0.3-1), libxcursor1 (>> 1.1.2),
>libxdamage1 (>= 1:1.1), libxext6, libxfixes3, libxi6 (>= 2:1.2.99.4), libxrandr2 (>=
>2:1.2.99.3), libxrender1, libxss1, libxtst6, lsb-release, wget, xdg-utils (>= 1.0.2)
>Recommends: libu2f-udev
>Provides: www-browser
>Section: web
>Priority: optional
>Description: The web browser from Google
>Google Chrome is a browser that combines a minimal design with sophisticated technology to make the web faster, safer, and easier.
>```

***
## Listing Installed Packages and Package contents:

To get a **list of every package installed** on your system, use the `--get-selections` option, as in `dpkg --get-selections`. You can also get a list of every file installed by a specific package by passing the `-L PACKAGENAME` parameter to dpkg, like below.

>[!example]
>```bash
>dpkg -L unrar
>
>/.
>/usr
>/usr/bin
>/usr/bin/unrar-nonfree
>/usr/share
>/usr/share/doc
>/usr/share/doc/unrar
>/usr/share/doc/unrar/changelog.Debian.gz
>/usr/share/doc/unrar/copyright
>/usr/share/man
>/usr/share/man/man1
>/usr/share/man/man1/unrar-nonfree.1.gz
>```

***
## Finding Out which Package Owns a Specific File:
Sometimes you may need to find out which package owns a specific file in your system.

>[!example] You can do so by using the `dpkg-query` utility, followed by the `-S` parameter and the path to the file in question:
>```bash
>dpkg-query -S /usr/bin/unrar-nonfree
>
>unrar: /usr/bin/unrar-nonfree
>```

***
## Re-configuring Installed Packages:
When a package is installed there is a configuration step called post-install where a script runs to set-up everything needed for the software to run such as *permissions*, *placement* of *configuration files*, *etc*. This may also ask some questions of the user to set preferences on how the software will run.

Sometimes, due to a *corrupt* or *malformed* configuration file, you may wish to restore a package’s settings to its “*fresh*” state. Or you may wish to change the answers you gave to the initial configuration questions. To do this run the `dpkg-reconfigure` utility, followed by the package name.

This program will back-up the old configuration files, unpack the new ones in the correct directories and run the post-install script provided by the package, as if the package had been installed for the first time. 

>[!example] Try to reconfigure the *tzdata* package with the following example:
>```bash
>dpkg-reconfigure tzdata
>```
