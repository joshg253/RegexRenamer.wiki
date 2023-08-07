# Renaming photos

If you have ever used a digital camera you’ll know they aren’t very creative when they name your files:

<p><textarea cols="50" rows="10" readonly="readonly">
DSCN1492.jpg
DSCN1493.jpg
DSCN1494.jpg
DSCN1495.jpg
DSCN1496.jpg
DSCN1497.jpg
DSCN1498.jpg
DSCN1499.jpg
DSCN1500.jpg
DSCN1501.jpg
DSCN1502.jpg
DSCN1503.jpg
DSCN1504.jpg
DSCN1505.jpg
DSCN1876.jpg
DSCN1877.jpg
DSCN1878.jpg
DSCN1879.jpg
DSCN1880.jpg
DSCN1881.jpg
DSCN1882.jpg
DSCN1883.jpg
DSCN1884.jpg
DSCN1885.jpg
DSCN1886.jpg
DSCN1887.jpg
DSCN1888.jpg
DSCN1889.jpg
DSCN1890.jpg
DSCN1891.jpg
DSCN1892.jpg
DSCN1893.jpg
DSCN1894.jpg
DSCN1895.jpg
DSCN2083.jpg
DSCN2084.jpg
DSCN2085.jpg
DSCN2086.jpg
DSCN2087.jpg
DSCN2088.jpg
DSCN2089.jpg
DSCN2090.jpg
DSCN2091.jpg
DSCN2092.jpg
DSCN2093.jpg
DSCN2094.jpg
DSCN2095.jpg
DSCN2096.jpg
DSCN2097.jpg
DSCN2098.jpg
DSCN2099.jpg
DSCN2100.jpg
DSCN2101.jpg
DSCN2102.jpg
DSCN2103.jpg
DSCN2104.jpg
DSCN2105.jpg
DSCN2106.jpg
DSCN2107.jpg
DSCN2108.jpg
DSCN2109.jpg
DSCN2110.jpg
DSCN2111.jpg
DSCN2112.jpg
DSCN2113.jpg
DSCN2114.jpg
DSCN2115.jpg
DSCN2116.jpg
DSCN2117.jpg
DSCN2118.jpg
DSCN2119.jpg
DSCN2120.jpg
DSCN2121.jpg
DSCN2122.jpg
DSCN2123.jpg
DSCN2124.jpg
DSCN2125.jpg
DSCN2126.jpg
DSCN2127.jpg
DSCN2128.jpg
DSCN2129.jpg
DSCN2130.jpg
DSCN2131.jpg
DSCN2132.jpg
DSCN2133.jpg
DSCN2134.jpg
DSCN2135.jpg
DSCN2136.jpg
DSCN2137.jpg
DSCN2138.jpg
</textarea></p>

Using _RegexRenamer_ we can easily change these into something more descriptive and apply a sensible numbering scheme.


**Step 1**: In _RegexRenamer_, browse to the folder containing the files.

* The files will be displayed in the file list.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/6f125132-a554-46cf-b375-bea1e1760162)

**Step 2**: As we only want to operate on the filename and not the extension, select _Preserve file extension_ from the _Options_ menu.

* The file extensions will be hidden in the file list and the match pattern will only be applied against this part of the filename.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/abdddc00-586f-413f-b0fd-8e03d42b518c)

**Step 3**: Type the following pattern in the _Match_ field: `.*` (match everything).

