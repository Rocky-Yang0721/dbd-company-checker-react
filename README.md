# DBD Company Checker

## Project Overview

DBD Company Checker เป็นเว็บแอปพลิเคชันสำหรับตรวจสอบสถานะนิติบุคคลหลายบริษัทพร้อมกัน (Batch Company Status Checker)

ผู้ใช้งานสามารถ Import รายชื่อบริษัทจาก Excel หรือวางเลขนิติบุคคลหลายรายการ จากนั้นระบบจะตรวจสอบสถานะบริษัทและแสดงผลในตาราง พร้อมสามารถค้นหา กรองข้อมูล Export รายงาน และบันทึกประวัติการตรวจสอบได้

---

## Technologies

- React.js
- Vite
- JavaScript
- Bootstrap
- CSS
- React Hot Toast
- XLSX
- ExcelJS
- FileSaver

---

## Features

✅ Import Excel

✅ Paste Company Name / Juristic ID

✅ Batch Company Status Checker

✅ Search

✅ Filter

✅ Pagination

✅ Progress Bar

✅ Export Excel

✅ Export CSV

✅ History (Local Storage)

✅ Toast Notification

---

## Local Storage

ระบบบันทึกประวัติการตรวจสอบด้วย Local Storage

ข้อมูลที่บันทึก

- วันที่ตรวจสอบ
- จำนวนบริษัท
- จำนวนที่ดำเนินกิจการ
- จำนวนที่เลิกกิจการ
- จำนวนที่ไม่พบข้อมูล
- ระยะเวลาที่ใช้

---

## Government API

Production API

DBD Government API

https://api.egov.go.th/ws/dbd/juristic/v4/profile/information

ปัจจุบันระบบรองรับการเชื่อมต่อ Government API แล้ว

อย่างไรก็ตาม การเรียกใช้งานจริงจำเป็นต้องได้รับ

- Consumer Key
- Consumer Secret
- Access Token

จาก DGA (Digital Government Development Agency)

ระหว่างรอการอนุมัติ ระบบจึงใช้ Mock API สำหรับการพัฒนาและทดสอบ Workflow

---

## Project Structure

```
src

components
    Header
    SummaryCard
    FilterBar
    ProgressBar
    CompanyTable
    Pagination

pages
    Dashboard

services
    dbdApi
    excelService
    exportService
    batchService
    historyService

data
    sampleData
```

---

## Installation

```bash
npm install
```

Run Project

```bash
npm run dev
```

Build Project

```bash
npm run build
```

---

## Requirement Checklist

| Requirement | Status |
|-------------|--------|
| React.js | ✅ |
| Government API | ✅ (Waiting Credential) |
| CSS Framework | ✅ Bootstrap |
| NPM Library | ✅ |
| Search | ✅ |
| Filter | ✅ |
| Local Storage | ✅ |
| Toast Notification | ✅ |

---

## Future Improvement

- Connect DBD Government API
- Setting Page
- PDF Export
- Dashboard Analytics
- Authentication
- Deployment