You can install Subconvert through the install script available in the main Subconvert directory. The script will try to detect any missing [[dependencies]] and then, unless they are not fulfilled, will copy files to the correct directories in your **PREFIX** path (usually '/usr' but you can choose something else), create symbolic links, compile translations, etc.

# Available actions:
1. To install Subconvert:
```$ ./install.sh install [PREFIX]```
2. To uninstall Subconvert:
```$ ./install.sh uninstall [PREFIX]```
3. To reinstall Subconvert:
```$./install.sh reinstall [PREFIX]```
4. To check if dependencies are met (without installing or uninstalling):
```$ ./install.sh depcheck```

In all above **PREFIX** is optional. If it's not given as an argument to the install script, you will be asked to specify it later. **PREFIX** is a path where directories like 'share', 'bin', 'doc' and 'locale' reside.