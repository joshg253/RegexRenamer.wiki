# Archiving temporary backup files

Many editors have an auto-backup feature that will make a copy of any file you edit with `.bak` appended to the filename. Say you’ve been editing a large collection of mp3 samples, and the folder now looks like this:

<p><textarea cols="50" rows="10" readonly="readonly">
sample_0078.mp3
sample_0078.mp3.bak
sample_0343.mp3
sample_0366.mp3
sample_0805.mp3
sample_0805.mp3.bak
sample_1025.mp3
sample_1065.mp3
sample_1583.mp3
sample_1583.mp3.bak
sample_1640.mp3
sample_1663.mp3
sample_1664.mp3
sample_1664.mp3.bak
sample_1804.mp3
sample_1804.mp3.bak
sample_1816.mp3
sample_1816.mp3.bak
sample_1827.mp3
sample_1842.mp3
sample_1878.mp3
sample_1991.mp3
sample_1991.mp3.bak
sample_1997.mp3
sample_1997.mp3.bak
sample_2039.mp3
sample_2039.mp3.bak
sample_3016.mp3
sample_3314.mp3
sample_3314.mp3.bak
sample_3466.mp3
sample_3466.mp3.bak
sample_3559.mp3
sample_3559.mp3.bak
sample_3586.mp3
sample_3653.mp3
sample_3653.mp3.bak
sample_3772.mp3
sample_4045.mp3
sample_4058.mp3
sample_4145.mp3
sample_4145.mp3.bak
sample_4153.mp3
sample_4153.mp3.bak
sample_4180.mp3
sample_4180.mp3.bak
sample_4374.mp3
sample_4411.mp3
sample_4715.mp3
sample_4715.mp3.bak
sample_4755.mp3
sample_4755.mp3.bak
sample_4914.mp3
sample_5207.mp3
sample_5207.mp3.bak
sample_5216.mp3
sample_5216.mp3.bak
sample_5287.mp3
sample_5438.mp3
sample_5460.mp3
sample_6010.mp3
sample_6010.mp3.bak
sample_6032.mp3
sample_6094.mp3
sample_6365.mp3
sample_6769.mp3
sample_6769.mp3.bak
sample_6770.mp3
sample_6770.mp3.bak
sample_6868.mp3
sample_7032.mp3
sample_7389.mp3
sample_7860.mp3
sample_7860.mp3.bak
sample_7862.mp3
sample_7862.mp3.bak
sample_7943.mp3
sample_8009.mp3
sample_8009.mp3.bak
sample_8210.mp3
sample_8915.mp3
sample_8991.mp3
sample_8991.mp3.bak
sample_9252.mp3
sample_9252.mp3.bak
sample_9611.mp3
sample_9611.mp3.bak
sample_9677.mp3
sample_9722.mp3
sample_9722.mp3.bak
</textarea></p>

Before continuing editing we want to preserve these backups (to prevent them being overwritten) by moving them to another folder and renaming them back to `.mp3`. Now we could just sort the files by file type in Windows Explorer, create a new folder, select the `.bak` files, drag them to the new folder, then use RegecRenamer to replace `\.bak$`. While this would work, there’s a much easier way using the `Move/Copy` feature.


**Step 1**: In _RegexRenamer_, browse to the folder containing the files.

* The files will be displayed in the file list.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/aa3c2dc1-da22-4fba-ab04-9529099601e4)

**Step 2**: Type `\.bak$` in the _Match_ field.

* The files ending in `.bak` will be highlighted blue to indicate they match.
* The preview for each pair of files will be highlighted red because they currently conflict with each other.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/9d3b5f29-db7c-4f8a-a50c-28f63e68f628)

**Step 3**: Select _Move to..._ from the _Move/Copy_ menu.

* A dialog will be displayed prompting you to select the destination folder.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/96dd4a35-8125-4234-8c75-490bff9ac189)

**Step 4**: Browse to where you want the backup folder, click _Make New Folder_, enter the new folder name, and click _OK_.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/66f1f044-27e7-47f2-ac3b-8512d1ba8114)

* The _Move/Copy_ menu will be highlighted to indicate _Move to..._ has been selected.
* The entries in the preview column will no longer be highlighted red.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/31e9ea27-c172-4913-bce8-47c46277b0eb)

**Step 5**: Click the _Rename_ button to apply the changes.

* The files are moved to the new folder with the `.bak` removed and the regex fields are reset.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/6799e29b-aa77-46f8-ab2a-002e18cac4c7)
