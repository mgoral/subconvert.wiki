Subconvert supports various of subtitle formats. This page describes how to. There is also more detailed description of each format on their separate pages.

Subconvert will automatically detect a subtitle format in a given subtitle file. When you want to specify the output format, you have to use ```**-t**``` or ```**--format**``` switch, followed by a proper format name (which is **case sensitive** but on the other hand **we always use lower case**). For example: ```subconvert -t mpl2 SubRipSubtitles.srt``` will produce MPL2 output subtitles. If you don't provide any format, SubConvert will use SubRip as default.

# Allowed Subconvert formats:

* [[subrip|SubRip]]
* [[microdvd|MicroDVD]]
* [[mpl2|MPL2]]
* [[subviewer|Subviewer]]
* [[tmp|TMP]]