Linear regression เป็นเทคนิคที่นิยมใช้เพื่อประมาณค่าต่างๆ เช่น ประมาณเงินเดือนของโปรแกรมเมอร์จากข้อมูลอายุการทำงาน หรือ ประมาณส่วนสูงของผู้ชายจากข้อมูลอายุ โดยหากพูดถึง linear regression จะหมายถึงการประมาณค่าจาก input ค่าเดียว แต่หากเป็น multiple linear regression ก็จะหมายถึง การประมาณค่าจาก input มากกว่า 1 ค่า<br>
  
* นำเข้าข้อมูลและไลบรารี่ที่จำเป็น
* เลือกและดึง feature ที่สนใจออกมา
* แบ่งข้อมูลเป็น 2 ส่วน สำหรับ train และ test
* การ train โมเดล
* การ test ประสิทธิภาพของโมเดล
* การนำโมเดลไปใช้งาน

## นำเข้าข้อมูล
ตัวอย่างนี้ import ข้อมูลจาก URL โดยข้อมูลนี้คือยอดขายสินค้า (sales) ของบริษัทหนึ่งที่มีความสัมพันธ์กับงบโฆษณาที่ลงใน ทีวี (TV) วิทยุ (radio) และหนังสือพิมพ์ (newspaper) 
``` python
import pandas as pd
url = 'https://raw.githubusercontent.com/BU-MLearning/Summer/master/advertising.csv'
data = pd.read_csv(url)
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/linear_01.png)

เราเรียก `TV` `radio` และ `newspaper` ว่า features และ เรียก `sales` ว่า target ซึ่งในข้อมูลชุดนี้มีด้วยกันทั้งหมด 4 features และ target เป็นค่าตัวเลขแบบต่อเนื่อง

จากนั้นให้ import ไลบรารี่ที่จำเป็นเข้ามา เพื่อเตรียมใช้งานในขั้นตอนต่อไป

``` python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score
import statsmodels.api as sm
``` 

## เลือก feature ที่สนใจออกมา
จากข้อมูลชุดนี้หากเราต้องการประมาณยอดขาย (sales) เมื่อกำหนดงบ TV radio และ newspaper มาให้ เราสามารถใช้เทคนิค multiple linear regression ได้ แต่บทความนี้จะพูดถึง linear regression จึงจะใช้แค่ 1 feature เท่านั้น โดยเลือก `TV` เป็น feature ที่จะนำมาใช้คู่กับ `sales` เพื่อ train โมเดล


## ดึง subset ของ dataframe ออกมา

``` python
plt.figure(figsize=(16, 8))
plt.scatter(
    data['TV'],
    data['sales'],
    c='black'
)
plt.xlabel("Money spent on TV ads ($)")
plt.ylabel("Sales ($)")
plt.show()
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_04.png)

## ดึงบาง column ของ dataframe ออกมา
ดึงออกมา 1 แถว
``` python
data1[["2005"]]
``` 
ดึงออกมา 3 แถว
``` python
data1[["2007", "2008", "2009"]]
``` 
![](https://github.com/BU-MLearning/Summer/blob/master/dataframe_06.png)

สามารถหาค่าเฉลี่ย (mean) ของแต่ละ column ได้ด้วยคำสั่ง 
``` python
data1[["2007", "2008", "2009"]].mean()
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





