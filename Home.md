# gimp-screenshot-grim-plugin

[![build result](https://build.opensuse.org/projects/home:voegelas/packages/gimp-screenshot-grim-plugin/badge.svg?type=default)](https://build.opensuse.org/package/show/home:voegelas/gimp-screenshot-grim-plugin)

This [GIMP](https://www.gimp.org/) plug-in lets the user select a region of a Wayland desktop and then creates an image from the selected region. The plug-in adds the menu item "Screenshot with grim..." to the File > Create menu.

![grafik](https://github.com/user-attachments/assets/56a9514d-f8b1-4107-87e3-46eb78255f4c)

The plug-in can be used with Wayland compositors such as [Sway](https://swaywm.org/) and [River](https://isaacfreund.com/software/river/) that support the "wlr screencopy" protocol.

The plug-in requires the command-line utilities [grim](https://gitlab.freedesktop.org/emersion/grim) and [slurp](https://github.com/emersion/slurp).

* [Debian and RPM packages](https://build.opensuse.org/package/show/home:voegelas/gimp-screenshot-grim-plugin)