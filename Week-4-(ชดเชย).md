```
ทำไมเทคโนโลยีต้องเชื่อมต่อกัน และต้องใช้ standard เดียวกัน?
ทำไมเราต้องใช้เวลาถึง 10 ปี ในการทำให้เซอร์วิสคุยกันได้? ทำไมเพิ่งมาทำให้มันมีมมาตรฐานเดียวกัน
- สมัยก่อนทุกภาษาเป็น open source Ex: .net java ช่วง 3-5 ปีที่ผ่านมาเพิ่งจะเปิด 
เพราะไม่เปิดซอส การพัฒนาก็เกิดขึ้นยาก 

บ.ในเมื่อก่อนไม่ค่อยจะเปิด source ให้คนอื่นดู เทคโนโลยีค่อนข้างปิด การพัฒนาต่างๆจึงยาก 
และไม่เป็นไปในรูปแบบเดียวกัน พัฒนาไปคนละทิศทางกัน เพราะยังไม่มี standard พอเข้ามาสู่ยุคใหม่ 
เริ่มมีการเปิด source code จึงเริ่มตั้ง standard 
```

**mainframe**
```
1. Mainframe [data, logic]
2. UI
ของ IBM
(-) ใหญ่ เทอะทะ ดูแลยาก ค่าใช้จ่ายสูง
(-) พกพาไม่ได้ single point of failer
(+) ข้อมูลเก็บอยู่ที่เดียว ไม่กระจัดกระจาย
(+) Business Logic เก็บที่เดียว
(+) พกพาไม่ได้
```

**Client server**
```
1. data
2. UI
ที่เล็กกว่า
ของ MS, Oracle
Logic + UI with client
Data at server
ส่งด้วย socket ของ SQL ยี่ห้อมันผูกขาด
(-) Proprietary = ใช้ของตัวเองเท่านั้นไม่ใช้ของคนอื่น / Vendor-locked
(+) เครื่องเล็กกว่า mainframe
(+) ราคาถูกกว่า จะซื้อกี่เครื่องก็ได้ recover + maintain ง่ายกว่า
(-) เชื่อมต่อ db โดยตรง ระวังตรงการเชื่อมต่อ
(-) maintain logic ยาก ต้องไปทุกที่ที่มี / low out ยาก
(-) ถ้าซื้อไปต้องใช้ภาษาของมัน เป็นการผูกขาด ซื้อพ่วงๆ มาตีตลาด IBM
```

**Internet -> HTML**
```
sql ผ่าน internet 
1. DB
2. App - > logic
ล้อม 2 อันด้วย firewall
3. client -> UI
(+) maintain logic ง่าย
(+) UI ไม่ถูก lock ภาษาแล้ว จะ lock แค่ระหว่าง DB กับ App
(+) ปั๊ม db กับ app เพิ่มได้ -> web service
```

**Web server**
```
1. html
2. web server
3. เชื่อมด้วย http
แสดงข้อมูลจาก html -> UI
web มาจาก service provider
web server: Apache tomcat, Glass fish, weblogic, XAMPP, 
.net ใช้ IIS(Internet Information Server), *NGINX เอนจินเอกซ์
Apache มากจาก A-patchy คือใครอยากได้ไรก็ patch เพิ่ม feature ไปเรื่อย ๆ วัฒนธรรม open source เริ่มเกิดขึ้น
```

**Web service**
```
ส่งข้อมูลกันด้วย protocol http
เกิดขึ้นระหว่าง App กับ Client
|xml | <- ไว้แสดงข้อมูล และอธิบายข้อมูล html จะเพิ่ม tag ได้เรื่อย ๆ <html></html>
|soap| <- ไว้เรียกชื่อ function ตัวแทนของ function เพราะ data ไม่เคยจะใช้ url เลยต้องมีตัวเข้ามาช่วย
|http|
```
```
soa (service oriented architecture) - สถาปัตยกรรมที่มุ่งเน้นการบริการที่ใช้งานร่วมกัน
มาจาก client-server(ที่ไม่มีการแบ่งปันข้อมูล) แปลงเป็น web service ที่รับ xml เข้ามาได้
มี sw ที่แปลง sw พวกนั้นเป็น standard -> ESB (Enterprise service bus)
หน้าที่คือ connect เข้าไปหา sw data เป็น Adapter ไว้แปลง 
BPM(business process management) ใช้เรียงข้อมูล
Portal ให้หน้าจอมารวมกันได้ 
1. ESB บ.ไหนใช้ไม่ต้องคอยเปลี่ยน data เองเพราะมันมีภาษาเยอะ มันใช้เชื่อมต่อกับระบบเก่าๆ ใช้ตัวนี้เป็น adapter
2. BPM
3. Portal
```
* ถ้ามีการโหลดเยอะๆจนหลังบ้านจะพังก็มีทางเดียวคือการเข้าคิวถึงจะแก้การ overload ได้

```
สมัยก่อนประมวลผลที่ client ซึ่งมันหนักเลยเกิด web server ซึ่งก็เกิด javaEE
JavaME - Micro เกมงูใน 3310
JavaSe - Standard มี JVM ให้ มี Byte code(มี256คำสั่ง) -> JVM / JDK -> Machine
JavaEE - Enterprise ความเสี่ยง ผลลัพธ์ต้องถูกอยู่เสมอ ถ้าเซิฟล่มจะทำไง เลยต้องมี
   Application server (weblogic, glass fish) *มีอยู่ 2 container(javaใช้มาก่อน docker อีก)
   ใช้ EAR - > WAR/JAR มา deploy, มี http เป็น framework มาจัดการให้ ทำ cluster
   คล้าย soap เลยเพราะมีความเวอร์เหมือนกัน
   ทั้ง 2 แอปคอนเทนเนอร์จะแชร์เมมกันตลอด ซิงค์กันให้เท่ากันเสมอ เผื่อบึ้มก็จะได้ทำงานได้ต่อไม่หาย
   javaEE ทำตัวเป็น envi ของการ deploy app เราไม่ต้องต่อ socket tomcat เองมันจัดการให้
   มัน over engineering มากๆ 

   มันจะซิงค์เมมกันได้ไม่เกิน 4-5 เครื่องหรอก มันเลยเลิกสนใจเมม ไม่เก็บ transaction เยอะ
   บิ้วแล้วจะกลายเป็น .jar เล็กๆ แทน กลายเป็นไมโครเซอร์วิส! เปลี่ยนจากตายไม่ได้ เป็นตายแล้วรีบเกิด
   บู๊ทใหม่แล้วเกิด .jar ให้เยอะที่สุด ซึ่ง docker ก็ใช้เทคนิคนี้ 
*(เราไปฟิก data structure ทำให้รีเลชันมันไม่ขยายมันจะเขียนยากขึ้นในขณะที่ฟีเจอร์เพิ่มขึ้นมันก็ทำงานยากขึ้นเลยต้องทำเป็น micro service)
```