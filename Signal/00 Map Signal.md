# 🗺️ Map — Signal Chapter 1

> ศูนย์กลางโยงทุกเรื่องใน `Signal/` — เปิด `Graph view` (`Ctrl+G`) หรือ `Signal Graph.canvas` แล้วจะเห็นเส้นโยงเชื่อมถึงกันทั้งหมด

```mermaid
flowchart TD
  MAP["00 Map Signal"] --> CH1["[[Chapter 1 Complete]]"]
  MAP --> PDF1["[[PDF 1]]"]
  CH1 --> LEC["[[Lecture Notes Ch1]]"]
  CH1 --> EX["[[Exercises Ch1]]"]
  CH1 --> EVO["[[Even-Odd]]"]
  CH1 --> PER["[[Periodic]]"]
  CH1 --> EP["[[Energy-Power]]"]
  CH1 --> BASIC["[[Basic Signals]]"]
  CH1 --> OPS["[[Operations]]"]
  CH1 --> SYS["[[System Types]]"]
  PDF1 --> C2["[[คาบที่ 2]]"]

  EVO <-->|"Time Reflection x(-t)"| OPS
  PER -->|"Periodic เป็น Power เสมอ"| EP
  BASIC -->|"u(t), r(t) สร้างประตู/สัญญาณ"| OPS
  BASIC -->|"δ(t) Sifting + LTI → บท 2 Convolution"| SYS
  OPS -->|"Shift/Scale/Reflect มีผลต่อ Causal & TI"| SYS
  SYS -->|"วิเคราะห์สมการ/กราฟ I-O & LTI"| EX
```

## เส้นหลัก (Chapter 1 ฉบับสมบูรณ์)
- [[Chapter_1_Interactive_Lesson.html]] — **🎬 วิดีโอแอนิเมชันพากย์ไทย 16 บท (60 คลิป) + ห้องทดลอง 5-in-1 + คลังครบ 234 สไลด์ & Ex 1.1–1.50 + ฝึกสอบ & เฉลยลายมือ** (ออฟไลน์ 100%)
- [[Chapter 1 Complete]] — สรุปฉบับเต็มจาก `Chapter 1.pptx` (234 สไลด์ + 130 ภาพประกอบ) และวิดีโอบรรยาย 6 คาบ
- [[Lecture Notes Ch1]] — สรุปตามคาบเรียนจากวิดีโอ (16 พ.ย. – 2 ธ.ค. 2569) + อุปมา + คำเน้นสอบ
- [[Exercises Ch1]] — เฉลยแบบฝึกหัดท้ายบท (สไลด์ 214–232 พร้อมภาพเฉลยลายมือ) + แนวข้อสอบ 7 หัวข้อ (สไลด์ 233–234)
- [[PDF 1]] — สรุปย่อเดิมจาก Chapter 1.pdf
- [[คาบที่ 2]] — โน้ตภาพที่จดในห้องเรียน

## เส้นย่อย (เชื่อมโยงข้ามเรื่อง)
- [[Even-Odd]] — สมมาตร/ปฏิสมมาตร, แยกส่วน $x_e/x_o$, วิธีลัดคูณ/หาร, Ex 1.1–1.2 & แบบฝึกหัด 7 *(เชื่อมกับ Time Reflection)*
- [[Periodic]] — คาบ CT ($T$) vs DT ($N\in\mathbb{Z}^+$), $\Omega_0=2\pi k/N$, ค.ร.น., Ex 1.4, 1.8–1.13 & แบบฝึกหัด 1.1–1.4 *(เชื่อมกับ Power Signal)*
- [[Energy-Power]] — สูตร CT/DT, กฎเหล็ก 3 ข้อ + พิสูจน์, Ex 1.5–1.7 & แบบฝึกหัด 2
- [[Basic Signals]] — $u/\delta/r$ ("ปู่-พ่อ-ลูก"), Sifting property, Trig identities, $\sin/\exp/\text{complex exp}$ *(เชื่อมกับ Sifting → บท 2 และประตู $u-u$)*
- [[Operations]] — Range ops, Time Shift/Scale/Reflect, Downsampling, สร้างสัญญาณ Ex 1.14–1.17, ผสมตัวดำเนินการ Ex 1.18–1.19 & แบบฝึกหัด 3–4
- [[System Types]] — 6 คุณสมบัติ + ตรวจกราฟ I/O + LTI (Ex 1.20–1.50 & แบบฝึกหัด 5–6) *(เชื่อมกับ Accumulator: Causal + Invertible + Unstable)*

---
*วิธีดูเส้นเชื่อมโยงใน Obsidian: กด `Ctrl+G` (Graph View) หรือเปิด [[Signal Graph.canvas]]*
