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

## System Workflow

ระบบเว็บแอปพลิเคชันแบบประเมินความถนัดทางพหุปัญญา (Multiple Intelligences Assessment System) สำหรับนักเรียนชั้นมัธยมศึกษาปีที่ 3 พัฒนาบนสถาปัตยกรรม Serverless ด้วย **Google Apps Script** เชื่อมต่อฐานข้อมูล **Google Sheets** และประมวลผลคำแนะนำแนะแนวการศึกษาต่อด้วย **Google Gemini 2.5 Flash**

### 1. System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer (Web Browser)"]
        direction LR
        UI_S["Student Portal<br/>(Index.html, CSS.html, JS.html)<br/>Bootstrap 5 · SweetAlert2 · html2canvas"]
        UI_A["Admin Dashboard<br/>(Administrator.html, AdminCSS.html, AdminJS.html)<br/>Bootstrap 5 · SweetAlert2 · Chart.js"]
    end

    subgraph Server["Serverless Backend (Google Apps Script - Code.gs)"]
        Router["doGet(e) Router & include()<br/>Default: Index<br/>?page=admin: Administrator"]
        Auth["Auth & Settings<br/>getSystemConfig() / verifyAdminPassword()<br/>getSystemSettings() / saveSystemSettings()"]
        Engine["Scoring & CFA Engine<br/>processAssessment() / getQValue()<br/>calculateAptitudePercentages()<br/>calculatePlanPercentages()"]
        AI["AI Integration<br/>callGeminiAI() via UrlFetchApp<br/>JSON Parsing & Error Fallback"]
        CRUD["Data & Admin CRUD<br/>getQuestionsFromDatabase()<br/>getAdministratorDashboardData()<br/>Add / Edit / Delete Question & User"]
    end

    subgraph DB["Database Layer (Google Sheets - MI_Assessment_DB)"]
        direction LR
        S_CFG[("AdminConfig<br/>Admin Name · Email · Password<br/>Gemini API Key · AI Prompt")]
        S_Q[("Questions<br/>64 Items (Q1-Q64)<br/>8 Categories")]
        S_RES[("Results<br/>8 MI Scores · Dominant<br/>AI_JSON_Data")]
        S_RESP[("Responses<br/>Timestamp · Email<br/>Raw Answers Q1-Q64")]
    end

    subgraph Ext["External AI Service"]
        Gemini["Google Gemini API<br/>(gemini-2.5-flash)<br/>JSON Output Mode"]
    end

    UI_S <-->|"google.script.run"| Router
    UI_A <-->|"google.script.run"| Router
    Router --> Auth
    Router --> Engine
    Router --> CRUD
    Engine --> AI
    AI <-->|"HTTPS POST (JSON)"| Gemini
    Auth <--> S_CFG
    CRUD <--> S_Q
    CRUD <--> S_RES
    Engine <--> S_RES
    Engine --> S_RESP
