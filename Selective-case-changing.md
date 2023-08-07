# Selective case changing

## Forcing lowercase file extensions

Say you have a folder of input files that need to be batch processed through a program, but this program is picky about only accepting files with lowercase extensions. Due to being copied from various different operating systems, the files have varying extension case:

<p><textarea cols="50" rows="10" readonly="readonly">
InputData_14A.dat
InputData_14B.Mta
InputData_14C.cfg
InputData_15A.dat
InputData_15B.mta
InputData_15C.cfg
InputData_16A.DAT
InputData_16B.mta
InputData_16C.cfg
InputData_17A.dat
InputData_17B.Mta
InputData_17C.cfg
InputData_18A.dat
InputData_18B.mta
InputData_18C.Cfg
InputData_19A.Dat
InputData_19B.MTA
InputData_19C.cfg
InputData_20A.dat
InputData_20B.mta
InputData_20C.cfg
InputData_21A.DAT
InputData_21B.mta
InputData_21C.cfg
InputData_22A.dat
InputData_22B.mta
InputData_22C.CFG
InputData_23A.dat
InputData_23B.mta
InputData_23C.cfg
InputData_24A.dat
InputData_24B.MTA
InputData_24C.cfg
InputData_25A.Dat
InputData_25B.mta
InputData_25C.cfg
InputData_26A.dat
InputData_26B.mta
InputData_26C.cfg
InputData_27A.Dat
InputData_27B.Mta
InputData_27C.Cfg
InputData_28A.dat
InputData_28B.mta
InputData_28C.cfg
InputData_29A.dat
InputData_29B.mta
InputData_29C.CFG
InputData_30A.dat
InputData_30B.mta
InputData_30C.cfg
InputData_31A.dat
InputData_31B.mta
InputData_31C.cfg
InputData_32A.DAT
InputData_32B.MTA
InputData_32C.cfg
InputData_33A.Dat
InputData_33B.mta
InputData_33C.cfg
InputData_34A.dat
InputData_34B.mta
InputData_34C.Cfg
InputData_35A.dat
InputData_35B.mta
InputData_35C.CFG
InputData_36A.dat
InputData_36B.Mta
InputData_36C.cfg
InputData_37A.dat
InputData_37B.mta
InputData_37C.cfg
InputData_38A.Dat
InputData_38B.MTA
InputData_38C.cfg
InputData_39A.Dat
InputData_39B.mta
InputData_39C.cfg
InputData_40A.dat
InputData_40B.mta
InputData_40C.cfg
InputData_41A.dat
InputData_41B.mta
InputData_41C.Cfg
InputData_42A.DAT
InputData_42B.mta
InputData_42C.cfg
InputData_43A.dat
InputData_43B.Mta
InputData_43C.cfg
</textarea></p>

We could solve this problem by using a filter to only display one extension at a time, then matching and replacing it with a lowercase version, but _RegexRenamer_ provides an easier way: selective case changing.


**Step 1**: In _RegexRenamer_, browse to the folder containing the files (make sure the option _Preserve file extension_ is unchecked).

* The files will be displayed in the file list.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/84850035-dccb-4a1a-bcd3-6468ef67692c)

**Step 2**: In the _Change Case_ menu, select _Lowercase_.

* _RegexRenamer_ fills in the empty Match & Replace fields with `.*` (match everything) & `$0` (replace with itself).
* This results in all files being matched (turning blue) and lowercased in the preview column.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/c548d0a0-c8c4-4c7b-8cce-4b2ed434c6d6)

**Step 3**: Change the default match pattern to: `\.\w+$` (at the end of the line (`$`) match an actual dot (`\.`) followed by one or more (`+`) word characters (`\w`)).

* Now only the file extension will be matched and have its case changed, the rest of the filename remains unchanged.
* Note that where the original extension was already lowercase the preview column isn’t highlighted (as the file won’t be renamed).

![image](https://github.com/joshg253/RegexRenamer/assets/297115/a0b831cb-e76a-4551-a166-4e5d0eca05d8)

**Note: **We could have used a more complex match pattern (or regex filter) to just match the extensions containing uppercase characters (eg, `\.\w*[A-Z]\w*$`). However as you can see above, _RegexRenamer_ will ignore files that result in the same filename, so the end result is the same.

**Step 4**: Click the _Rename_ button to apply the changes.

* The files are renamed and the regex fields are reset.

![image](https://github.com/joshg253/RegexRenamer/assets/297115/43cbd160-1e7d-4a75-80fc-0e566722baa8)

Now all the files have lowercase extensions:

<p><textarea cols="50" rows="10" readonly="readonly">
InputData_14A.dat
InputData_14B.Mta
InputData_14C.cfg
InputData_15A.dat
InputData_15B.mta
InputData_15C.cfg
InputData_16A.DAT
InputData_16B.mta
InputData_16C.cfg
InputData_17A.dat
InputData_17B.Mta
InputData_17C.cfg
InputData_18A.dat
InputData_18B.mta
InputData_18C.Cfg
InputData_19A.Dat
InputData_19B.MTA
InputData_19C.cfg
InputData_20A.dat
InputData_20B.mta
InputData_20C.cfg
InputData_21A.DAT
InputData_21B.mta
InputData_21C.cfg
InputData_22A.dat
InputData_22B.mta
InputData_22C.CFG
InputData_23A.dat
InputData_23B.mta
InputData_23C.cfg
InputData_24A.dat
InputData_24B.MTA
InputData_24C.cfg
InputData_25A.Dat
InputData_25B.mta
InputData_25C.cfg
InputData_26A.dat
InputData_26B.mta
InputData_26C.cfg
InputData_27A.Dat
InputData_27B.Mta
InputData_27C.Cfg
InputData_28A.dat
InputData_28B.mta
InputData_28C.cfg
InputData_29A.dat
InputData_29B.mta
InputData_29C.CFG
InputData_30A.dat
InputData_30B.mta
InputData_30C.cfg
InputData_31A.dat
InputData_31B.mta
InputData_31C.cfg
InputData_32A.DAT
InputData_32B.MTA
InputData_32C.cfg
InputData_33A.Dat
InputData_33B.mta
InputData_33C.cfg
InputData_34A.dat
InputData_34B.mta
InputData_34C.Cfg
InputData_35A.dat
InputData_35B.mta
InputData_35C.CFG
InputData_36A.dat
InputData_36B.Mta
InputData_36C.cfg
InputData_37A.dat
InputData_37B.mta
InputData_37C.cfg
InputData_38A.Dat
InputData_38B.MTA
InputData_38C.cfg
InputData_39A.Dat
InputData_39B.mta
InputData_39C.cfg
InputData_40A.dat
InputData_40B.mta
InputData_40C.cfg
InputData_41A.dat
InputData_41B.mta
InputData_41C.Cfg
InputData_42A.DAT
InputData_42B.mta
InputData_42C.cfg
InputData_43A.dat
InputData_43B.Mta
InputData_43C.cfg
</textarea></p>
