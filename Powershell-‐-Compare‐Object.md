測試環境為 Windows10 Pro (Version :1809 , Build :17763)

Powershell 指令 Compare-Object - 用來比較兩個 objects ,直接來看範例.

參考文章 - https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/compare-object?view=powershell-6

比較兩個文字檔
```bash
PS C:\Users\ben> type C:\Users\ben\Temp1.txt
Staff & Project
LOAD DATA INFILE '/tmp/Agu1.csv'
INTO TABLE astl.dms
FIELDS TERMINATED BY ','
ENCLOSED BY '"' LINES
TERMINATED BY '\n' (site , dept , fun , name , project ) ;
```
```bash
PS C:\Users\ben> type C:\Users\ben\Temp2.txt
Staff & Project
LOAD DATA INFILE '/tmp/Agu2.csv'
INTO TABLE astl.dms
FIELDS TERMINATED BY ','
ENCLOSED BY '"' LINES
TERMINATED BY '\n' (site , dept , fun , name , project ) ;
```

比較時需要兩個指定檔案的參數 ReferenceObject 與 DifferenceObject.
```bash
PS C:\Users\ben> Compare-Object -ReferenceObject $(Get-Content -Path C:\Users\ben\Temp1.txt) -DifferenceObject $(Get-Content -Path C:\Users\ben\Temp2.txt)

InputObject                       SideIndicator
-----------                       -------------
LOAD DATA INFILE '/tmp/Agu2.csv'  =>
LOAD DATA INFILE '/tmp/Agu1.csv'  <=
```

比較結果會使用
&lt;= 指出該行出現在 Reference Object (與 Difference Object 不同).
=&gt; 指出該行出現在 Difference Object (與 Reference Object 不同).
== 指出該行出現在 Reference Object 與 Difference Object (代表相同,預設不顯示,需使用 IncludeEqual parameter 參數,如下範例).

```bash
PS C:\Users\ben> Compare-Object -ReferenceObject $(Get-Content -Path C:\Users\ben\Temp1.txt) -DifferenceObject $(Get-Content -Path C:\Users\ben\Temp2.txt) -IncludeEqual

InputObject                                                SideIndicator
-----------                                                -------------
Staff & Project                                            ==
INTO TABLE astl.dms                                        ==
FIELDS TERMINATED BY ','                                   ==
ENCLOSED BY '"' LINES                                      ==
TERMINATED BY '\n' (site , dept , fun , name , project ) ; ==
LOAD DATA INFILE '/tmp/Agu2.csv'                           =>
LOAD DATA INFILE '/tmp/Agu1.csv'                           <=
```