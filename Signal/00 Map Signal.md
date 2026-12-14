# 🗺️ Map — Signal Chapter 1

> ศูนย์กลางโยงทุกเรื่องใน `Signal/` — เปิด `Graph view` แล้วจะเห็นเส้นโยงออกไป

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
  EVO <--> PER
  PER <--> EP
  BASIC <--> OPS
  OPS <--> SYS
  SYS --> EX
```

## เส้นหลัก (Chapter 1 ฉบับสมบูรณ์)
- [[Chapter 1 Complete]] — สรุปฉบับเต็มจาก `Chapter 1.pptx` (234 สไลด์) + วิดีโอบรรยาย 6 คาบ
- [[Lecture Notes Ch1]] — สรุปตามคาบเรียนจากวิดีโอ (16 พ.ย. – 2 ธ.ค. 2569) + คำเน้นสอบ
- [[Exercises Ch1]] — เฉลยแบบฝึกหัดท้ายบท (สไลด์ 214–232) + แนวข้อสอบ 7 หัวข้อ (สไลด์ 233–234)
- [[PDF 1]] — สรุปย่อเดิมจาก Chapter 1.pdf
- [[คาบที่ 2]] — โน้ตภาพที่จดในห้องเรียน

## เส้นย่อย (แตกหัวข้อให้กราฟแน่น)
- [[Even-Odd]] — คู่/คี่ + แยกส่วน + Ex 1.1–1.2 & แบบฝึกหัด 7
- [[Periodic]] — คาบ CT/DT + Ex 1.4, 1.8–1.13 & แบบฝึกหัด 1.1–1.4
- [[Energy-Power]] — E/P + Ex 1.5–1.7, ทฤษฎี 3 ข้อ & แบบฝึกหัด 2
- [[Basic Signals]] — u/δ/r/sin/exp/complex + sifting + ปู่-พ่อ-ลูก
- [[Operations]] — range ops, shift/scale/reflect, ประตู u-r, Ex 1.14–1.19 & แบบฝึกหัด 3–4
- [[System Types]] — Memory/Causal/BIBO/Linear/T-Invariant/Invertible/LTI + Ex 1.20–1.50 & แบบฝึกหัด 5–6

---
*วิธีดูเส้น: `Ctrl+G` (Graph) / โน้ตนี้ `...` → Open local graph*
