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

SubConvert CLI version options are divided into 3 groups: general options, file options and movie options. While _general options_ term is rather self explenatory, the other two not necessarily. _File options_ are related to output and input subtitle files parameters like encoding or format. _Movie options_, on the other hand, describe parameters that describe the corelation between movie and its' subtitles (_FPS_ (frames per second is a great example).

One note about options description: though options variables are written in CAPITAL LETTERS, you shouldn't write them that way (it's only a convention). Example: `subconvert -t microdvd file.sub`.

1. General options:

    **--version**  
    Shows SubConvert version and exits.  
    Example: `subconvert --version`

    **-h, --help**  
    Shows built-in help which describes SubConvert usage and options. It's the latest one and always up-to-dated.  
    Example: `subconvert --help`

    **-f, --force**  
    Forces all operations without asking (assumung yes). It is usually used when SubConvert is _asked_ to overwrite existing files.  
    Example: `subconvert -f file.srt`

    **-q, --quiet**  
    Silence SubConvert output to the minimum; SubConvert will only ask for user input (if no **--force** option is defined).  
    Example: `subconvert -q file.sub`

    **-g, --gui**  
    Run SubConvert in GUI mode (exact to subconvert-gui without any options).
    Example: `subconvert -g file.txt`

    **--debug**  
    Generate debug information. This is not used during normal workflow but if you are interested what's happening under the hood (or why that stupid MPlayer doesn't fetch FPS properly ;)), be welcome to use it. Just remember that sometimes it can even flood your console!  
    Example: `subconvert file.sub --debug`

2. File options:

    **-e _ENCODING_, --encoding=_ENCODING_**  
    Input file encoding. If no encoding is provided, SubConvert will try to guess it and if unsuccessfull, it will switch to _UTF-8_. For a list ov availabe encodings, see http://docs.python.org/library/codecs.html#standard-encodings.  
    Note: if you know it, it's the best to provide input encoding as it will speed up SubConvert slightly and you will avoid mistakes which sometimes can occur when SubConvert fails on guessing file encoding.  
    Example: `subconvert -e cp1251 BulgarianMovie.txt`

    **--output-encoding=_OUTPUT_ENCODING_**  
    Output file encoding. You can specify it to order SubConvert to convert file to a different encoding than the input one. By default the same encoding as the input one (either auto-detected or not) will be used. For a list ov availabe encodings, see http://docs.python.org/library/codecs.html#standard-encodings.  
    Example: `subconvert --output-encoding utf8 PolishMovie.sub`

    **-t _FORMAT_, --format=_FORMAT_**  
    Format of output subtitles. By default _subrip_ is used. For a list of formats see: [[available formats|available-formats]].  
    Example: `subconvert -t tmp file.sub`

    **-x _EXTENSION, --extension=_EXTENSION_**  
    All output formats have specified default file extension. For example, for SubRip we have _.srt_ and for MicroDVD _.txt_. If you don't like the default one, you can specify here your own (without a leading _dot_).  
    Note: the extension which is specified here will be used for all output files.  
    Example: `subconvert -x ext4 FileSystemMovie.sub`

3. Movie options:

    **--fps=_FPS_**  
    Specify movie (and also subtitles for the movie) frames per second. Default value is 25. You can provide here any number bigger than 0 and given by a finite decimal representation (_dot separated_).  
    Example: `subconvert --fps 12.3456 file.sub`

    **-A, --auto-fps**  
    Order SubConvert to use MPlayer to automatically get FPS information from a movie. The selected movie must be provieded through a **--video** parameter or must have the same filename base as subtitle file and one of the common extensions (like _.avi_, _.mp4_). Most extensions that MPlayer support are also supported (if you notice any extension that is supported by MPlayer and not by SubConvert, please report that issue).  
    Example: `subconvert -A "Margaret Thatcher Great Speeches [FR].sub"`

    **-v _MOVIE_FILE_, --video=_MOVIE_FILE_**  
    Automatically get FPS from a _MOVIE_FILE_.  
    Note: you don't have to use **--auto-fps** option when **--video** is used. Also, _MOVIE_FILE_ doesn't need to have the same basename as subtitle file.  
    Example: `subconvert --video Margaret\ Thatcher\ Great\ Speeches\ [FR].avi file.sub`

### GUI options 

1. General options:

    **--version**  
    Shows SubConvert version and exits.  
    Example: `subconvert-gui --version`

    **-h, --help**  
    Shows built-in help which describes SubConvert usage and options. It's the latest one and always up-to-dated.  
    Example: `subconvert-gui --help`

    **--debug**  
    Generate debug information. See CLI `--debug` option description for details.  
    Example: `subconvert-gui file.sub --debug`

    **--keep-logs**  
    In normal workflow SubConvert will only keep latest log for a single file. If this switch is on, older logs will be kept. Logs for individual files are available after double-click on them on the list.
    Example: `subconvert-gui --keep-logs file.txt`