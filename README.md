# ระบบจัดการบริษัท (Company Management System) 🏢📋

โปรเจกต์ระบบจัดการข้อมูลบริษัทก่อสร้าง พัฒนาด้วย **Microsoft Access** รองรับการจัดการข้อมูลลูกค้า พนักงาน โปรเจกต์ การจัดซื้อวัสดุ การใช้วัสดุในโปรเจกต์ และการออกใบแจ้งหนี้ ครบวงจรในระบบเดียว

---

## 🔍 ภาพรวมของโปรเจกต์

ระบบถูกออกแบบมาเพื่อใช้งานภายในองค์กรธุรกิจก่อสร้าง โดยเชื่อมโยงข้อมูลระหว่างลูกค้า พนักงาน ซัพพลายเออร์ สินค้า/วัสดุ โปรเจกต์ และการเงิน ผ่านฟอร์มที่ใช้งานง่าย พร้อมระบบ Login สำหรับควบคุมการเข้าถึง

---

## 🛠️ เทคโนโลยีที่ใช้

- **Platform**: Microsoft Access (.accdb)
- **Database Engine**: Microsoft ACE (Access Connectivity Engine)
- **Language**: VBA (Visual Basic for Applications)
- **UI**: Access Forms พร้อม Subforms
- **Theme**: Ion Boardroom
- **Font**: Century Gothic / Bell MT / Cordia New

---

## 📂 โครงสร้างฐานข้อมูล

### 🗃️ ตารางข้อมูลหลัก (Tables)

| ตาราง          | ฟิลด์หลัก                                                                                                                       | คำอธิบาย              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| **Customer**   | Customer_ID, Customer_Name, Customer_Phone                                                                                      | ข้อมูลลูกค้า          |
| **Employees**  | Employees_ID, Employees_Name, Employees_SSN, Employees_Adress, Employees_Password                                               | ข้อมูลพนักงาน         |
| **Supplier**   | Supplier_ID, Company_Name, Adress, Phone                                                                                        | ข้อมูลซัพพลายเออร์    |
| **Product**    | Product_ID, Product_Name                                                                                                        | ข้อมูลสินค้า/วัสดุ    |
| **Project**    | Project_ID, Project_Name, Project_Adress, Project_Start, Project_Stop, Project_Price, Project_Status, Customer_ID, Employees_ID | ข้อมูลโปรเจกต์        |
| **Invoice**    | Invoice_ID, Invoice_Date, Project_ID, PaymentTerms, Status, OverdueStatus, PaymentStatus                                        | ใบแจ้งหนี้            |
| **Buy**        | Buy_ID, Buy_Date, Supplier_ID, Project_ID                                                                                       | การสั่งซื้อวัสดุ      |
| **Buy_Detail** | Buy_ID, Product_ID, Price, Amount                                                                                               | รายละเอียดการสั่งซื้อ |
| **Use**        | Use_ID, Project_ID                                                                                                              | การใช้วัสดุในโปรเจกต์ |
| **Use_Detail** | Use_ID, Product_ID, Amount, Status_Buy                                                                                          | รายละเอียดการใช้วัสดุ |

### 🔗 ความสัมพันธ์ระหว่างตาราง (Relationships)

```
Customer ──────────── Project ──────────── Invoice
                         │
                         ├──── Use ──── Use_Detail ──── Product
                         │
                         └──── Buy ──── Buy_Detail ──── Product
                                 │
                              Supplier

Employees ─────────── Project
```

---

## 🖥️ ฟอร์มในระบบ (Forms)

| ฟอร์ม                    | หน้าที่                                                |
| ------------------------ | ------------------------------------------------------ |
| **Login**                | หน้าเข้าสู่ระบบด้วย Username และ Password              |
| **Main**                 | เมนูหลักของระบบ                                        |
| **NewProject / Project** | เพิ่มและจัดการโปรเจกต์                                 |
| **AddCustomer**          | เพิ่มข้อมูลลูกค้า                                      |
| **AddEmployees**         | เพิ่มข้อมูลพนักงาน                                     |
| **AddSupplier**          | เพิ่มข้อมูลซัพพลายเออร์                                |
| **AddProduct**           | เพิ่มข้อมูลสินค้า/วัสดุ                                |
| **Buy**                  | บันทึกการสั่งซื้อวัสดุ (พร้อม Subform รายละเอียด)      |
| **Use**                  | บันทึกการใช้วัสดุในโปรเจกต์ (พร้อม Subform รายละเอียด) |
| **Invoice**              | จัดการใบแจ้งหนี้และติดตามสถานะการชำระเงิน              |

---

## 📊 Query ที่ใช้ในระบบ

- **qry_BuyDetail** — คำนวณราคารวมของการสั่งซื้อ (`Amount * Price = TotalPrice`)
- **Invoice Query** — ดึงข้อมูลใบแจ้งหนี้พร้อมชื่อลูกค้า ชื่อโปรเจกต์ และสถานะ
- **qry_Supplier / qry_Customer** — Query สำหรับ Combo Box ในฟอร์มต่างๆ

---

## 📄 รายงาน (Reports)

- **Project Report** — รายงานสรุปข้อมูลโปรเจกต์ทั้งหมด (รองรับ Print Preview และส่งออก PDF) แสดงข้อมูล Project Name, Customer, Employees, Address, Start/Stop Date, Price และ Status

---

## ✨ ฟีเจอร์หลัก

- 🔐 **ระบบ Login** — ตรวจสอบสิทธิ์ผู้ใช้ก่อนเข้าระบบ
- 📁 **จัดการโปรเจกต์** — บันทึกรายละเอียดโปรเจกต์ เชื่อมโยงกับลูกค้าและพนักงาน
- 🛒 **บันทึกการจัดซื้อ** — สั่งซื้อวัสดุจากซัพพลายเออร์ คำนวณราคาอัตโนมัติ
- 🏗️ **บันทึกการใช้วัสดุ** — ติดตามการใช้วัสดุแต่ละโปรเจกต์
- 🧾 **ออกใบแจ้งหนี้** — สร้างและติดตามสถานะการชำระเงิน (Paid/Unpaid/Overdue)
- 🔍 **ค้นหาข้อมูล** — ฟังก์ชัน Find ในแต่ละฟอร์ม
- 🖨️ **พิมพ์รายงาน** — ออกรายงานโปรเจกต์ในรูปแบบ PDF

---
