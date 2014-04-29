1. [There are no icons in menus or context menus. How to fix it?](https://github.com/mgoral/subconvert/wiki/FAQ#there-are-no-icons-in-menus-or-context-menus-how-to-fix-it)

#### **There are no icons in menus or context menus. How to fix it?**

It looks like it's Qt issue (fixed for Qt5, but there are some other issues with that version). Qt doesn't search for icon themes specified in `~/.gtkrc-2.0` and it falls back to `hicolor` icon theme which usually doesn't contain needed icons. Easy hack/fix for this is to create a symlink for your icons theme:

```
$ cd ~/.icons
$ ln -s YOUR_THEME hicolor
```