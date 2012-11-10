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
{0}{25}This is first subtitle.

{26}{37}
This is a simple Micro DVD file|which has more than one line.
```

## Notes:
* SubConvert format name: microdvd
* Default file extension: sub
* Format type: frame
* Text formatting: yes. Markers at the beginning of subtitle line indicate formatting for a whole subtitle. Subconvert supports three of them: {y:i}italics, {y:b}bold, {y:u}underline. They can be combined.