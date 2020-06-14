# การนำเข้าข้อมูล

การใช้ colab เพื่อทำ Machine Learning (ML) จำเป็นอย่างยิ่งที่ต้องนำเข้าข้อมูล (import) มาในสถาพแวดล้อมของ colab เพราะข้อมูลถือว่าเป็นจุดเริ่มต้นที่สำคัญที่สุดของการทำ ML เลยก็ว่าได้ ดังนั้นในบทความนี้จะพูดถึงวิธีการนำเข้าไฟล์ข้อมูล 3 วิธี คือ
* นำเข้าข้อมูลจาก URL
* นำเข้าข้อมูลจาก computer
* นำเข้าข้อมูลจาก google drive 

หมายเหตุ: จริงๆยังมีวิธีนำเข้าข้อมูลอีกหลากหลายวิธี เช่น [การนำเข้าข้อมูลจาก Kaggle](https://albahnsen.com/2018/07/22/how-to-download-kaggle-data-into-google-colab/) แต่ในบทความนี้จะอธิบายเพียง 3 วิธีด้านบนก่อนในเบื้องต้น

## นำเข้าข้อมูลจาก URL
1. ใช้ pandas ไปอ่านข้อมูลจาก URL และเก็บไว้ในรูปของ DataFrame

``` python
import pandas as pd
url = 'https://raw.githubusercontent.com/BU-MLearning/Summer/master/iris.csv'
data = pd.read_csv(url)
``` 
2. ลองปริ้นท์ data ออกมาดูด้วยคำสั่ง `print(data)`
![](https://github.com/BU-MLearning/Summer/blob/master/data_from_URL.png)

## นำเข้าข้อมูลที่อยู่ใน computer
1. รันคำสั่งด้านล่างใน colab
``` python
from google.colab import files
uploaded = files.upload()
```
2. จะเห็นปุ่มให้กดเลือกไฟล์ข้อมูลที่ต้องการ import เข้ามา
![](https://github.com/BU-MLearning/Summer/blob/master/upload_button.jpg)
3. เลือกไฟล์ข้อมูลที่จะอัพโหลด สมมติว่าเลือกไฟล์ที่ชื่อ `iris.csv` <br>
หมายเหตุ: `files.upload()` จะเก็บไฟล์ที่อัพโหลดไว้ในรูปของ `dictionary` ที่มีชื่อไฟล์เดียวกันกับไฟล์ต้นฉบับที่อัพโหลด ในที่นี้ก็คือ `iris.csv` 

4. ใช้ pandas เก็บข้อมูลที่ import เข้ามา ไว้ในรูปของ DataFrame

``` python
import pandas as pd
import io
train_data = pd.read_csv(io.StringIO(uploaded['iris.csv'].decode('utf-8')))
``` 
5. ลองปริ้นท์ train_data ออกมาดูด้วยคำสั่ง `print(train_data)`
![](https://github.com/BU-MLearning/Summer/blob/master/print_iris2.jpg)

## นำเข้าข้อมูลที่อยู่ใน google drive
1. เชื่อม google drive ของผู้ใช้ เข้ากับ Colab ด้วยการรันคำสั่งด้านล่าง 
``` python
from google.colab import drive
drive.mount('/content/gdrive')

```
2. คลิ๊กที่ลิ้งค์เพื่อไป copy รหัสและนำกลับมาวางในช่องที่ colab เตรียมไว้ให้ และกด Enter
![](https://github.com/BU-MLearning/Summer/blob/master/data_from_gdrive.png)

3. หลังจากการเชื่อมต่อสำเร็จจะเห็น `Mounted at /content/gdrive` <br> 
![](https://github.com/BU-MLearning/Summer/blob/master/data_from_gdrive3.png) <br>
ถึงตรงนี้เราสามารถพิมพ์คำสั่ง command line ประเภท `ls` หรือ `cd` หรือ `pwd` เพื่อทดสอบว่าเราสามารถเข้าถึง google drive ของเราได้แล้วหรือยัง เช่น พิมพ์ `ls` จะเห็น `\gdrive` ปรากฎขึ้นซึ่งก็แสดงว่า colab มองเห็นและเข้าถึง google drive ของเราได้แล้ว 

4. ใช้ pandas ไปอ่านไฟล์ข้อมูลที่อยู่ google drive ของเรา เข้ามา และเก็บช้อมูลไว้ในรูปของ DataFrame <br>
``` python
import pandas as pd
train_data = pd.read_csv('/content/gdrive/My Drive/Colab Notebooks/data/iris.csv')
```
หมายเหตุ: path ที่เก็บข้อมูล (ในที่นี้คือ `/content/gdrive/My Drive/Colab Notebooks/data/iris.csv`) ขึ้นอยู่กับแต่ละผู้ใช้ว่าเก็บไว้โฟลเดอร์ใดใน google drive ของตนเอง

5. ลองปริ้นท์ train_data ออกมาดูด้วยคำสั่ง `print(train_data)`
![](https://github.com/BU-MLearning/Summer/blob/master/data_from_gdrive4.png)
