# Multiple Intelligences Assessment System for Grade 9 Students
ระบบแบบประเมินความถนัดทางพหุปัญญา สำหรับนักเรียนชั้นมัธยมศึกษาปีที่ 3

## About the Project
โครงการนี้เป็นส่วนหนึ่งของปริญญานิพนธ์ (Senior Thesis) พัฒนาขึ้นเพื่อเป็นเครื่องมือประเมินและวิเคราะห์ความถนัดของผู้เรียน (นักเรียน ม.3) แบบออนไลน์ 
ระบบมีการใช้หลักการทางสถิติ Confirmatory Factor Analysis (CFA) ในการวิเคราะห์โครงสร้างแบบประเมิน และใช้ Google Workspace เป็นโครงสร้างพื้นฐานในการจัดการฐานข้อมูล

## Key Features
- **Web-based Assessment:** หน้าเว็บแบบประเมินออนไลน์ที่ใช้งานง่าย รองรับการแสดงผลทุกหน้าจอ
- **Automated Backend:** ประมวลผลคะแนนอัตโนมัติทันทีที่กดส่งข้อมูล
- **Cloud Database:** ข้อมูลทั้งหมดถูกส่งไปจัดเก็บลงใน Google Sheets อย่างเป็นระเบียบแบบ Real-time
- **AI-Assisted Development:** ประยุกต์ใช้ Generative AI เป็นผู้ช่วยในการเขียนโค้ดหลังบ้าน (Backend Logic) และช่วยแก้ปัญหาการเชื่อมต่อระบบ

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Backend / API:** Google Apps Script
- **Database:** Google Sheets
- **Analysis Method:** Confirmatory Factor Analysis (CFA)

## System Architecture & Workflow

ระบบเว็บแอปพลิเคชันแบบประเมินความถนัดทางพหุปัญญาสำหรับนักเรียนชั้นมัธยมศึกษาปีที่ 3 พัฒนาด้วย **Google Apps Script**, ฐานข้อมูล **Google Sheets** และใช้ **Google Gemini 2.5 Flash** ช่วยวิเคราะห์คำแนะนำการศึกษาต่อ

### 1. System Architecture

```mermaid
flowchart TB
    subgraph Users["ผู้ใช้งาน"]
        direction LR
        S["นักเรียน ม.3<br/>ทำแบบประเมินและดูผลลัพธ์"]
        A["ผู้ดูแลระบบ<br/>จัดการคำถามและดูสถิติ"]
    end

    subgraph Frontend["หน้าเว็บ (Web Interface)"]
        direction LR
        UI_S["หน้าแบบประเมินนักเรียน<br/>(Bootstrap 5 · ส่งออกภาพ JPG)"]
        UI_A["หน้าแดชบอร์ดผู้ดูแลระบบ<br/>(Bootstrap 5 · Chart.js)"]
    end

    subgraph Backend["ระบบหลังบ้าน (Google Apps Script)"]
        B1["ตรวจสอบสิทธิ์เข้าใช้งาน<br/>และแยกหน้านักเรียน / แอดมิน"]
        B2["คำนวณคะแนนพหุปัญญา 8 ด้าน<br/>และแผนการเรียนด้วยค่าน้ำหนัก CFA"]
        B3["จัดการคลังคำถาม ประวัติผู้ทำ<br/>และการตั้งค่าระบบ"]
        B4["สร้าง Prompt และรับคำแนะนำ AI<br/>พร้อมข้อความสำรองเมื่อขัดข้อง"]
    end

    subgraph Data["ฐานข้อมูลและบริการภายนอก"]
        direction LR
        DB[("Google Sheets<br/>ตั้งค่า · คำถาม · ผลคะแนน · คำตอบดิบ")]
        AI["Google Gemini 2.5 Flash<br/>(วิเคราะห์คำแนะนำการเรียนต่อ)"]
    end

    S --> UI_S
    A --> UI_A
    UI_S <--> B1
    UI_A <--> B1
    B1 --> B2
    B1 --> B3
    B2 --> B4
    B4 <--> AI
    B2 --> DB
    B3 <--> DB
```

