# 📚 obsidian-note

คลังโน้ตสรุปบทเรียนและการอบรมในรูปแบบ **Obsidian Vault** (รองรับสมการ LaTeX, Callouts, แผนผัง Mermaid, Canvas, Graph View และภาพประกอบสไลด์/เฉลยลายมือครบถ้วน)

---

## 📂 โครงสร้างภายใน Vault

- **`Signal/`** — โน้ตวิชา **EN 812102 Circuits, Signals and Systems** (อ.ดร.นวภัค เอื้ออนันต์)
  - `Chapter_1_Interactive_Lesson.html` — วิดีโอแอนิเมชันพากย์ไทย 16 บท (60 คลิป) + ห้องทดลอง 5-in-1 + ครบ 234 สไลด์ & 50 ตัวอย่าง (Ex 1.1–1.50) + ฝึกสอบ & เฉลยลายมือ (ออฟไลน์ 100%)
  - `00 Map Signal.md` — แผนที่หลักเชื่อมโยงทุกหัวข้อในบทที่ 1
  - `Signal Graph.canvas` — แผนผังแบบ Canvas ดูความสัมพันธ์ของทุกโน้ต
  - `Chapter 1 Complete.md` — สรุปฉบับสมบูรณ์จาก `Chapter 1.pptx` (234 สไลด์) + วิดีโอเลกเชอร์ 6 คาบ
  - `Lecture Notes Ch1.md` — สรุปเรียงตามคาบเรียน + อุปมา + จุดเน้นสอบจากอาจารย์
  - `Exercises Ch1.md` — โจทย์และเฉลยแบบฝึกหัดท้ายบท (พร้อมภาพเฉลยลายมือ) + แนวข้อสอบ 7 หัวข้อ
  - โน้ตย่อยเจาะลึก: `Even-Odd.md`, `Periodic.md`, `Energy-Power.md`, `Basic Signals.md`, `Operations.md`, `System Types.md`, `PDF 1.md`, `คาบที่ 2.md`
  - `assets/` — ภาพประกอบสไลด์ กราฟ สมการ และเฉลยลายมือ (`Ch1_S004.png` – `Ch1_S232.png`)
- **`Slide/`** — ไฟล์สไลด์ต้นฉบับ (`Slide_Signal/`, `Slide_DLD/`)
- **`DLD/`** — โน้ตวิชา **Digital Logic Design (CPE KKU)** (อ.ดร.ดารณี หอมดี) — ครบทั้ง 4 บท (143 สไลด์ + 98 ภาพประกอบ)
  - `DLD_Interactive_Studio.html` — สตูดิโอโต้ตอบ (ออฟไลน์ 100%): K-Map Lab สด (QM Solver), เลขฐาน/2's Comp/IEEE 754, CMOS Simulator & 7-Segment, ฝึกสอบ 24 ข้อ, คลังสไลด์ & Errata 14 จุด
  - `00 Map DLD.md` — แผนที่หลักเชื่อมโยงบทที่ 1–4
  - `DLD Graph.canvas` — แผนผังแบบ Canvas ดูความสัมพันธ์ของทุกบท
  - `Chapter 1 - Introduction.md` — กระบวนการออกแบบ, Digital/Analog, Voltage Margins, Combinational vs Sequential, Truth Table, Don't Care (7-Segment)
  - `Chapter 2 - Number Systems.md` — เลขฐาน, Unsigned/Signed, 1's/2's Complement, Sign Extension, Overflow, BCD, Hex, Fixed-Point, IEEE 754 32-bit
  - `Chapter 3 - Switching Algebra and Logic Circuit.md` — Boole & Shannon, CMOS, ลอจิกเกต 7 ชนิด, T1–T12, DeMorgan, SOP/POS, Example 1–7, TTL Package Counts
  - `Chapter 4 - Karnaugh Map.md` — K-Map 2–6 ตัวแปร, Gray Code, Don't be Greedy, Don't Care, PI/EPI, POS, Multiple Output, Example 1–9
  - `DLD Exam Cheat Sheet & Slide Errata.md` — สรุปสูตรสอบ + Checklist + รวมจุดพิมพ์ผิดในสไลด์ต้นฉบับ
  - `assets/` — ภาพประกอบสไลด์ วงจร CMOS และ K-Map (`DLD_Ch1_S003.png` – `DLD_Ch4_S030.png`)
- **`DesignTjinking/`** — โน้ตอบรม *Mastering Design Thinking for Innovation*

---

## 🛠️ สิ่งที่ต้องเตรียมก่อนใช้งาน

