# Mock API Generator Server

<p align="center">
  <strong>Dynamic RESTful Mock API Engine &amp; Visual Schema Studio</strong><br />
  <em>Accelerate Frontend and Mobile engineering workflows by decoupling backend dependencies and simulating real-world network edge cases.</em>
</p>

<p align="center">
  <a href="https://mock-api-server-drab.vercel.app">
    <img src="https://img.shields.io/badge/Status-Live_Production-10b981?style=flat-square&logo=vercel&logoColor=white" alt="Production Status" />
  </a>
  <img src="https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Gin-Framework-008ECF?style=flat-square&logo=gin&logoColor=white" alt="Gin" />
  <img src="https://img.shields.io/badge/Nuxt-4.x-00DC82?style=flat-square&logo=nuxtdotjs&logoColor=white" alt="Nuxt 4" />
  <img src="https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/PostgreSQL-16_(JSONB)-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/License-MIT-gray?style=flat-square" alt="License" />
</p>

<p align="center">
  <a href="#live-production-demo"><strong>Live Production Demo</strong></a> •
  <a href="#1-ปัญหาที่ระบบแก้ไข-business--engineering-pain-points"><strong>Problem Statement</strong></a> •
  <a href="#2-สถาปัตยกรรมระบบ-system-architecture"><strong>Architecture</strong></a> •
  <a href="#3-การจัดการกรณีขอบเขตและความทนทานของระบบ-edge-cases--system-resilience"><strong>Edge Cases &amp; Resilience</strong></a> •
  <a href="#4-api-usage-guide"><strong>API Guide</strong></a>
</p>

---

## Live Production Demo