### 2. End-to-End Workflow (ขั้นตอนการทำงาน)

```mermaid
flowchart TD
    Start(["ผู้ใช้เปิดเว็บแอปพลิเคชัน"]) --> Login["กรอกชื่อและอีเมลเพื่อเข้าสู่ระบบ"]
    Login --> Role{"เป็นบัญชีผู้ดูแลระบบ<br/>หรือไม่?"}

    Role -->|ใช่| CheckPwd{"ตรวจสอบรหัสผ่าน"}
    CheckPwd -->|ไม่ถูกต้อง| Login
    CheckPwd -->|ถูกต้อง| AdminDash["เข้าสู่หน้า Admin Dashboard"]
    AdminDash --> AdminMenu{"เลือกเมนูจัดการ"}
    AdminMenu -->|ภาพรวม| A1["ดูสถิติรวม กราฟโดนัท<br/>และผลล่าสุด 10 รายการ"]
    AdminMenu -->|คลังคำถาม| A2["เพิ่ม แก้ไข หรือลบข้อคำถาม"]
    AdminMenu -->|ประวัติผู้ทำ| A3["ตรวจสอบหรือลบประวัติ"]
    AdminMenu -->|ตั้งค่า AI| A4["แก้ไข API Key และ Prompt"]

    Role -->|ไม่ใช่| Validate{"ตรวจสอบความถูกต้อง<br/>ของชื่อและอีเมล"}
    Validate -->|ไม่ผ่าน| Login
    Validate -->|ผ่าน| Quiz["โหลดคำถาม 64 ข้อ (พหุปัญญา 8 ด้าน)<br/>ทำแบบประเมินระดับ 1–5"]
    Quiz --> Complete{"ตอบครบ 64 ข้อ<br/>หรือยัง?"}
    Complete -->|ยัง| Warn["แจ้งเตือนและเลื่อนไปยังข้อที่ว่าง"]
    Warn --> Quiz
    Complete -->|ครบ| Score["กรองคะแนนเฉพาะระดับ 4–5<br/>รวมคะแนนพหุปัญญา 8 ด้าน<br/>คำนวณ 13 แผนการเรียน (CFA)"]

    Score --> CallAI["ส่งผลคะแนนให้ Gemini 2.5 Flash<br/>วิเคราะห์คำแนะนำการเรียนต่อ"]
    CallAI --> AIResult{"AI ตอบกลับ<br/>สำเร็จหรือไม่?"}
    AIResult -->|ไม่สำเร็จ| Fallback["ใช้ข้อความแจ้งเตือนสำรอง"]
    AIResult -->|สำเร็จ| Save["บันทึกผลคะแนนและคำตอบดิบ<br/>ลง Google Sheets"]
    Fallback --> Save

    Save --> Report["แสดงหน้ารายงานผล<br/>(Top 3 แผนการเรียน · กราฟ 8 ด้าน · คำแนะนำ AI)"]
    Report --> Export["ดาวน์โหลดรายงานเป็นภาพ JPG"]
```

## My Project
Link : https://script.google.com/macros/s/AKfycbxqYKDrLzftfZJdQo1mAQKRxfBuYJ1DwcAFQBKw47U1HG35tFHRgIg73ubPjFv37cURDA/exec

## Screenshots

![หน้าแรก](home-page.png)

![หน้าทำแบบประเมิน](assessment-page.png)

![หน้าแสดงผลการประเมิน](result-page.png)

![หน้าเข้าสู่ระบบหลังบ้าน](admin-page.png)

![หน้า Dashboard](dashboard-page.png)

![หน้า Edit Questions](edit-questions-page.png)

![หน้า Edit Users](edit-users-page.png)

![หน้า Edit Prompt](edit-prompt-page.png)


## ผู้จัดทำ
**Niti Bosuwan**
Bachelor's Degree in Information Technology and Digital Innovation
Rajamangala University of Technology Rattanakosin (Wang Klai Kangwon Campus)
Email: niti.nine9@gmail.com
