# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: Network Programming
เสนอ: อาจารย์ศิวกุล คุณสุข
จัดทำโดย: นางสาวภูษณิศา มัธยมชาติ รหัสนักศึกษา 6714951033

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- <img width="1919" height="1079" alt="Screenshot 2026-12-11 121541" src="https://github.com/user-attachments/assets/70986472-db00-4ec4-a0c5-bd125bee6ac0" />

- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2
<img width="1919" height="1079" alt="Screenshot 2026-12-11 123326" src="https://github.com/user-attachments/assets/cb4fc5d4-6a1a-4f64-943c-165592f583ab" />
<img width="1919" height="1029" alt="Screenshot 2026-12-11 123509" src="https://github.com/user-attachments/assets/501a75ab-04b7-4834-8382-77d1df3874d6" />

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
