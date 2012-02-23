This page describes the usage of SubConvert.

## One brain, two hands
There are two versions of SubConvert: CLI one and GUI one. You can execute them as follows:

```
subconvert [options] input_files
subconvert-gui [options] [input_files]
```

GUI version provides the same functionality as the CLI version. Some functions (like ability to choose output extension) were stripped though to keep the interface clean an easy to use.

## Available options

Both GUI and CLI versions of SubConvert come with separate sets of options. You can always get the build-in help by executing following commands:

```
subconvert --help
subconvert-gui --help
```

Output of this command will give you the latest informations about all available options.

### Options format

As said, SubConvert can be invoked as following: `subconvert [options] input_files`. `input files` is a space separated list of paths to subtitle files which are about to be parsed (we call those _arguments_ or simply_args_) and `options` is a little more complex list of options. You do not have to use them at all if default values are sufficient to you (options are _optional_ after all).

Most of options (but not all) can be passed to SubConvert in one of three ways:

1. **short form**. Most options have they short form which consist of one letter preceded by dash. If it's not a boolean option (i.e. it doesn't simply enable or disable something) it is then followed by an alphanumeric phrase (variable). An example would be `subconvert -t subrip file1.txt file2.txt` which would convert _file1.txt_ and _file2.txt_ (which are of any supported subtitle type) into SubRip subtitle.  
More complex example would consist of one boolean option and one non-boolean option: `subconvert -q -t subrip file.txt` which would additionally silence SubConvert output. Boolean options **can be grouped** (but doesn't have to), so `subconvert -qA file.txt` is equal to `subconvert -q -A file.txt`. By the way: don't worry, the program is smart enough to notice that _file.txt_ in the last example is an argument.
2. **long form**. To keep things simple, since 0.9 short forms are only available for the most frequently used options and all the others must be passed with their long forms. It consists of a phrase preceded by two dashes. If it's a two or more words phrase, all spaces are replaced by dashes. Example: `subconvert --auto-fps file.txt`. Besides that the usage is exactly the same as short forms.
3. **long form _POSIX style_**. You can also write non-boolean long options with equality mark between the option name and option variable: `subconvert --extension=file_extension file.txt`.


### CLI options

### GUI options 