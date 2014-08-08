The most simple Subconvert call contains only list of files to be opened:

```
$ subconvert [FILE [FILE ...]]
```

Above call is the most complex call that starts [[graphical interface|Graphical User Interface]] (although it also can be started without specifying any files). If you'd like to perform a quick converting task however, you have to add `-c` switch:

```
$ subconvert -c FILE [FILE ...]
```

Now there are some additional options available.

### Specify output files

```
-o FILE, --output-file FILE
```

By default Subconvert tries to overwrite subtitle files. You can change all your work to a different (or completely new) file by specifying it with `-o` option, followed by so-called [output file syntax](https://github.com/mgoral/subconvert/wiki/FAQ#what-is-the-output-file-extended-syntax). It can be as simple as a single file name, but in that case Subconvert will try to write each file to a given output file.

If output file already exists (and unless `-f` option is on), Subconvert will fall back to interactive mode and ask you what to do next (overwrite, backup, skip that file or cancel all operations).

Examples:

```
$ subconvert -c sub.srt -o sub.txt                        # results with sub.txt

$ subconvert -c sub1.srt sub2.txt -o prefix_%f.%e_suffix  # results with prefix_sub1.srt_suffix
                                                          # and prefix_sub2.txt_suffix
```

### Change subtitles format

```
-t FMT, --format FMT
```

Probably the most important Subconvert feature (the one it got its name from) is *converting* from one type of subtitles to the other one (like from Subrip to Micro DVD). While input file format is automatically detected, to change it you have to explicitly call it.

There are several available subtitle formats. Each of them has a specific code that can be used. For a list consult the [[Available formats]] page.

Examples:

```
$ subconvert -c sub.srt -t subviewer
```


### Specify or change file encoding

```
-e IN_ENC, --encoding IN_ENC
-E OUT_ENC, --reencode OUT_ENC
```

By default Subconvert will try to automatically detect subtitle encodings and keep it for output files. But detecting file encodings is quite hard (really, it is!), so it might detect it incorrectly or not detect it at all and fall back to the default one. If you'd like to force input file encoding, you can use `-e` option.

On the other hand, you might want to change the output file encoding. To do that, use `-E` option (capital "E").

Note that those two options are independent, so you can auto detect input encoding and change it to desired one. Just remember that it might be impossible to convert one encoding to another one (like Japanese to Latin), so use these options with caution.

If you are unsure about encodings you'd like to use, it's probably the best to run graphical interface and experiment with encodings to find a correct one (i.e. the one without silly characters in your subtitles).

See also: [[list of available encodings|Encodings]]

Examples:

```
$ subconvert -c -e windows-1250 -E iso-885902 sub.srt
```

**(TBD)**