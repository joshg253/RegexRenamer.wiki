# Organizing files into a folder hierarchy

When you have a large number of files (as in 10,000+) in a single folder, browsing to a specific filename is hard and Windows Explorer takes forever to load the file list and scroll through it. Say you have such a folder that contains hundreds of backup archives of user accounts:

<p><textarea cols="50" rows="10" readonly="readonly">
adams10.zip
allen31.zip
anderson46.zip
bailey16.zip
baker15.zip
barnes12.zip
bell08.zip
bennett21.zip
brooks08.zip
brown69.zip
butler78.zip
campbell81.zip
carter70.zip
clark38.zip
coleman52.zip
collins02.zip
cook76.zip
cooper08.zip
davis70.zip
edwards53.zip
evans01.zip
flores41.zip
garcia34.zip
gonzalez10.zip
gray88.zip
green12.zip
hall02.zip
harris83.zip
henderson20.zip
hernandez56.zip
hill22.zip
howard77.zip
hughes01.zip
jackson04.zip
james81.zip
jenkins10.zip
johnson84.zip
jones76.zip
kelly69.zip
king89.zip
lewis91.zip
long88.zip
lopez53.zip
martin10.zip
martinez43.zip
miller19.zip
mitchell57.zip
moore97.zip
morgan34.zip
morris44.zip
murphy95.zip
nelson53.zip
parker52.zip
patterson72.zip
perez42.zip
perry16.zip
peterson80.zip
phillips87.zip
powell02.zip
price21.zip
ramirez90.zip
reed19.zip
richardson80.zip
rivera58.zip
roberts92.zip
robinson01.zip
rodriguez40.zip
rogers81.zip
ross40.zip
sanchez47.zip
sanders33.zip
scott99.zip
simmons92.zip
smith47.zip
stewart13.zip
taylor31.zip
thomas56.zip
thompson06.zip
torres05.zip
turner81.zip
walker94.zip
ward30.zip
washington92.zip
watson70.zip
white39.zip
williams75.zip
wilson34.zip
wood54.zip
wright77.zip
young59.zip
</textarea></p>

Using the _Rename to subfolders_ feature we can easily organize these files into a folder tree based on their first three letters, making them easier to browse.


**Step 1**: In _RegexRenamer_, browse to the folder containing the files.

* The files will be displayed in the file list.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/485e5d3f-1d13-4989-8d59-06237bd3f7e4)

**Step 2**: Type the following regex in the _Match_ field: `^(((.).).)` (at the beginning of the filename (`^`), match three characters (`...`), capturing characters 1, 1-2, and 1-3 into three unnamed captures).

* The files will be highlighted blue to indicate they match, and the first three characters will be replaced with nothing.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/1ef278da-f0e9-441d-b81c-2054ac616c7a)

**Step 3**: Type the following in the Replace field: `$3\$2\$1\$0` (replace with capture #3 (char 1), a backslash, capture #2 (chars 1-2), backslash, capture #3 (chars 1-3), backslash, and the matched text to maintain the same filename.

* The preview column is updated, but highlighted red because the backslash character cannot appear in a filename.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/7628a50b-8284-4dd1-9503-6d53ad906c24)

**Step 4**: Check _Allow rename to subfolders_ in the _Options_ menu.

* Now the preview validation passes as it knows we want to use subfolders and the files change to blue.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/1fbaf6b4-0741-47b2-8f44-640111ed60f3)

**Step 5**: Click the _Rename_ button to apply the changes.

* The subfolders are created, each file is moved & renamed, and the regex fields are reset.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/45292f6f-fa91-4b40-91db-6cb44c6e9f11)

Now we have a nice folder hierarchy that is easy to navigate:

<p><textarea cols="50" rows="10" readonly="readonly">
a\ad\ada\adams10.zip
a\al\all\allen31.zip
a\an\and\anderson46.zip
b\ba\bai\bailey16.zip
b\ba\bak\baker15.zip
b\ba\bar\barnes12.zip
b\be\bel\bell08.zip
b\be\ben\bennett21.zip
b\br\bro\brooks08.zip
b\br\bro\brown69.zip
b\bu\but\butler78.zip
c\ca\cam\campbell81.zip
c\ca\car\carter70.zip
c\cl\cla\clark38.zip
c\co\col\coleman52.zip
c\co\col\collins02.zip
c\co\coo\cook76.zip
c\co\coo\cooper08.zip
d\da\dav\davis70.zip
e\ed\edw\edwards53.zip
e\ev\eva\evans01.zip
f\fl\flo\flores41.zip
g\ga\gar\garcia34.zip
g\go\gon\gonzalez10.zip
g\gr\gra\gray88.zip
g\gr\gre\green12.zip
h\ha\hal\hall02.zip
h\ha\har\harris83.zip
h\he\hen\henderson20.zip
h\he\her\hernandez56.zip
h\hi\hil\hill22.zip
h\ho\how\howard77.zip
h\hu\hug\hughes01.zip
j\ja\jac\jackson04.zip
j\ja\jam\james81.zip
j\je\jen\jenkins10.zip
j\jo\joh\johnson84.zip
j\jo\jon\jones76.zip
k\ke\kel\kelly69.zip
k\ki\kin\king89.zip
l\le\lew\lewis91.zip
l\lo\lon\long88.zip
l\lo\lop\lopez53.zip
m\ma\mar\martin10.zip
m\ma\mar\martinez43.zip
m\mi\mil\miller19.zip
m\mi\mit\mitchell57.zip
m\mo\moo\moore97.zip
m\mo\mor\morgan34.zip
m\mo\mor\morris44.zip
m\mu\mur\murphy95.zip
n\ne\nel\nelson53.zip
p\pa\par\parker52.zip
p\pa\pat\patterson72.zip
p\pe\per\perez42.zip
p\pe\per\perry16.zip
p\pe\pet\peterson80.zip
p\ph\phi\phillips87.zip
p\po\pow\powell02.zip
p\pr\pri\price21.zip
r\ra\ram\ramirez90.zip
r\re\ree\reed19.zip
r\ri\ric\richardson80.zip
r\ri\riv\rivera58.zip
r\ro\rob\roberts92.zip
r\ro\rob\robinson01.zip
r\ro\rod\rodriguez40.zip
r\ro\rog\rogers81.zip
r\ro\ros\ross40.zip
s\sa\san\sanchez47.zip
s\sa\san\sanders33.zip
s\sc\sco\scott99.zip
s\si\sim\simmons92.zip
s\sm\smi\smith47.zip
s\st\ste\stewart13.zip
t\ta\tay\taylor31.zip
t\th\tho\thomas56.zip
t\th\tho\thompson06.zip
t\to\tor\torres05.zip
t\tu\tur\turner81.zip
w\wa\wal\walker94.zip
w\wa\war\ward30.zip
w\wa\was\washington92.zip
w\wa\wat\watson70.zip
w\wh\whi\white39.zip
w\wi\wil\williams75.zip
w\wi\wil\wilson34.zip
w\wo\woo\wood54.zip
w\wr\wri\wright77.zip
y\yo\you\young59.zip
</textarea></p>
