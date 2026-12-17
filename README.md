# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย

**รายวิชา:** Network Programming
**เสนอ:** อาจารย์สุพล เผือกนําผล
**จัดทำโดย:** ณัฐนพงษ์ ทวีธรรม รหัสนักศึกษา 6814952003

## แบบฝึกหัดที่ 1: Multithreading
ใช้ไลบรารี `threading` ดาวน์โหลดข้อมูลจาก 3 URL พร้อมกัน

### วิธีรัน
```bash
cd my-network-concurrency-lab
pip install requests
python Multithreading/Multithreading.py
```

### ผลการทำงาน
![ผลลัพธ์ Multithreading](my-network-concurrency-lab/Multithreading/images/result_mt.png)

โปรแกรมเริ่มดาวน์โหลดทั้ง 3 URL โดยไม่รอให้งานก่อนหน้าเสร็จ เว็บ rbru.ac.th ตอบกลับสำเร็จ (200) ส่วน ox.ac.uk ตอบ 403 (ปฏิเสธคำขอ) และ wikimedia ตอบ 429 (จำกัดจำนวนคำขอ) ข้อความ All downloads completed แสดงหลังทุก thread ทำงานเสร็จ เนื่องจากใช้ `join()`

## แบบฝึกหัดที่ 2: Asynchronous Programming
ใช้ `asyncio` และ `aiohttp` ดาวน์โหลดข้อมูลจาก 3 URL พร้อมกัน

### วิธีรัน
```bash
cd my-network-concurrency-lab
pip install aiohttp
python Asynchronous/Asynchronous.py
```

### ผลการทำงาน
![ผลลัพธ์ Asynchronous](my-network-concurrency-lab/Asynchronous/Asynchronous/images/result_async.png)

โปรแกรมใช้ Event Loop ตัวเดียวจัดการทั้ง 3 งานพร้อมกัน โดยเริ่มตามลำดับ yahoo, rbru และ ox แต่ได้รับคำตอบตามลำดับ ox (403), yahoo (429) และ rbru (200) แสดงว่าโปรแกรมไม่ต้องรอให้งานก่อนหน้าเสร็จก่อน โดย 403 คือเว็บปฏิเสธคำขอ และ 429 คือเว็บจำกัดจำนวนคำขอ
