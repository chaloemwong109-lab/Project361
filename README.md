# 📬 DocflowTU (CS361 Electronic Mailbox & Document Flow System)
> **High-Availability Cloud-Native Document Management System**  
> มหาวิทยาลัยธรรมศาสตร์ (Thammasat University) — สาขาวิชาวิทยาการคอมพิวเตอร์ (CS361)

---

## 📖 ภาพรวมโครงการ (Project Overview)
**DocflowTU** เป็นระบบ e-Mailbox และจัดการเส้นทางเอกสารอิเล็กทรอนิกส์ (Document Routing & Workflow) ภายในหน่วยงาน พัฒนาขึ้นเพื่อแก้ปัญหาเอกสารสูญหาย ความล่าช้าในการส่งต่อ และการติดตามสถานะที่ตรวจสอบได้ยาก โดยยกระดับจากระบบบริการข้อมูลในระยะเริ่มต้น (V1) สู่ระบบสารสนเทศบนคลาวด์เต็มรูปแบบที่มีสถาปัตยกรรมแบบ **High Availability (V7)** รองรับการขยายตัวอัตโนมัติ การแยกชั้นข้อมูล และการกระจายโหลดงานอย่างมีประสิทธิภาพ

---

## 🏗️ สถาปัตยกรรมระบบ (System Architecture — V7)

ระบบถูกออกแบบตามหลักการ **Cloud-Native Decoupled Architecture** บน Amazon Web Services (AWS):

<img width="2399" height="1788" alt="architecture-v7 (2)" src="https://github.com/user-attachments/assets/153efe00-c3ca-4ce8-a1d1-5568a49e1f37" />



### ส่วนประกอบโครงสร้างพื้นฐาน (AWS Infrastructure Components):
1. **Application Load Balancer (ALB):** รับทราฟฟิก HTTP พอร์ต `80` และส่งต่อไปยัง Target Group พอร์ต `8080` พร้อมเปิดใช้ **Stickiness (Session Affinity)** เพื่อรักษา Session การล็อกอินของผู้ใช้
2. **Auto Scaling Group (ASG) & Launch Template:** จัดการจำนวน Instance อัตโนมัติ (Min: 1, Desired: 2, Max: 3) รองรับการทำ Auto-healing (Failover) เมื่อเครื่องเกิดความเสียหาย
3. **Amazon EC2 & Systemd:** เว็บบริการทำงานผ่าน Spring Boot รันเบื้องหลังด้วย `systemctl` (`docflow.service`) เริ่มทำงานอัตโนมัติตอนบูตเครื่อง
4. **Amazon RDS (MySQL):** แยกชั้น Database ออกจาก Compute เพื่อรักษาความสมบูรณ์ของข้อมูล (Data Persistence)
5. **Amazon S3:** จัดเก็บไฟล์แนบเอกสารอย่างปลอดภัย แยกขาดจากพื้นที่จัดเก็บบนเซิร์ฟเวอร์ โดยใช้สิทธิ์ผ่าน IAM Role (`LabInstanceProfile`)

---

## 🚀 วิวัฒนาการของระบบ (Version Roadmap)

| Version | จุดเน้นสำคัญ (Focus Area) | ขอบเขตการทำงาน (Scope & Features) |
| :--- | :--- | :--- |
| **V1** | **Information Service** | ดูหมวดหมู่ ขั้นตอน ช่องทางรับ-ส่งเอกสารพื้นฐานโดยไม่ต้องเข้าสู่ระบบ |
| **V2 - V4** | **Core Workflow & Auth** | ระบบ Authentication จำแนกสิทธิ์ (`STAFF`, `LECTURER`), ส่ง-รับเอกสาร, บันทึกประวัติ |
| **V5** | **Cloud Integration** | เชื่อมต่อ Database บน Amazon RDS และจัดเก็บไฟล์เอกสารบน Amazon S3 |
| **V6** | **Static Reliability** | กำหนด Static Elastic IP และปรับปรุง Data Modeling รองรับประเภทเอกสารใหม่ |
| **V7 (Current)** | **High Availability & Scale** | สถาปัตยกรรม ALB + Auto Scaling Group ข้ามหลาย Availability Zones รองรับ Failover |

---

## 👥 สิทธิ์และการใช้งาน (Role & Permissions)

* **เจ้าหน้าที่ (Staff):**
  * ลงทะเบียนรับเอกสารเข้าสู่ระบบ
  * กำหนดประเภทเอกสาร (คำร้องทั่วไป, ขออนุมัติ, เอกสารภายในทั่วไป ฯลฯ)
  * มอบหมายและส่งต่อเอกสารให้อาจารย์/ผู้รับผิดชอบ พร้อมแนบไฟล์ PDF/รูปภาพ
  * ติดตามสถานะและประวัติการดำเนินงาน (Audit History)
* **อาจารย์ / ผู้ปฏิบัติงาน (Lecturer):**
  * ตรวจสอบกล่องจดหมายเข้า (Inbox) ประจำตัว
  * เปิดอ่านรายละเอียดและดาวน์โหลดไฟล์แนบจาก S3
  * ลงความเห็น อัปเดตสถานะ (พิจารณาแล้ว, อนุมัติ, ส่งกลับแก้ไข)

---

## 💻 Tech Stack

* **Backend:** Java 17, Spring Boot, Spring Data JPA / JDBC
* **Frontend:** HTML5, CSS3, JavaScript (Fetch API), Bootstrap
* **Database:** MySQL 8.0 on Amazon RDS
* **Cloud & DevOps:**
  * AWS EC2, Amazon Linux / Ubuntu
  * AWS RDS (MySQL)
  * AWS S3 (Simple Storage Service)
  * AWS Application Load Balancer (ALB)
  * AWS Auto Scaling Group (ASG)
  * Systemd Service Manager

---
