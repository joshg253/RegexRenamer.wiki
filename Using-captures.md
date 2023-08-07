Using captures

Converting logfile dates

Say you have a webserver that produces access logs of all the hits on your site, with every day being a new file in the format: `accesslog.`_`ddmmyyyy`_`.txt`. Over time you have accumulated a large number of these files:

<p><textarea cols="50" rows="10" readonly="readonly">
accesslog.17112006.txt
accesslog.18112006.txt
accesslog.19112006.txt
accesslog.20112006.txt
accesslog.21112006.txt
accesslog.22112006.txt
accesslog.23112006.txt
accesslog.24112006.txt
accesslog.25112006.txt
accesslog.26112006.txt
accesslog.27112006.txt
accesslog.28112006.txt
accesslog.29112006.txt
accesslog.30112006.txt
accesslog.01122006.txt
accesslog.02122006.txt
accesslog.03122006.txt
accesslog.04122006.txt
accesslog.05122006.txt
accesslog.06122006.txt
accesslog.07122006.txt
accesslog.08122006.txt
accesslog.09122006.txt
accesslog.10122006.txt
accesslog.11122006.txt
accesslog.12122006.txt
accesslog.13122006.txt
accesslog.14122006.txt
accesslog.15122006.txt
accesslog.16122006.txt
accesslog.17122006.txt
accesslog.18122006.txt
accesslog.19122006.txt
accesslog.20122006.txt
accesslog.21122006.txt
accesslog.22122006.txt
accesslog.23122006.txt
accesslog.24122006.txt
accesslog.25122006.txt
accesslog.26122006.txt
accesslog.27122006.txt
accesslog.28122006.txt
accesslog.29122006.txt
accesslog.30122006.txt
accesslog.31122006.txt
accesslog.01012007.txt
accesslog.02012007.txt
accesslog.03012007.txt
accesslog.04012007.txt
accesslog.05012007.txt
accesslog.06012007.txt
accesslog.07012007.txt
accesslog.08012007.txt
accesslog.09012007.txt
accesslog.10012007.txt
accesslog.11012007.txt
accesslog.12012007.txt
accesslog.13012007.txt
accesslog.14012007.txt
accesslog.15012007.txt
accesslog.16012007.txt
accesslog.17012007.txt
accesslog.18012007.txt
accesslog.19012007.txt
accesslog.20012007.txt
accesslog.21012007.txt
accesslog.22012007.txt
accesslog.23012007.txt
accesslog.24012007.txt
accesslog.25012007.txt
accesslog.26012007.txt
accesslog.27012007.txt
accesslog.28012007.txt
accesslog.29012007.txt
accesslog.30012007.txt
accesslog.31012007.txt
accesslog.01022007.txt
accesslog.02022007.txt
accesslog.03022007.txt
accesslog.04022007.txt
accesslog.05022007.txt
accesslog.06022007.txt
accesslog.07022007.txt
accesslog.08022007.txt
accesslog.09022007.txt
accesslog.10022007.txt
accesslog.11022007.txt
accesslog.12022007.txt
accesslog.13022007.txt
accesslog.14022007.txt
</textarea></p>

Unfortunately, Windows Explorer decides to sort these files alphanumerically, which makes them difficult to navigate in date order:

<p><textarea cols="50" rows="10" readonly="readonly">
accesslog.01012007.txt
accesslog.01022007.txt
accesslog.01122006.txt
accesslog.02012007.txt
accesslog.02022007.txt
accesslog.02122006.txt
accesslog.03012007.txt
accesslog.03022007.txt
accesslog.03122006.txt
accesslog.04012007.txt
accesslog.04022007.txt
accesslog.04122006.txt
accesslog.05012007.txt
accesslog.05022007.txt
accesslog.05122006.txt
accesslog.06012007.txt
accesslog.06022007.txt
accesslog.06122006.txt
accesslog.07012007.txt
accesslog.07022007.txt
accesslog.07122006.txt
accesslog.08012007.txt
accesslog.08022007.txt
accesslog.08122006.txt
accesslog.09012007.txt
accesslog.09022007.txt
accesslog.09122006.txt
accesslog.10012007.txt
accesslog.10022007.txt
accesslog.10122006.txt
accesslog.11012007.txt
accesslog.11022007.txt
accesslog.11122006.txt
accesslog.12012007.txt
accesslog.12022007.txt
accesslog.12122006.txt
accesslog.13012007.txt
accesslog.13022007.txt
accesslog.13122006.txt
accesslog.14012007.txt
accesslog.14022007.txt
accesslog.14122006.txt
accesslog.15012007.txt
accesslog.15122006.txt
accesslog.16012007.txt
accesslog.16122006.txt
accesslog.17012007.txt
accesslog.17112006.txt
accesslog.17122006.txt
accesslog.18012007.txt
accesslog.18112006.txt
accesslog.18122006.txt
accesslog.19012007.txt
accesslog.19112006.txt
accesslog.19122006.txt
accesslog.20012007.txt
accesslog.20112006.txt
accesslog.20122006.txt
accesslog.21012007.txt
accesslog.21112006.txt
accesslog.21122006.txt
accesslog.22012007.txt
accesslog.22112006.txt
accesslog.22122006.txt
accesslog.23012007.txt
accesslog.23112006.txt
accesslog.23122006.txt
accesslog.24012007.txt
accesslog.24112006.txt
accesslog.24122006.txt
accesslog.25012007.txt
accesslog.25112006.txt
accesslog.25122006.txt
accesslog.26012007.txt
accesslog.26112006.txt
accesslog.26122006.txt
accesslog.27012007.txt
accesslog.27112006.txt
accesslog.27122006.txt
accesslog.28012007.txt
accesslog.28112006.txt
accesslog.28122006.txt
accesslog.29012007.txt
accesslog.29112006.txt
accesslog.29122006.txt
accesslog.30012007.txt
accesslog.30112006.txt
accesslog.30122006.txt
accesslog.31012007.txt
accesslog.31122006.txt
</textarea></p>

