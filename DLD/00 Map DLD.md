# 🗺️ Map — Digital Logic Design (DLD)

> ศูนย์กลางเชื่อมโยงโน้ตวิชา **Digital Logic Design (CPE KKU — อ.ดร.ดารณี หอมดี)** ครบทั้ง **4 บท (143 สไลด์)** — เปิด `Graph view` (`Ctrl+G`) หรือ [[DLD Graph.canvas]] เพื่อดูแผนผังภาพรวมทั้งหมด

```mermaid
flowchart TD
  MAP["00 Map DLD"] --> CH1["[[Chapter 1 - Introduction]]<br/>(12 slides)"]
  MAP --> CH2["[[Chapter 2 - Number Systems]]<br/>(35 slides)"]
  MAP --> CH3["[[Chapter 3 - Switching Algebra and Logic Circuit]]<br/>(66 slides)"]
  MAP --> CH4["[[Chapter 4 - Karnaugh Map]]<br/>(30 slides)"]
  MAP --> CS["[[DLD Exam Cheat Sheet & Slide Errata]]"]

  CH1 -->|"n bits = 2^n states"| CH2
  CH1 -->|"Voltage levels & Truth table"| CH3
  CH1 -->|"Don't Care (X) จาก 7-Segment"| CH4
  CH2 -->|"Binary 0/1 & Signed Arithmetic"| CH3
  CH3 -->|"Boolean T1–T12, SOP/POS, DeMorgan"| CH4
  CH4 -->|"ลดเกต/แชร์เกต Multi-Output"| CS
```

## บทเรียนทั้งหมด (ครบทุกสไลด์ + ภาพประกอบจาก PDF)
- [[DLD_Interactive_Studio.html]] — **สตูดิโอเรียนรู้โต้ตอบ (ออฟไลน์ 100%):** บทเรียนครบ 4 บท + **K-Map Lab สด (QM Solver + Wrap-around)** + เลขฐาน/2's Comp/IEEE 754 + **CMOS Simulator & 7-Segment** + **ฝึกสอบ 24 ข้อ** + คลังสไลด์ 98 ภาพ & Errata 14 รายการ
- [[Chapter 1 - Introduction]] — **12 สไลด์ (9 ภาพประกอบ):** Design–Implementation–Debug, Digital vs Analog, Positive/Negative Logic, Voltage Margins, Combinational vs Sequential, Truth Table, Don't Care (`7-Segment`), 5 ขั้นตอนออกแบบ
- [[Chapter 2 - Number Systems]] — **35 สไลด์ (20 ภาพประกอบ):** เลขฐาน $r$, ตาราง 0–15, Unsigned Arithmetic, แปลงฐาน (หารสั้น/ลบกำลัง 2), Signed-Mag/Radix/1's/2's Comp, Sign Extension, Overflow, BCD 4 แบบ, Hex, Fixed-Point, **IEEE 754 32-bit Floating-Point**
- [[Chapter 3 - Switching Algebra and Logic Circuit]] — **66 สไลด์ (44 ภาพประกอบ):** Boole & Shannon, Switch & CMOS (NMOS/PMOS), เกตทั้ง 7 ตัว, CMOS Construction & 3-input NOR, Logical Completeness, ทฤษฎีบท **T1–T12** & Proofs, **DeMorgan & Bubble Pushing** (NAND/NOR), SOP/POS, **Example 1–7**, TTL Package Counts
- [[Chapter 4 - Karnaugh Map]] — **30 สไลด์ (25 ภาพประกอบ):** K-Map 2/3/4 ตัวแปร (Gray Code), Wrap-around, กับดัก **"Don't be greedy!"**, Don't Care (`X`), Prime Implicants & Essential PI, POS จาก $f'$, **5-var & 6-var K-Map**, Multiple Output (Gate Sharing), **Example 1–9**

## สรุปสอบ & ตรวจสอบความถูกต้อง
- [[DLD Exam Cheat Sheet & Slide Errata]] — ตารางสูตรย่อก่อนสอบครบทั้ง 4 บท + **Checklist K-Map** + **ตารางรวมจุดพิมพ์ผิดที่ตรวจพบในสไลด์ต้นฉบับ 14 รายการ**
- [[DLD Graph.canvas]] — แผนผัง Canvas แบบโต้ตอบได้

## แหล่งไฟล์ต้นฉบับ
- `Slide/Slide_DLD/2026 DLD-Slides Chap1.pdf` (12 หน้า)
- `Slide/Slide_DLD/2026 DLD-Slides Chap2.pdf` (35 หน้า)
- `Slide/Slide_DLD/2026 DLD-Slides Chap3.pdf` (66 หน้า)
- `Slide/Slide_DLD/2026 DLD-Slides Chap4.pdf` (30 หน้า)
- ภาพประกอบทั้งหมดเก็บอยู่ที่ `DLD/assets/` (98 ไฟล์ `DLD_Ch1_S003.png` – `DLD_Ch4_S030.png`)
