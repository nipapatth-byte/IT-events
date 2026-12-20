# IT Event: ระบบลงทะเบียนกิจกรรม

เว็บลงทะเบียนกิจกรรมของสาขาเทคโนโลยีสารสนเทศ พร้อมหลังบ้านสำหรับผู้จัด ผู้ใช้ดูกิจกรรมและที่นั่งว่าง สมัครเข้าร่วม และดูรายชื่อผู้เข้าร่วมได้ ผู้จัดเข้าสู่ระบบเพื่อเพิ่ม แก้ไข ลบกิจกรรมและผู้สมัคร เมื่อสมัครสำเร็จระบบส่งอีเมลยืนยันให้อัตโนมัติ

## ฟีเจอร์

**ผู้ใช้ทั่วไป**
- ดูรายการกิจกรรม ค้นหากิจกรรม และดูจำนวนที่นั่งว่าง
- ลงทะเบียนเข้าร่วมกิจกรรม พร้อมตรวจสอบข้อมูล: รูปแบบอีเมล ที่นั่งเต็ม และอีเมลซ้ำในกิจกรรมเดียวกัน
- ได้รับอีเมลยืนยันอัตโนมัติเมื่อสมัครสำเร็จ (ถ้าส่งอีเมลไม่สำเร็จ การลงทะเบียนยังคงบันทึกไว้)
- ดูรายชื่อผู้เข้าร่วม
- ใช้งานได้ทั้งเดสก์ท็อปและมือถือ

**ผู้จัด (Admin)**
- เข้าสู่ระบบด้วย username และ password
- เพิ่ม แก้ไข ลบกิจกรรม
- ลบผู้สมัคร

## เทคโนโลยี

| ส่วน | เครื่องมือ |
| --- | --- |
| Backend | Node.js, Express 5 |
| ฐานข้อมูล | MySQL 8 (mysql2) |
| อีเมล | Nodemailer (SMTP) |
| Frontend | HTML, CSS, JavaScript, Axios |
| เครื่องมือ | Docker Compose (MySQL + phpMyAdmin), Postman (ทดสอบ API) |

## บทบาทของฉัน

Back-end Developer (ทีม 2 คน): ออกแบบ API เชื่อมต่อฐานข้อมูล MySQL ตั้งค่า Docker และระบบส่งอีเมลยืนยัน

## โครงสร้างโปรเจกต์

```
Backend/
  index.js                 -> จุดเริ่มต้นเซิร์ฟเวอร์
  docker-compose.yml       -> MySQL 8.0 และ phpMyAdmin
  schema.sql               -> สร้างตาราง events และ participants
  .env.example             -> ตัวอย่างการตั้งค่า (คัดลอกเป็น .env)
  src/
    app.js                 -> ตั้งค่า Express, CORS และ routes
    config/                -> db.js (MySQL pool), gmail.js (ตัวส่งอีเมล)
    routes/                -> events, register, participants, admin
    controllers/           -> รับ request และตอบกลับ
    models/                -> คำสั่ง SQL
    middlewares/           -> auth.js (ตรวจสิทธิ์แอดมิน), error.js (จัดการ error)
Frontend/
  css/style.css
  js/api.js                -> เรียก API ด้วย Axios
  webpage/
    Activity/              -> หน้ารายการกิจกรรม
    Register/              -> ฟอร์มลงทะเบียน
    Participants/          -> รายชื่อผู้เข้าร่วม
    Admin/                 -> หน้า login และหน้าจัดการ
```

## API (9 เส้น)

Base URL: `http://localhost:8000`

| Method | Endpoint | รายละเอียด | ต้อง login แอดมิน |
| --- | --- | --- | --- |
| GET | `/api/events` | ดึงรายการกิจกรรม | ไม่ต้อง |
| GET | `/api/events/:id` | ดึงกิจกรรมตาม id | ไม่ต้อง |
| POST | `/api/events` | เพิ่มกิจกรรม | ต้อง |
| PUT | `/api/events/:id` | แก้ไขกิจกรรม | ต้อง |
| DELETE | `/api/events/:id` | ลบกิจกรรม | ต้อง |
| POST | `/api/register` | ลงทะเบียนเข้าร่วม (body: `name`, `email`, `events_id`) | ไม่ต้อง |
| GET | `/api/participants` | ดึงรายชื่อผู้เข้าร่วม | ไม่ต้อง |
| DELETE | `/api/participants/:id` | ลบผู้เข้าร่วม | ต้อง |
| POST | `/api/admin/login` | เข้าสู่ระบบแอดมิน (body: `username`, `password`) รับ token กลับ | ไม่ต้อง |

เส้นที่ต้อง login ส่ง token ใน header: `Authorization: Bearer <token>`

## วิธีรัน

ต้องมี Node.js และ Docker

1. เริ่มฐานข้อมูล:

   ```bash
   cd Backend
   docker compose up -d
   ```

   MySQL อยู่ที่พอร์ต 8900 และ phpMyAdmin อยู่ที่ http://localhost:8901

2. สร้างตาราง โดยนำเข้า `schema.sql` ผ่าน phpMyAdmin (แท็บ Import)

3. ตั้งค่า environment:

   ```bash
   cp .env.example .env
   ```

   แก้ค่า SMTP และ `ADMIN_USER` / `ADMIN_PASS` ใน `.env` (ถ้าใช้ Gmail ต้องใช้ App Password)

4. ติดตั้งแพ็กเกจและรันเซิร์ฟเวอร์:

   ```bash
   npm install
   node index.js
   ```

   เซิร์ฟเวอร์ทำงานที่ http://localhost:8000

5. เปิดหน้าเว็บด้วย Live Server (พอร์ต 5501 หรือ 5500) จากโฟลเดอร์ `Frontend/webpage/Activity/index.html`

## หมายเหตุ

- ไฟล์ `.env` ไม่ถูกเก็บใน repo ใช้ `.env.example` เป็นตัวอย่างแทน
- ระบบแอดมินเป็นแบบง่ายสำหรับโปรเจกต์เรียน ใช้บัญชีเดียวจาก `.env` และ token ยังไม่มีวันหมดอายุ ถ้านำไปใช้จริงควรเปลี่ยนเป็น JWT และเก็บรหัสผ่านแบบ hash