Using captures we can easily rename these files to a year-month-day format, which will be sorted correctly.

**Step 1**: In _RegexRenamer_, browse to the folder containing the files.

* The files will be displayed in the file list.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/65b11ddf-e255-4047-b7dc-5229d84b0565)

CLICK TO ENLARGE

**Step 2**: Type the following regex in the Match field: `(\d\d)(\d\d)(\d\d\d\d)` (match and capture two digits (day), two digits (month), and four digits (year)).

* The files will be highlighted blue to indicate they match.
* The numbers will be removed from the filename in the preview column (as currently we’re replacing them with nothing).
* Each preview filename will be highlighted red because at the moment they are not unique.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/11aaa7bf-af9c-4185-a1fe-7a806e2d8035)

CLICK TO ENLARGE

**Step 3**: Type the following replace pattern in the Replace field: `$3-$2-$1` (replace the numbers matched above with the contents of capture #3 (year), followed by a dash, followed by capture #2 (month), dash, and capture #1 (day)).

* The preview column will now contain the new filenames.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/7bad5a32-e881-45b6-b016-3f89f46ce595)

CLICK TO ENLARGE

**Step 4**: Click the Rename button to apply the changes.

* The files are renamed and the regex fields are reset.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/24202fc9-abde-43fd-bd29-dcd962dd667f)

CLICK TO ENLARGE

Now when you view the files in Windows Explorer they are sorted correctly:
<p><textarea cols="50" rows="10" readonly="readonly">
accesslog.2006-11-17.txt
accesslog.2006-11-18.txt
accesslog.2006-11-19.txt
accesslog.2006-11-20.txt
accesslog.2006-11-21.txt
accesslog.2006-11-22.txt
accesslog.2006-11-23.txt
accesslog.2006-11-24.txt
accesslog.2006-11-25.txt
accesslog.2006-11-26.txt
accesslog.2006-11-27.txt
accesslog.2006-11-28.txt
accesslog.2006-11-29.txt
accesslog.2006-11-30.txt
accesslog.2006-12-01.txt
accesslog.2006-12-02.txt
accesslog.2006-12-03.txt
accesslog.2006-12-04.txt
accesslog.2006-12-05.txt
accesslog.2006-12-06.txt
accesslog.2006-12-07.txt
accesslog.2006-12-08.txt
accesslog.2006-12-09.txt
accesslog.2006-12-10.txt
accesslog.2006-12-11.txt
accesslog.2006-12-12.txt
accesslog.2006-12-13.txt
accesslog.2006-12-14.txt
accesslog.2006-12-15.txt
accesslog.2006-12-16.txt
accesslog.2006-12-17.txt
accesslog.2006-12-18.txt
accesslog.2006-12-19.txt
accesslog.2006-12-20.txt
accesslog.2006-12-21.txt
accesslog.2006-12-22.txt
accesslog.2006-12-23.txt
accesslog.2006-12-24.txt
accesslog.2006-12-25.txt
accesslog.2006-12-26.txt
accesslog.2006-12-27.txt
accesslog.2006-12-28.txt
accesslog.2006-12-29.txt
accesslog.2006-12-30.txt
accesslog.2006-12-31.txt
accesslog.2007-01-01.txt
accesslog.2007-01-02.txt
accesslog.2007-01-03.txt
accesslog.2007-01-04.txt
accesslog.2007-01-05.txt
accesslog.2007-01-06.txt
accesslog.2007-01-07.txt
accesslog.2007-01-08.txt
accesslog.2007-01-09.txt
accesslog.2007-01-10.txt
accesslog.2007-01-11.txt
accesslog.2007-01-12.txt
accesslog.2007-01-13.txt
accesslog.2007-01-14.txt
accesslog.2007-01-15.txt
accesslog.2007-01-16.txt
accesslog.2007-01-17.txt
accesslog.2007-01-18.txt
accesslog.2007-01-19.txt
accesslog.2007-01-20.txt
accesslog.2007-01-21.txt
accesslog.2007-01-22.txt
accesslog.2007-01-23.txt
accesslog.2007-01-24.txt
accesslog.2007-01-25.txt
accesslog.2007-01-26.txt
accesslog.2007-01-27.txt
accesslog.2007-01-28.txt
accesslog.2007-01-29.txt
accesslog.2007-01-30.txt
accesslog.2007-01-31.txt
accesslog.2007-02-01.txt
accesslog.2007-02-02.txt
accesslog.2007-02-03.txt
accesslog.2007-02-04.txt
accesslog.2007-02-05.txt
accesslog.2007-02-06.txt
accesslog.2007-02-07.txt
accesslog.2007-02-08.txt
accesslog.2007-02-09.txt
accesslog.2007-02-10.txt
accesslog.2007-02-11.txt
accesslog.2007-02-12.txt
accesslog.2007-02-13.txt
accesslog.2007-02-14.txt
</textarea></p>