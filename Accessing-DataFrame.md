# การเข้าถึงข้อมูลประเภท DataFrame

ข้อมูลที่ถูก import เข้ามาใน python นิยมเก็บไว้ในรูปของ DataFrame ดังนั้นการเข้าถึง DataFrame จึงเป็นสิ่งที่หลีกเลี่ยงไม่ได้หากต้องการนำข้อมูลไปใช้งานต่อ ในบทความนี้จะแนะนำแนวทางการจัดการกับ DataFrame เบื้องต้น โดยมีหัวข้อดังนี้ <br>
  
* Reading a CSV file from a URL
* Assigning an index column to a dataframe
* Extracting a subset of a dataframe 
* Extracting a column of a dataframe
* Extracting a row of a dataframe
* Extracting specific columns of a dataframe
* Extracting specific rows of a dataframe
* Extracting a single cell from a dataframe
* Position based indexing

## Reading a CSV file from a URL
``` python
import pandas as pd
url = 'https://raw.githubusercontent.com/BU-MLearning/Summer/master/income_data.csv'
data = pd.read_csv(url)
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_01.png)

## Assigning an index column to a dataframe

``` python
data1 = data.set_index("State", drop = False)
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_03.png)

## Extracting a subset of a dataframe

``` python
data1.loc["Alaska":"Arkansas","2005":"2007"]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_04.png)

## Extracting column(s) of a dataframe
1. ดึงออกมา 1 แถว ใช้คำสั่ง `data1[["2005"]]` หรือ `data1[['2005']]`

2. ดึงออกมา 3 แถว ใช้คำสั่ง `data1[["2005", "2008", "2009"]]` หรือ `data1[['2005', '2008', '2009']]`
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_05.png)



