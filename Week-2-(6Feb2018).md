## Source Code Version Control
```
1. save file เป็น version 
-> มันไม่ได้จดว่าอะไรเปลี่ยนตรงไหน 
(-) ย้ายลำบาก ถ้าไฟล์พวกนั้นพังไปจะแก้ยังไง
(-) ยังหาจุดรวมกันไม่ได้ มีโอกาสทับกัน
```
```
2. SVN (Centralize)
-> ตั้ง server ขึ้นมาอันนึง เอา file ใส่ server มี protocol control การเข้าถึง มี commit log 
(-) server ล่ม ต้องต่อ internet
```
```
3.GIT (Distributed)
-> Linus เป็นคนคิด Linux & GIT คิดขึ้นมาเพราะจะแก้ปัญหา version 
 3.1 GIT Clone มาทั้ง repo คือ copy มาทั้ง repo เลย
  เป็น protocol git ด้วย มี master(server ก็ได้) ใครเป็น master ก็ได้
 3.2 Edit
 3.3 GIT commit -> เราแก้อะไรไปบ้างใส่ commit log ได้ 
  (+)เวลาถอยเราจะรู้ว่ามันจะเปลี่ยนแปลงยังไง
 3.4 GIT push -> ดันกลับไปที่ master
 3.5 GIT Pull -> ดึงตัวที่ update ลงมา 
```
