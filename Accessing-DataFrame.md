# การเข้าถึงข้อมูลประเภท DataFrame

ข้อมูลที่ถูก import เข้ามาใน python นิยมเก็บไว้ในรูปของ DataFrame ดังนั้นการเข้าถึง DataFrame จึงเป็นสิ่งที่หลีกเลี่ยงไม่ได้หากต้องการนำข้อมูลไปใช้งานต่อ ในบทความนี้จะแนะนำแนวทางการจัดการกับ DataFrame เบื้องต้น โดยมีหัวข้อดังนี้ <br>
  
* อ่าน CSV ไฟล์จาก URL
* กำหนด index column ให้กับ dataframe
* ดึง subset ของ dataframe ออกมา 
* ดึงบาง column ของ dataframe ออกมา
* ดึงบาง row ของ dataframe ออกมา
* ดึงแค่ 1 cell ของ dataframe ออกมา

## อ่าน CSV ไฟล์จาก URL
ตัวอย่างนี้ import ข้อมูลจาก URL มาเก็บไว้ในตัวแปร `data` ซึ่งเป็นตัวแปรประเภท dataframe ด้วยคำสั่ง

``` python
import pandas as pd
url = 'https://raw.githubusercontent.com/BU-MLearning/Summer/master/income_data.csv'
data = pd.read_csv(url)
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_01.png)

เราสามารถดูขนาดของ dataframe ได้ด้วยคำสั่ง `data.shape` โดยหลังจากรันจะเห็น output เป็น `(5, 11)` ซึ่งหมายความว่า `data` มี 5 rows (แถวในแนวนอน) และ 11 columns (แถวในแนวตั้ง)  


## กำหนด index column ให้กับ dataframe
เราสามารถเลือกให้ column ใด column หนึ่งเป็น index column ได้ ซึ่ง index column จะอยู่ด้านหน้าสุดและถูกใช้อ้างอิงเวลาต้องการจะเข้าถึงข้อมูลใน dataframe ในตัวอย่างนี้กำหนดให้ State เป็น index column โดยใช้คำสั่ง
``` python
data1 = data.set_index("State", drop = False)
``` 
`drop = False` หมายถึง column `State` ยังคงปรากฎอยู่ใน dataframe แต่หากไม่ต้องการให้ `State` อยู่ใน dataframe ใช้ `drop = True`
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_03.png)

## ดึง subset ของ dataframe ออกมา

``` python
data1.loc["Alaska":"Arkansas","2005":"2007"]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_04.png)

## ดึงบาง column ของ dataframe ออกมา
ดึงออกมา 1 แถว
``` python
data1[["2005"]]
``` 
ดึงออกมา 3 แถว
``` python
data1[["2005", "2008", "2009"]]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_06.png)

สามารถหาค่าเฉลี่ย (mean) ของแต่ละ column ได้ด้วยคำสั่ง 
``` python
data1[["2005", "2008", "2009"]].mean()
``` 

## ดึงบาง row ของ dataframe ออกมา
ดึงเฉพาะ row ที่ 1 ถึง 3 ออกมา
``` python
data1[1:3]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_07.png)

ดึงเฉพาะ row ที่ชื่อ Alaska ถึงแถวที่ชื่อ California ออกมา
``` python
data1["Alaska":"California"]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_09.png)

## ดึงแค่ 1 cell ของ dataframe ออกมา
``` python
data1.loc["California","2013"]
``` 
หรือ
``` python
data1.iat[2,2]
``` 





