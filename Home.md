# RegexRenamer

v1.3.1

## What is RegexRenamer?
RegexRenamer is a powerful but simple user-friendly graphical tool used to batch rename files using regular expressions. A regular expression (or regex) is simply text that contains special characters that together define a pattern that can be used to match text, in this case, filenames. Using the power of regexes it becomes easy to apply complex transformations to large groups of files that otherwise would not be possible with plain match & replace.

<details><summary>A quick example</summary>

<table>
<tr><td>

Say you are taking screenshots of an application for a tutorial and the screenshot program outputs files in the format:
```
    ...
    img00012_sshot.png
    img00012_sshot_thumbnail.png
    img00013_sshot.png
    img00013_sshot_thumbnail.png
    img00014_sshot.png
    img00014_sshot_thumbnail.png
    img00015_sshot.png
    img00015_sshot_thumbnail.png
    ...
```
You want to rename the files to something that makes more sense, such as “`tutorial.012.png`” and “`tutorial_thumbnail.012.png`”. Using _RegexRenamer_ you could apply the following regex:

Match pattern:&emsp;&ensp;`^img00(\d+)_sshot(_thumbnail)?`<br>
Replace pattern:&emsp;`tutorial$2.$1`

The match pattern means: starting at the beginning of the filename (`^`), match the text `img00`, then match one or more (`+`) digits (`\d`), then the text `_sshot`, then the optional (`?`) text `_thumbnail`. Anything matched between the round bracket `()` groups will be ‘captured’ and can be used in the replace pattern as `$1`, `$2`, etc.

The end result:
```
    ...
    tutorial.012.png
    tutorial_thumbnail.012.png
    tutorial.013.png
    tutorial_thumbnail.013.png
    tutorial.014.png
    tutorial_thumbnail.014.png
    tutorial.015.png
    tutorial_thumbnail.015.png
    ...
```

<div align="right">

[More examples](https://regexrenamer.sourceforge.net/help/examples.html)

</div>

</td></tr>
</table>

</details>


## Features
* Realtime regex validation, filename preview, conflict detection
* File filtering by glob or regex (operate on a subset of files in a directory)
* Flexible case-changing (change entire filename, or just the section matched by a regex)
* Customizable sequential numbering (set start, padding, interval, reset)
* Rename files in place, move & rename, copy & rename, backup before renaming
* Support for network drives & network paths, renaming folders
* Options to preserve file extension (only operate on filename), show/hide hidden files
* Rename into subfolders (replace “file.txt” with “subdir\file.txt”)
* Complete documentation including examples, regex tutorial & quick reference guide

<details><summary>Screenshot</summary>

| ![image](https://github.com/joshg253/RegexRenamer/assets/297115/92b2f9fe-5986-4009-98b5-ec2a9efcf859) |
| --- |

</details>

## Download
**Latest release**: v1.3.1 (13 Jun 2011)

<table><tr><td>

![image](https://github.com/joshg253/RegexRenamer/assets/297115/beccd7f2-b835-4ab6-a9be-e551a1528121)

</td><td align="right">

[RegexRenamer_Setup_v1.3.1.exe](http://prdownloads.sourceforge.net/regexrenamer/RegexRenamer_Setup_v1.3.1.exe?download)<br>(click for list of mirrors)

</td></tr></table>

<details><summary>ChangeLog</summary>

<table>
<tr><td>

```
new in v1.3.1
- fixed bug with Ctrl/AltGr modifier keys (copy/paste regex)

new in v1.3
- added letter sequences (eg, enter "A" as starting number)
- sequences now only increment for each matched file
- focus match textbox after rename operation (also Ctrl+M)
- removed splash screen, faster startup
- fixed $# replace bug
- fixed crash with old version of samba
```
<div align="right">

[Full version history](https://regexrenamer.sourceforge.net/help/version_history.html)

</div>

</td></tr>
</table>

</details>

[Older releases](http://sourceforge.net/projects/regexrenamer/files/)

## Resources
* [SourceForge project page](http://sourceforge.net/projects/regexrenamer/)
* [~~Bug Tracker~~](http://sourceforge.net/tracker/?group_id=177064&atid=879743)
* [~~Discussion Forum~~](http://sourceforge.net/forum/forum.php?forum_id=611053)

## Help Contents
* [The Interface](https://regexrenamer.sourceforge.net/help/interface.html)
* [Regular Expressions](https://regexrenamer.sourceforge.net/help/regex.html)
* [Examples](https://regexrenamer.sourceforge.net/help/examples.html)
* [Tips and Tricks](https://regexrenamer.sourceforge.net/help/tips_and_tricks.html)
* [Version history](https://regexrenamer.sourceforge.net/help/version_history.html)