| Resource | Link | Description |
| :--- | :--- | :--- |
| **Web Studio Dashboard** | [https://mock-api-server-drab.vercel.app](https://mock-api-server-drab.vercel.app) | หน้า Nuxt 4 Web UI สำหรับออกแบบ Schema และจัดการ Endpoints |
| **Live Mock Endpoint** | [https://mock-api-server-drab.vercel.app/mock/users](https://mock-api-server-drab.vercel.app/mock/users) | ตัวอย่าง REST Endpoint ที่รองรับ Pagination, Search และ Filtering |
| **GitHub Repository** | [github.com/thanawat-c/mock-api-server](https://github.com/thanawat-c/mock-api-server) | ซอร์สโค้ดเต็ม (Go Gin Backend + Nuxt 4 Frontend) |

### Interface Preview

| Endpoints Dashboard | Endpoint Detail & Generated Records |
| :---: | :---: |
| <img src="./docs/dashboard.png" alt="Mock API Dashboard" width="100%" /> | <img src="./docs/endpoint-detail.png" alt="Endpoint Detail & Mock Records" width="100%" /> |

```text
1. Create Endpoint           2. Configure Schema               3. Instant REST API
┌─────────────────────┐      ┌───────────────────────────┐     ┌───────────────────────────────────┐
│ Path: /users        │ ───► │ name  : faker.name        │───► │ GET  /mock/users?page=1&limit=10  │
│ Delay: 500ms        │      │ email : faker.email       │     │ POST /mock/users                  │
│ Status: 200 (OK)    │      │ avatar: faker.avatar      │     │ PUT  /mock/users/:id              │
└─────────────────────┘      └───────────────────────────┘     └───────────────────────────────────┘
```

---

## 1. ปัญหาที่ระบบแก้ไข (Business & Engineering Pain Points)

### 1.1 การรอพึ่งพาระหว่างทีม Frontend/Mobile และ Backend (Development Bottleneck)
- **ปัญหา:** ทีม Frontend และ Mobile มักไม่สามารถพัฒนาและทดสอบการเชื่อมต่อข้อมูลได้อย่างเต็มรูปแบบจนกว่าทีม Backend จะออกแบบฐานข้อมูลและส่งมอบ API แล้วเสร็จ ส่งผลให้รอบการพัฒนา (Sprint) ล่าช้า
- **แนวทางแก้ไข:** ช่วยให้ทีมสามารถกำหนด API Contract ร่วมกันและสร้าง **RESTful CRUD Endpoints** พร้อมใช้งานได้ทันทีภายในไม่กี่วินาที ทำให้พัฒนาฝั่ง Client ควบคู่กับ Backend ได้ตั้งแต่วันแรก

### 1.2 ข้อจำกัดของข้อมูลจำลองแบบคงที่ (Static Hardcoded Mock Data)
- **ปัญหา:** การใช้ไฟล์ `.json` แบบคงที่ในฝั่ง Frontend ไม่สามารถจำลองพฤติกรรมของ API จริงได้ เช่น การแบ่งหน้า (Pagination), การค้นหาแบบยืดหยุ่น (Fuzzy Search), การเรียงลำดับ (Sorting) หรือการเปลี่ยนแปลงสถานะข้อมูลผ่าน `POST` / `PUT` / `DELETE`
- **แนวทางแก้ไข:** พัฒนา **In-Database Dynamic Record Engine** ที่รองรับ RESTful CRUD เต็มรูปแบบ ข้อมูลที่สร้าง แก้ไข และลบจะถูกจัดเก็บจริงในฐานข้อมูลและสามารถคิวรีผ่าน Query Parameters ได้เสมือน Backend จริง

### 1.3 การขาดเครื่องมือจำลองความผิดปกติของเครือข่าย (Edge Case Testing)
- **ปัญหา:** แอปพลิเคชันจำนวนมากทำงานได้ปกติในสภาพแวดล้อมการพัฒนา แต่เกิดข้อผิดพลาดเมื่อใช้งานจริงภายใต้เครือข่ายที่ล่าช้าหรือเมื่อ API ตอบกลับสถานะผิดพลาด (`401`, `404`, `500`)
- **แนวทางแก้ไข:** พัฒนาระบบ **Fault Injection & Latency Simulator** ที่สามารถกำหนดความหน่วงเวลาในการตอบกลับ (0–3000 ms) และจำลอง HTTP Error Status Codes ได้ตามต้องการ เพื่อทดสอบ Loading States และ Error Boundaries อย่างเป็นระบบ

---

## 2. สถาปัตยกรรมระบบ (System Architecture)

ระบบพัฒนาด้วยภาษา **Go** สำหรับการประมวลผลที่มีความหน่วงต่ำ ร่วมกับ **PostgreSQL JSONB** สำหรับจัดเก็บข้อมูลที่มีโครงสร้างยืดหยุ่น (Schema-free):

```mermaid
flowchart TD
    subgraph Clients ["Client Consumer Layer"]
        A["Nuxt 4 Web Studio"]
        B["Frontend Application<br/>React / Vue / Next.js"]
        C["Mobile Application<br/>Flutter / React Native / iOS"]
        D["API Clients / Postman / cURL"]
    end

    subgraph Gateway ["Application Server (Go Gin)"]
        E["CORS, Logger & Request Extraction"]
        F{"Route Dispatcher Engine"}
        G["Management API (/api/v1/*)<br/>Schema & Workspace CRUD"]
        H["Dynamic Mock Engine (/mock/*)<br/>Dynamic URL & Record Processor"]
        I["Latency & Fault Injection Simulator"]
        J["Faker Generator Engine<br/>gofakeit v6 Integration"]
    end

    subgraph Storage ["Database Engine"]
        K[("PostgreSQL 16<br/>JSONB Schema-free Storage")]
    end

    A -->|Manage Schemas & Endpoints| E
    B & C & D -->|Call Mock REST Endpoints| E
    E --> F
    F -->|Management Actions| G
    F -->|Mock Execution| H
    G -->|Persist Schemas & Records| K
    H --> I
    I -->|Latency / Status Override| J
    J <-->|Query, Search & Mutate JSONB| K
```

### รายละเอียดเทคโนโลยี (Tech Stack)
| Layer | เทคโนโลยี | บทบาทและเหตุผลทางวิศวกรรม |
| :--- | :--- | :--- |
| **Backend Core** | **Go 1.22+ & Gin Framework** | ประมวลผลด้วย Latency ต่ำ ใช้หน่วยความจำน้อย และรองรับ Concurrency สูง |
| **Data Generator** | **gofakeit v6** | สังเคราะห์ข้อมูลจำลองกว่า 20 หมวดหมู่ (Personal, Commerce, Address, UUID, Avatars) |
| **Storage Layer** | **PostgreSQL 16 (JSONB)** | จัดเก็บ Record ในรูปแบบ JSONB ยืดหยุ่นตาม Schema โดยไม่ต้องทำ DDL Migration |
| **Frontend Studio** | **Nuxt 4 / Vue 3.5** | Web Studio สถาปัตยกรรม Component-driven รองรับ SSR/SPA |
| **UI Framework** | **TailwindCSS & Element Plus** | หน้าจอจัดการ Schema พร้อม Test Console ในตัวสำหรับทดสอบ Request ผ่านเบราว์เซอร์ |

---

## 3. การจัดการกรณีขอบเขตและความทนทานของระบบ (Edge Cases & System Resilience)

### 3.1 การรองรับ Dynamic Schema โดยไม่ต้องทำ Database Migration (Zero DDL)
- **ปัญหา:** ในฐานข้อมูลเชิงสัมพันธ์ทั่วไป การเพิ่มหรือลบคอลัมน์ต้องอาศัยคำสั่ง `ALTER TABLE` ซึ่งเสี่ยงต่อการล็อกตารางและเพิ่มความซับซ้อนในการดูแลรักษา
- **แนวทางแก้ไข:** ใช้ **PostgreSQL JSONB** ร่วมกับ GORM ทำให้โครงสร้างฟิลด์ของแต่ละ Endpoint เปลี่ยนแปลงได้อย่างอิสระโดยไม่ต้องรัน Migration และยังคงรองรับการคิวรีได้อย่างมีประสิทธิภาพ

### 3.2 การค้นหาข้อมูลข้ามคีย์บนข้อมูลกึ่งมีโครงสร้าง (Fuzzy Full-Text Search)
- **ปัญหา:** ข้อมูลในรูปแบบ JSON ที่มีโครงสร้างแตกต่างกันในแต่ละ Endpoint ทำให้ไม่สามารถกำหนดคอลัมน์เป้าหมายสำหรับการค้นหาล่วงหน้าได้
- **แนวทางแก้ไข:** พัฒนาฟังก์ชันค้นหาในภาษา Go เพื่อทำ **Case-insensitive Substring Matching** ข้ามทุก Key และ Nested Objects ทำให้พารามิเตอร์ `?search=...` ค้นหาได้ครอบคลุมทุกฟิลด์

### 3.3 การแยกส่วนการจำลองข้อผิดพลาดระดับคำขอ (Per-Request Fault Injection)
- **ปัญหา:** การจำลองข้อผิดพลาดโดยแก้ไขโค้ดหรือปิดบริการส่วนกลางจะส่งผลกระทบต่อนักพัฒนาคนอื่นที่ใช้สภาพแวดล้อมเดียวกัน
- **แนวทางแก้ไข:** รองรับการระบุสถานะจำลองแยกตามแต่ละ Request ผ่าน Query Parameter (`?mock_status=500`) หรือ HTTP Header (`x-mock-status: 404`) ทำให้แต่ละคนทดสอบ Error Handling ได้โดยไม่กระทบผู้อื่นในทีม

### 3.4 การรีเซ็ตข้อมูลทดสอบอย่างรวดเร็ว (1-Click Data Reset & Isolation)
- **ปัญหา:** การทดสอบคำสั่งที่มีผลต่อข้อมูล (`PUT`, `DELETE`) ทำให้ชุดข้อมูลทดสอบเปลี่ยนแปลงและไม่สามารถทำซ้ำในรอบถัดไปได้
- **แนวทางแก้ไข:** มีฟังก์ชัน **Instant Reset Seed Data** สำหรับสร้างชุดข้อมูลจำลองตาม Schema เดิมกลับคืนได้ทันที พร้อมรองรับการ Import/Export ไฟล์ JSON เพื่อแบ่งปันชุดข้อมูลภายในทีม

---

## 4. API Usage Guide

### 4.1 การดึงข้อมูลพร้อมการแบ่งหน้าและการค้นหา (Pagination & Search)
```bash
curl -X GET "https://mock-api-server-drab.vercel.app/mock/users?page=1&limit=5&search=alex"
```

### 4.2 การจำลองข้อผิดพลาด (Per-Request Fault Injection)
```bash
# ระบุผ่าน Query Parameter
curl -X GET "https://mock-api-server-drab.vercel.app/mock/users?mock_status=500"

# ระบุผ่าน HTTP Header
curl -X GET "https://mock-api-server-drab.vercel.app/mock/users" -H "x-mock-status: 401"
```

### 4.3 การสร้างข้อมูลจำลองรายการใหม่ (`POST`)
```bash
curl -X POST "https://mock-api-server-drab.vercel.app/mock/users" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Thanawat Cauynukul",
    "email": "thanawat@example.com",
    "role": "Software Engineer"
  }'
```

### 4.4 การลบข้อมูลจำลอง (`DELETE`)
```bash
curl -X DELETE "https://mock-api-server-drab.vercel.app/mock/users/1"
```

---

## 5. โครงสร้างโปรเจกต์ (Project Structure)

```text
Project-mock-api-server/
├── backend/
│   ├── cmd/api/main.go            # Entrypoint ของแอปพลิเคชันและการตั้งค่า CORS
│   ├── internal/
│   │   ├── config/                # การเชื่อมต่อฐานข้อมูลและ Auto-migration
│   │   ├── handlers/              # Controllers สำหรับ Endpoints, Records และ Mock Engine
│   │   ├── models/                # โครงสร้างข้อมูล GORM (Endpoint, MockRecord)
│   │   ├── routes/                # การกำหนด API Routes และ Middleware
│   │   └── services/              # Faker Generator, Schema Sync และ JSONB Query Engine
│   ├── go.mod                     # Go Dependencies
│   └── .env.example               # ตัวอย่าง Environment Variables
├── frontend/
│   ├── app.vue                    # Root Nuxt Component
│   ├── pages/                     # หน้าเว็บหลัก ([id].vue, index.vue, new.vue)
│   ├── components/                # UI Components (TestConsole, SchemaBuilder, DataTable)
│   ├── nuxt.config.ts             # การตั้งค่า Nuxt, TailwindCSS และ Modules
│   └── package.json               # Frontend Dependencies & Scripts
└── README.md                      # เอกสารสถาปัตยกรรมและคู่มือการใช้งาน
```

---

## 6. ผู้พัฒนา (Author)

**Thanawat Cauynukul**
- สถาบัน: มหาวิทยาลัยเทคโนโลยีพระจอมเกล้าธนบุรี (KMUTT)
- GitHub: [@thanawat-c](https://github.com/thanawat-c)
- Email: [nong540413@gmail.com](mailto:nong540413@gmail.com)

---

## 7. License

This project is open-source software licensed under the [MIT License](LICENSE).
