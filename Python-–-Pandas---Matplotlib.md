測試環境為 CentOS 8 (虛擬機) 

Pandas 的資料可以透過 Matplotlib 來繪圖.

下面以 CSV 格式為範例.
```bash
[root@localhost ~]# cat pandas_example.csv
,Chinese,English,Math
A1,68,63,65
A2,86,92,89
A3,57,83,77
```

安裝所需模組
```bash
[root@localhost ~]# pip install pandas
[root@localhost ~]# pip install matplotlib
```

匯入模組
```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Sep 10 2021, 09:13:53)
[GCC 8.5.0 20210514 (Red Hat 8.5.0-3)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
```

透過 DataFrame 物件將 csv 檔案轉換過來.
```bash
>>> df = pd.read_csv('pandas_example.csv' , header=0, index_col=0)

>>> df
    Chinese  English  Math
A1       68       63    65
A2       86       92    89
A3       57       83    77
```

折線圖
```bash
>>> df.plot(kind='line', figsize=(5,5), title='Pandas plot line')
<AxesSubplot:title={'center':'Pandas plot line'}>
>>> plt.show()
```
<a href="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot01.png"><img src="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot01.png" alt="" width="486" height="489" class="alignnone size-full wp-image-105441" /></a>

長條圖
```bash
>>> df.plot(kind='bar', figsize=(5,5), title='Pandas plot bar')
<AxesSubplot:title={'center':'Pandas plot bar'}>
>>> plt.show()
```
<a href="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot02.png"><img src="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot02.png" alt="" width="465" height="473" class="alignnone size-full wp-image-105442" /></a>

橫條圖
```bash
>>> df.plot(kind='barh', figsize=(5,5), title='Pandas plot barh')
<AxesSubplot:title={'center':'Pandas plot barh'}>
>>> plt.show()
```
<a href="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot03.png"><img src="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot03.png" alt="" width="484" height="475" class="alignnone size-full wp-image-105449" /></a>

圓餅圖
```bash
>>> df.plot(kind='pie', figsize=(16,16), title='Pandas plot pie', subplots=True)
array([<AxesSubplot:ylabel='Chinese'>, <AxesSubplot:ylabel='English'>,
       <AxesSubplot:ylabel='Math'>], dtype=object)
>>> plt.show()
```
<a href="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot04.png"><img src="https://benjr.tw/wp-content/uploads/2023/02/matplotlib.pyplot04.png" alt="" width="1461" height="625" class="alignnone size-full wp-image-105450" /></a>