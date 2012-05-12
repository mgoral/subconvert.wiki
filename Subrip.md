# SubRip

## Looks like:

```
0
00:00:00,000 --> 00:00:00,850
This is first subtitle.

1
00:00:01,000 --> 00:00:03,549
This is a simple Sub Rip file
which has more than one line.
```

Subtitle blocks are separated by an empty line (\n, \r\n or \r, depending on a platform). There is also a second type of SubRip notation available (which is much less frequently met):

```
0 00:00:00,000 --> 00:00:00,850
This is first subtitle.

1 00:00:01,000 --> 00:00:03,549
This is a simple Sub Rip file
which has more than one line.
```

## Notes:
* **SubConvert format name: subrip**
* Default file extension: .srt
* Format type: time (miliseconds precision)
* Text formatting: probably not supported officially by a subtitle standard but most of applications implement formatting that imitates HTML tags (\<i>Italics\</i>, \<b>Bold\</b>, \<u>Underscore\</u>). SubConvert supports this kind of text formatting.