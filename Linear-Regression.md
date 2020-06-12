Linear regression เป็นเทคนิคที่นิยมใช้เพื่อประมาณค่าต่างๆ เช่น ประมาณเงินเดือนของโปรแกรมเมอร์จากข้อมูลอายุการทำงาน หรือ ประมาณส่วนสูงของผู้ชายจากข้อมูลอายุ โดยหากพูดถึง linear regression จะหมายถึงการประมาณค่าจาก input ค่าเดียว แต่หากเป็น multiple linear regression ก็จะหมายถึง การประมาณค่าจาก input มากกว่า 1 ค่า<br>
  
* นำเข้าข้อมูลและไลบรารี่ที่จำเป็น
* เลือกและดึง feature ที่สนใจออกมา
* กำหนด features และ target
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
from sklearn.metrics import r2_score
import statsmodels.api as sm
``` 

## เลือก feature ที่สนใจออกมา
จากข้อมูลชุดนี้หากเราต้องการประมาณยอดขาย (sales) เมื่อกำหนดงบ TV radio และ newspaper มาให้ เราสามารถใช้เทคนิค multiple linear regression ได้ แต่บทความนี้จะพูดถึง linear regression จึงจะใช้แค่ 1 feature เท่านั้น โดยเลือก `TV` เป็น feature ที่จะนำมาใช้คู่กับ `sales` เพื่อ train โมเดล โดยสามารถ plot ข้อมูล `TV` คู่กับ `sales`เพื่อสังเกตความสัมพันธ์ก่อนในเบื้องต้น 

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

![](https://github.com/BU-MLearning/Summer/blob/master/linear_03.png)

## กำหนด feature และ target
ในที่ให้ `TV` เป็นเพียง feature และ `sales` เป็น target โดยเก็บไว้ในตัวแปร `X` และ `y` ตามลำดับ 
``` python
X = data['TV'].values.reshape(-1,1)
y = data['sales'].values.reshape(-1,1)

```
`data['TV']` เป็น array แบบ 1D ซึ่งใช้ไม่ได้กับฟังชั่น `LinearRegression.fit(X,y)` ที่ไม่ยอมรับ array แบบ 1D จึงจำเป็นต้องใช้ reshape(-1,1) เพื่อกำหนดให้ `data['TV']` กลายเป็น array แบบ 2D ที่ต้องมีจำนวน column = 1

## แบ่งข้อมูลเป็น 2 ส่วน สำหรับ train และ test
ใช้ `train_test_split()` แบ่งข้อมูลเป็น 2 ส่วน โดยข้อมูลสำหรับ train โมเดลจะถูกเก็บไว้ในตัวแปร `X_train` และ `y_train` และข้อมูลสำหรับ test จะถุกเก็บไว้ในตัวแปร `X_test` และ `y_test`
``` python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)
```
ในที่นี้ `test_size = 0.3` คือการแบ่งข้อมูลออกมา 30% จากข้อมูลทั้งหมด เพื่อนำไป test ส่วน 70% ที่เหลือจะถูกนำไป train โมเดล

## การ train โมเดล

``` python
from sklearn.linear_model import LinearRegression
reg = LinearRegression()
reg.fit(X_train, y_train)
```