* The files will be highlighted blue to indicate they match, but the preview column will remain unchanged (as currently we’re replacing everything with nothing, which means the file won't be renamed).

![image](https://github.com/joshg253/RegexRenamer/assets/297115/6ff82117-b22a-4656-955c-becaa55efba7)

**Step 4**: Type the following text in the _Replace_ field: `David's 10th Birthday $#` (where `$#` means "insert number sequence here").

* The preview column will now contain the new filenames with the default numbering settings.
* Note the order is still the same as the original filenames.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/d20cfca6-fdf5-4eac-b273-ee210d7f2fd2)

**Step 5**: If you want you can configure the number sequence using the _Numbering_ menu. We’ll just use the defaults (start at 1, pad to 3 digits, increment by 1, don't ever reset the sequence).

![image](https://github.com/joshg253/RegexRenamer/assets/297115/e9943c29-f39b-40f1-9f66-b1329999b2eb)

**Step 6**: Click the _Rename_ button to apply the changes.

* The files are renamed and the regex fields are reset.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/034dee40-3baf-4084-af8f-bfe405eaf855)

* The filenames now make a lot more sense and are numbered correctly:

<p><textarea cols="50" rows="10" readonly="readonly">
David's 10th Birthday 001.jpg
David's 10th Birthday 002.jpg
David's 10th Birthday 003.jpg
David's 10th Birthday 004.jpg
David's 10th Birthday 005.jpg
David's 10th Birthday 006.jpg
David's 10th Birthday 007.jpg
David's 10th Birthday 008.jpg
David's 10th Birthday 009.jpg
David's 10th Birthday 010.jpg
David's 10th Birthday 011.jpg
David's 10th Birthday 012.jpg
David's 10th Birthday 013.jpg
David's 10th Birthday 014.jpg
David's 10th Birthday 015.jpg
David's 10th Birthday 016.jpg
David's 10th Birthday 017.jpg
David's 10th Birthday 018.jpg
David's 10th Birthday 019.jpg
David's 10th Birthday 020.jpg
David's 10th Birthday 021.jpg
David's 10th Birthday 022.jpg
David's 10th Birthday 023.jpg
David's 10th Birthday 024.jpg
David's 10th Birthday 025.jpg
David's 10th Birthday 026.jpg
David's 10th Birthday 027.jpg
David's 10th Birthday 028.jpg
David's 10th Birthday 029.jpg
David's 10th Birthday 030.jpg
David's 10th Birthday 031.jpg
David's 10th Birthday 032.jpg
David's 10th Birthday 033.jpg
David's 10th Birthday 034.jpg
David's 10th Birthday 035.jpg
David's 10th Birthday 036.jpg
David's 10th Birthday 037.jpg
David's 10th Birthday 038.jpg
David's 10th Birthday 039.jpg
David's 10th Birthday 040.jpg
David's 10th Birthday 041.jpg
David's 10th Birthday 042.jpg
David's 10th Birthday 043.jpg
David's 10th Birthday 044.jpg
David's 10th Birthday 045.jpg
David's 10th Birthday 046.jpg
David's 10th Birthday 047.jpg
David's 10th Birthday 048.jpg
David's 10th Birthday 049.jpg
David's 10th Birthday 050.jpg
David's 10th Birthday 051.jpg
David's 10th Birthday 052.jpg
David's 10th Birthday 053.jpg
David's 10th Birthday 054.jpg
David's 10th Birthday 055.jpg
David's 10th Birthday 056.jpg
David's 10th Birthday 057.jpg
David's 10th Birthday 058.jpg
David's 10th Birthday 059.jpg
David's 10th Birthday 060.jpg
David's 10th Birthday 061.jpg
David's 10th Birthday 062.jpg
David's 10th Birthday 063.jpg
David's 10th Birthday 064.jpg
David's 10th Birthday 065.jpg
David's 10th Birthday 066.jpg
David's 10th Birthday 067.jpg
David's 10th Birthday 068.jpg
David's 10th Birthday 069.jpg
David's 10th Birthday 070.jpg
David's 10th Birthday 071.jpg
David's 10th Birthday 072.jpg
David's 10th Birthday 073.jpg
David's 10th Birthday 074.jpg
David's 10th Birthday 075.jpg
David's 10th Birthday 076.jpg
David's 10th Birthday 077.jpg
David's 10th Birthday 078.jpg
David's 10th Birthday 079.jpg
David's 10th Birthday 080.jpg
David's 10th Birthday 081.jpg
David's 10th Birthday 082.jpg
David's 10th Birthday 083.jpg
David's 10th Birthday 084.jpg
David's 10th Birthday 085.jpg
David's 10th Birthday 086.jpg
David's 10th Birthday 087.jpg
David's 10th Birthday 088.jpg
David's 10th Birthday 089.jpg
David's 10th Birthday 090.jpg
</textarea></p>
