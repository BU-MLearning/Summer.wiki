# การเข้าถึงข้อมูลประเภท DataFrame

ข้อมูลที่ถูก import เข้ามาใน python นิยมเก็บไว้ในรูปของ DataFrame ดังนั้นการเข้าถึง DataFrame จึงเป็นสิ่งที่หลีกเลี่ยงไม่ได้หากต้องการนำข้อมูลไปใช้งานต่อ ในบทความนี้จะแนะนำแนวทางการจัดการกับ DataFrame เบื้องต้น โดยมีหัวข้อดังนี้ <br>
  
* Reading a CSV file from a URL with pandas
* Assigning an index column to pandas dataframe
* Extracting a subset of a pandas dataframe 
* Extracting a column of a pandas dataframe
* Extracting a row of a pandas dataframe
* Extracting specific columns of a pandas dataframe
* Extracting specific rows of a pandas dataframe
* Extracting a single cell from a pandas dataframe
* Position based indexing

## Reading a CSV file from a URL with pandas
``` python
import pandas as pd
url = 'https://raw.githubusercontent.com/BU-MLearning/Summer/master/income_data.csv'
data = pd.read_csv(url)
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_01.png)

## Assigning an index column to pandas dataframe

``` python
data2 = data1.set_index("State", drop = False)
``` 

![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_02.png)