```

### 2. End-to-End Workflow (Student & Admin Flows)

```mermaid
flowchart TD
    Start(["User opens Web App URL"]) --> Route{"Query param<br/>page == admin?"}

    %% Student & Auth Flow
    Route -->|No| Login["Login Screen (Index.html)<br/>Input: Name & Email"]
    Login --> CheckCred{"Matches AdminConfig<br/>Name & Email?"}
    CheckCred -->|Yes| AdminPwd["Show Hidden Admin Password<br/>verifyAdminPassword()"]
    AdminPwd -->|Valid| AdminPage["Redirect to ?page=admin"]
    AdminPwd -->|Invalid| Login

    CheckCred -->|No| Validate["Client Validation (JS.html)<br/>isNameValid() & isStrictEmailValid()<br/>(Anti-spam, Keyboard Mashing, Typo Domains)"]
    Validate -->|Invalid| Login
    Validate -->|Valid| LoadQ["getQuestionsFromDatabase()<br/>Load 64 Items (Q1-Q64, Sequential)"]

    LoadQ --> Quiz["Answer Assessment (AssessmentState)<br/>5-Point Likert Scale & Live Progress Bar"]
    Quiz --> CheckComplete{"All 64 items<br/>answered?"}
    CheckComplete -->|No| Warn["Highlight Missing Boxes<br/>Smooth Scroll & SweetAlert2"]
    Warn --> Quiz
    CheckComplete -->|Yes| Process["processAssessment(data)<br/>(Code.gs)"]

    %% Scoring, CFA & AI Flow
    Process --> Filter["Filter Ratings (getQValue / calcCFA)<br/>Keep ONLY 4 & 5 (1-3 mapped to 0)"]
    Filter --> Score8["Sum 8 Intelligence Scores (Max 40/each)<br/>calculateAptitudePercentages()<br/>Find Dominant & 2nd Intelligence"]
    Filter --> CFA["CFA Item-Level Weights (calcCFA)<br/>5 Academic Tracks + 8 Vocational Majors<br/>Negative Weight Handling: (6 - qVal) * |w|"]

    Score8 --> BuildPrompt["Build Prompt from AdminConfig (E2)<br/>Inject userName, scores, dominant,<br/>secondDom, prediction"]
    CFA --> BuildPrompt
    BuildPrompt --> HasKey{"API Key &<br/>Prompt set?"}
    HasKey -->|No| Fallback["Fallback Warning Message"]
    HasKey -->|Yes| CallAI["callGeminiAI() -> Gemini 2.5 Flash<br/>temperature: 0.2, JSON response mode"]
    CallAI --> ParseJSON{"Valid JSON?"}
    ParseJSON -->|Yes| SaveDB
    ParseJSON -->|No / API Error| Fallback

    Fallback --> SaveDB["Append to Google Sheets<br/>Results (Scores + Dominant + AI JSON)<br/>Responses (Raw Q1-Q64)"]
    SaveDB --> RenderRes["Render Result Report (#resultSection)<br/>Top 3 Study Plan Podium<br/>Dominant Banner & 8 Score Bars<br/>AI Guidance Cards & Career Tags"]
    RenderRes --> Export["downloadImage()<br/>html2canvas -> MI_Report_Name.jpg"]

    %% Admin Flow
    Route -->|Yes| AdminPage
    AdminPage --> AdminLoad["Init Admin Portal (Administrator.html)<br/>getAdminCredentials()<br/>getAdministratorDashboardData()<br/>getSystemSettings()"]
    AdminLoad --> AdminTabs{"Sidebar Navigation"}
    AdminTabs -->|Dashboard| TabDash["KPI Cards (Users & Questions)<br/>Doughnut Chart (Chart.js)<br/>Latest 10 Submissions Table"]
    AdminTabs -->|Question Bank| TabQ["Paginated Table (10 rows/page)<br/>Add / Edit / Delete Questions"]
    AdminTabs -->|User Records| TabU["Assessment History Table<br/>Delete Record (deleteUserData)"]
    AdminTabs -->|AI Settings| TabAI["Update Gemini API Key & AI Prompt<br/>(saveSystemSettings)"]
```

### 3. Component Summary

| Layer | File / Resource | Responsibility |
| :--- | :--- | :--- |
| **Student UI** | `Index.html`, `CSS.html`, `JS.html` | หน้าเข้าสู่ระบบพร้อมตรวจสอบชื่อและอีเมล, แบบประเมิน 64 ข้อ (`AssessmentState`), Progress Bar แบบเรียลไทม์, หน้ารายงานผล (Top 3 Podium + แถบคะแนน 8 ด้าน + ผลวิเคราะห์ AI) และส่งออกผลลัพธ์เป็นภาพ JPG ด้วย `html2canvas` |
| **Admin UI** | `Administrator.html`, `AdminCSS.html`, `AdminJS.html` | หน้าแดชบอร์ดสถิติภาพรวม (Chart.js Doughnut Chart + ตารางล่าสุด 10 รายการ), จัดการคลังข้อคำถามแบบแบ่งหน้า (CRUD), จัดการลบประวัติผู้ใช้งาน และหน้าตั้งค่า API Key / AI Prompt |
| **Backend** | `Code.gs` | Routing (`doGet`), ยืนยันสิทธิ์แอดมิน, กรองคะแนนเฉพาะระดับ 4–5 (`getQValue`), คำนวณความถนัด 8 ด้าน และคำนวณความเหมาะสม 13 แผนการเรียน/สาขางานด้วยค่าน้ำหนักระดับข้อคำถาม (CFA Item-Level Weights), เรียกใช้ Gemini 2.5 Flash และบันทึกข้อมูลลง Sheets |
| **Database** | `MI_Assessment_DB` (Google Sheets) | แบ่งเป็น 4 แผ่นงาน: `AdminConfig` (ตั้งค่าแอดมินและ AI), `Questions` (คลังคำถาม 64 ข้อ), `Results` (ผลคะแนนรวม 8 ด้าน + ความถนัดเด่น + JSON จาก AI) และ `Responses` (คำตอบดิบรายข้อ Q1–Q64) |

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
