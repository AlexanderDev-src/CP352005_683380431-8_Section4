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

### 2. งานปฏิบัติการ (Laboratory)

| รหัสแลป | หัวข้อปฏิบัติการ | ไฟล์ที่ส่ง |     สถานะ      | ลิงก์ตรวจงาน |
| :-----: | :--------------- | :--------: | :------------: | :----------: |
| **LAB01** | LAB 01: Complete Lab-Focused Teaching Package | PDF, PKT | 🟢 Completed | [ดูงาน](LABORATORY/LAB1/) |

### 3. ใบประกาศนียบัตร (Certificates)

| ลำดับ | รายชื่อหลักสูตร | สถาบันผู้ออกบัตร |     สถานะ      |       เอกสารอ้างอิง        |
| :---: | :-------------- | :--------------: | :------------: | :------------------------: |
|   1   | Getting Started with Cisco Packet Tracer |        -         | 🟢 Completed | [ดูใบประกาศ](CERTIFICATE/) |

_หมายเหตุสถานะ: 🟢 Completed (ส่งแล้ว) | 🟡 In Progress (กำลังทำ) | ⚪ Not Started (ยังไม่เริ่ม)_

---

## Structure

| Path                         | ดูอะไร                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------ |
| `ASSIGNMENTS/ASS01/`         | งานที่ส่ง (ไฟล์ PDF และโจทย์ของ Assignment 01)                                 |
| `latex_of_assignment/Ass01/` | ซอร์ส LaTeX ของ Assignment 01 (คอมไพล์เป็น PDF)                                |
| `ASSIGNMENTS/ASS02/`         | งานที่ส่ง, โจทย์ และไฟล์ Packet Tracer (`Week1_Sample1.pkt`) ของ Assignment 02 |
| `latex_of_assignment/Ass02/` | ซอร์ส LaTeX ของ Assignment 02 (โครงเดียวกับ Ass01)                             |
| `LABORATORY/LAB1/`           | งานปฏิบัติการที่ 1 (`LAB01.pdf`, `LAB1_683380431-8.pkt`)                       |
| `latex_of_assignment/LAB01/` | ซอร์ส LaTeX ของ LAB01 (โครงเดียวกับ Ass01, รูปอยู่ใน `figures/`)               |
| `CERTIFICATE/`               | ใบประกาศนียบัตร / หลักสูตรอบรม (`certificate.md`)                              |

### `latex_of_assignment/Ass01/`

| Path                        | ดูอะไร                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `main.tex`                  | ไฟล์หลัก: ชื่อเรื่อง, ผู้เขียน, รหัสนักศึกษา, ลำดับการ include                                                                  |
| `content/01_essay/main.tex` | **เนื้อหาเรียงความ** (ไฟล์ที่เขียนจริง)                                                                                         |
| `preamble/`                 | ตั้งค่า: `packages` (แพ็กเกจ), `lang-th` (ฟอนต์/คำไทย), `style` (หน้าตา/หัวเรื่อง), `macros`, `theorems`, `exercises`, `biblio` |
| `figures/`                  | รูปภาพที่ใช้ในเอกสาร                                                                                                            |
| `refs.bib`                  | รายการอ้างอิง (ยังไม่ได้ใช้ในเรียงความนี้)                                                                                      |
| `templates/`, `scripts/`    | แม่แบบและสคริปต์สร้างบทใหม่ (`make chapter`)                                                                                    |
| `Makefile`, `.latexmkrc`    | คำสั่ง build (`make` ได้ `build/main.pdf`)                                                                                      |
| `macro.md`                  | รายการคำสั่งและแมโครที่ใช้ได้                                                                                                   |

### `latex_of_assignment/Ass02/` และ `latex_of_assignment/LAB01/`

โครงเดียวกับ Ass01 ต่างกันที่ไฟล์เนื้อหาและรูป

| Path                                                    | ดูอะไร                                                 |
| ------------------------------------------------------- | ------------------------------------------------------ |
| `latex_of_assignment/Ass02/content/01_topology/main.tex` | เนื้อหา Ass02 (ข้อสังเกต, ตาราง IP, คำตอบ 3 ข้อ)       |
| `latex_of_assignment/Ass02/figures/topology.png`        | รูป topology ที่ใช้ใน Ass02                            |
| `latex_of_assignment/LAB01/content/LAB01/main.tex`      | เนื้อหา LAB01                                          |
| `latex_of_assignment/LAB01/figures/`                    | ภาพหน้าจอผล ping และการตั้งค่าที่ใช้ใน LAB01           |

หมายเหตุ: `make pdf` ได้ `build/main.pdf` (ไม่มีโน้ต `\todo`) ส่วน `make draft` ใช้ระหว่างเขียน
