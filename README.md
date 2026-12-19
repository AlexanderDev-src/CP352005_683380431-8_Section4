# For CP352005 / SC312005 Computer Networks

---

## 👤 ข้อมูลนักศึกษา (Student Information)

- **ชื่อ - นามสกุล:** นายพัชรพล พันทวี
- **รหัสนักศึกษา:** 683380431-8
- **กลุ่มเรียน (Section):** 4
- **อีเมลมหาวิทยาลัย:** patcharapol.pan@kkumail.com

---

## 📋 ตารางติดตามการส่งงาน (Submission Tracking)

### 1. การบ้าน (Assignments)

|  รหัสงาน  | หัวข้องาน                       | ไฟล์ที่ส่ง |    สถานะ     |        ลิงก์ตรวจงาน         |
| :-------: | :------------------------------ | :--------: | :----------: | :-------------------------: |
| **ASS01** | Assignment 01                   |    PDF     | 🟢 Completed | [ดูงาน](ASSIGNMENTS/ASS01/) |
| **ASS02** | Assignment 02: Network Topology |  PDF, PKT  | 🟢 Completed | [ดูงาน](ASSIGNMENTS/ASS02/) |
| **ASS03** | Assignment 03 |  PDF, PKT  | 🟢 Completed | [ดูงาน](ASSIGNMENTS/ASS03/) |


### 2. งานปฏิบัติการ (Laboratory)

|  รหัสแลป  | หัวข้อปฏิบัติการ                              | ไฟล์ที่ส่ง |    สถานะ     |        ลิงก์ตรวจงาน        |
| :-------: | :-------------------------------------------- | :--------: | :----------: | :------------------------: |
| **LAB01** | LAB 01: Complete Lab-Focused Teaching Package |  PDF, PKT  | 🟢 Completed | [ดูงาน](LABORATORY/LAB1/)  |
| **LAB02** | LAB 02: Secure & Scalable VLAN Design         |  PDF, PKT  | 🟢 Completed | [ดูงาน](LABORATORY/LAB02/) |
| **LAB03** | LAB 03: MIME File Transfer over Router-on-a-Stick |    PDF     | 🟢 Completed | [ดูงาน](LABORATORY/LAB3/) |

### 3. ใบประกาศนียบัตร (Certificates)

| ลำดับ | รายชื่อหลักสูตร                          | สถาบันผู้ออกบัตร |    สถานะ     |       เอกสารอ้างอิง        |
| :---: | :--------------------------------------- | :--------------: | :----------: | :------------------------: |
|   1   | Getting Started with Cisco Packet Tracer |        -         | 🟢 Completed | [ดูใบประกาศ](CERTIFICATE/) |

### 4. กิจกรรมกลุ่ม (Activity)

| รหัสกิจกรรม | หัวข้อกิจกรรม                                        | ไฟล์ที่ส่ง |     สถานะ      |      ลิงก์ตรวจงาน       |
| :---------: | :--------------------------------------------------- | :--------: | :------------: | :---------------------: |
|  **GA01**   | Group Activity: New Network; Report + Discussion Log |     -      | 🟡 In Progress | [ดูงาน](GROUPACTIVITY/) |

_หมายเหตุสถานะ: 🟢 Completed (ส่งแล้ว) | 🟡 In Progress (กำลังทำ) | ⚪ Not Started (ยังไม่เริ่ม)_

---

## Structure

```text
Networks/
├── ASSIGNMENTS/            การบ้าน
│   ├── ASS01/              PDF ที่ส่ง + โจทย์
│   └── ASS02/              PDF ที่ส่ง + โจทย์ + ไฟล์ .pkt
├── LABORATORY/             งานปฏิบัติการ
│   └── LAB1/               PDF ที่ส่ง + ไฟล์ .pkt
├── CERTIFICATE/            ใบประกาศนียบัตร
│   └── certificate.md      รายการใบประกาศ + PDF
├── GROUPACTIVITY/          กิจกรรมกลุ่ม
│   └── groupname.md        รายชื่อสมาชิก
└── latex_of_assignment/    ซอร์ส LaTeX ของแต่ละงาน
    ├── Ass01/              main.tex, content/, figures/
    ├── Ass02/              main.tex, content/, figures/
    └── LAB01/              main.tex, content/, figures/
```

Build LaTeX: เข้าโฟลเดอร์งานแล้วรัน `make pdf` ได้ `build/main.pdf`
