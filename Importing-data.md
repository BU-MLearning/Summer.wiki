# การนำเข้าข้อมูล

การใช้ colab เพื่อทำ Machine Learning (ML) จำเป็นอย่างยิ่งที่ต้องมีการนำเข้าข้อมูล (import) เข้ามาในสภาพแวดล้อมของ colab เพราะข้อมูลถือได้ว่าเป็นจุดเริ่มต้นที่สำคัญที่สุดของการทำ ML เลยก็ว่าได้ ดังนั้นในหัวข้อนี้ จะพูดถึงวิธีการนำเข้าข้อมูล 2 แนวทาง
* นำเข้าข้อมูลที่อยู่บนเครื่อง computer หรือ notebook ของผู้ใช้ 
* นำเข้าข้อมูลที่อยู่ใน google drive ของผู้ใช้   

## ข้อมูลอยู่บน computer
1. copy&paste โค๊ดด้านล่างลงใน colab แล้วรัน
``` python
from google.colab import files
uploaded = files.upload()
```
2. จากนั้นจะเห็นปุ่มให้กดเลือกไฟล์ข้อมูลที่ต้องการ import เข้ามา (ดูรุปด้านล่าง)

 
## ข้อมูลอยู่บน google drive
1. เชื่อม google drive ของผู้ใช้ เข้ากับ Colab ด้วยการรันคำสั่งด้านล่าง 
``` python
from google.colab import drive
drive.mount('/content/gdrive')

```