1. **โปรแกรม Obsidian** (ฟรี) — ดาวน์โหลดได้ที่ [obsidian.md](https://obsidian.md/)
2. **Git** *(แนะนำสำหรับคนที่ต้องการอัปเดตโน้ตตามเรื่อยๆ)* — ดาวน์โหลดได้ที่ [git-scm.com](https://git-scm.com/)

---

## 🚀 ขั้นตอนการ Clone และนำไปใช้งาน

### ขั้นตอนที่ 1: ดาวน์โหลด Vault ลงเครื่อง

#### วิธีที่ A: ใช้คำสั่ง `git clone` (แนะนำ — อัปเดตเนื้อหาใหม่ได้ง่าย)
เปิด Terminal / PowerShell / Command Prompt ในโฟลเดอร์ที่ต้องการเก็บโน้ต แล้วรัน:

```bash
git clone https://github.com/FirstPrinciples-Sun/obsidian-note.git
```

จะได้โฟลเดอร์ชื่อ `obsidian-note` อยู่ในเครื่อง

#### วิธีที่ B: ดาวน์โหลดเป็นไฟล์ ZIP (สำหรับคนไม่ได้ติดตั้ง Git)
1. ไปที่หน้า GitHub: `https://github.com/FirstPrinciples-Sun/obsidian-note`
2. กดปุ่มสีเขียว **`<> Code`** → เลือก **`Download ZIP`**
3. แตกไฟล์ ZIP ไปไว้ในโฟลเดอร์ที่ต้องการ (เช่น `Documents/obsidian-note`)

---

### ขั้นตอนที่ 2: เปิดใช้งานใน Obsidian

1. เปิดโปรแกรม **Obsidian**
2. ในหน้าต่างเลือก Vault ให้กด **`Open folder as vault`** *(เปิดโฟลเดอร์เป็นห้องนิรภัย)* → กด **`Open`**
3. เลือกโฟลเดอร์ **`obsidian-note`** ที่ clone หรือแตกไฟล์ไว้ในขั้นตอนที่ 1
4. เมื่อเข้ามาใน Vault แล้ว:
   - เปิดไฟล์ `Signal/00 Map Signal.md` เพื่อดูสารบัญรวมทั้งหมด
   - หรือเปิด `Signal/Signal Graph.canvas` เพื่อดูแผนผังภาพรวมแบบลากดูได้

> [!NOTE]
> ตัว Vault ตั้งค่าธีม **Minimal** และเปิดใช้ Core Plugins (Graph View, Canvas, Backlinks, Properties, Outline) ไว้พร้อมใช้งานทันที

---

## 🧭 คีย์ลัดแนะนำใน Obsidian

| คีย์ลัด | หน้าที่ |
|---|---|
| `Ctrl + O` (macOS: `Cmd + O`) | ค้นหาและเปิดโน้ตอย่างรวดเร็ว (Quick Switcher) |
| `Ctrl + G` (macOS: `Cmd + G`) | เปิด **Graph View** ดูเส้นเชื่อมโยงความรู้ทั้งหมด |
| `Ctrl + Shift + F` | ค้นหาข้อความทุกหน้าใน Vault |
| `Ctrl + E` | สลับโหมดแก้ไข (Editing) ↔ โหมดอ่าน (Reading View) |

---

## 🔄 วิธีอัปเดตโน้ตเมื่อมีเนื้อหาใหม่ (สำหรับคนที่ Clone ด้วย Git)

เมื่อมีการเพิ่มบทเรียนหรืออัปเดตโน้ตใหม่บน GitHub ให้เข้าไปในโฟลเดอร์ `obsidian-note` แล้วรัน:

```bash
cd obsidian-note
git pull
```

> **ข้อควรระวัง:** หากต้องการรับอัปเดตผ่าน `git pull` ได้ตลอดโดยไม่ติด Conflict แนะนำ **อย่าแก้ไขไฟล์โน้ตต้นฉบับโดยตรง** (หากต้องการจดเพิ่ม แนะนำให้สร้างโน้ตใหม่แยกเป็นไฟล์ส่วนตัว เช่น `My Notes.md`) และในบางครั้ง Obsidian จะแก้ไฟล์ `.obsidian/workspace.json` อัตโนมัติตอนเปิดใช้งาน ถ้า `git pull` แจ้งเตือนไฟล์นี้ชน ให้รัน:
> ```bash
> git checkout -- .obsidian/workspace.json
> git pull
> ```

---

## 💡 หมายเหตุเมื่อเปิดอ่านบนหน้าเว็บ GitHub

ไฟล์ใน Vault นี้เขียนด้วย **Obsidian Flavored Markdown** (เช่น `[[Wikilink]]`, `![[ภาพประกอบ.png]]`, Callouts `> [!note]`, และไฟล์ `.canvas`) ซึ่งบนหน้าเว็บ GitHub อาจแสดงผลไม่ครบหรือไม่เห็นรูปที่ฝังไว้ **แนะนำให้เปิดผ่านแอป Obsidian โดยตรง** เพื่อความสมบูรณ์และอ่านเข้าใจง่ายที่สุด
