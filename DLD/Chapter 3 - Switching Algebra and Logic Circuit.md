---
title: Chapter 3 — Switching Algebra and Logic Circuit
course: Digital Logic Design (CPE KKU)
chapter: 3
lecturer: อ.ดร.ดารณี หอมดี (Daranee Hormdee)
source: 2026 DLD-Slides Chap3.pdf (66 slides)
tags:
  - dld
  - chapter3
  - boolean-algebra
  - cmos
  - logic-gates
  - complete
---

# Chapter 3 — Switching Algebra and Logic Circuit

> [!info] ภาพรวมบทที่ 3
> บทที่ 3 ใหญ่และสำคัญที่สุดในเชิงทฤษฎีวงจรดิจิทัล ครอบคลุมครบทั้ง **66 สไลด์** — ตั้งแต่รากฐานของ George Boole & Claude Shannon, การทำงานของสวิตช์และทรานซิสเตอร์ **CMOS (NMOS/PMOS)**, เกตพื้นฐานครบ 7 ตัว (**AND, OR, NOT, NAND, NOR, XOR, XNOR**), Logical Completeness, ทฤษฎีบทพีชคณิตบูลีนครบ **T1–T12** + การพิสูจน์, กฎ **DeMorgan** และการแปลงเป็น NAND-NAND / NOR-NOR, รูปมาตรฐาน **SOP / POS**, ตัวอย่าง **Ex 1–7** จนถึงการลดรูปและเปรียบเทียบ TTL Package Count
> - ย้อนกลับ: [[Chapter 2 - Number Systems]] | สารบัญ: [[00 Map DLD]] | ถัดไป: [[Chapter 4 - Karnaugh Map]]

---

## สารบัญ

1. [[#1 รากฐานพีชคณิตบูลีนและ Switch Circuit — Slides 3–6]]
2. [[#2 ทรานซิสเตอร์ MOS และหลักการ CMOS — Slides 7–9]]
3. [[#3 ลอจิกเกตทั้ง 7 ชนิด — Slides 10–16, 36–37]]
4. [[#4 การสร้างเกตด้วย CMOS และ Practice 3-input NOR — Slides 17–23]]
5. [[#5 Logical Completeness — Slides 24–25]]
6. [[#6 สมบัติและทฤษฎีบท Switching Algebra (T1–T12) — Slides 26–31, 65–66]]
7. [[#7 สมการบูลีนกับวงจร และ Example 1 — Slides 32–35]]
8. [[#8 กฎ DeMorgan และการแปลง NAND-NAND / NOR-NOR — Slides 38–42]]
9. [[#9 รูปมาตรฐาน SOP (Minterm) และ POS (Maxterm) — Slides 43–48]]
10. [[#10 ตัวอย่างโจทย์ทั้งหมด (Example 2–7) — Slides 49–60]]
11. [[#11 การลดรูปวงจรและทางเลือกการสร้าง (TTL Package Count) — Slides 61–64]]

---

## 1 รากฐานพีชคณิตบูลีนและ Switch Circuit — Slides 3–6

### ประวัติศาสตร์สำคัญ (Slide 3)
- **ค.ศ. 1854 — George Boole:** ตีพิมพ์ *An Investigation into the Laws of Thought* เสนอระบบพีชคณิต 2 ค่า (`0` และ `1`) เพื่อตรวจสอบความจริง-เท็จของประพจน์
- **ค.ศ. 1938 — Claude Shannon:** เสนอในวิทยานิพนธ์ ป.โท ว่าพีชคณิตบูลีนใช้วิเคราะห์ **วงจรรีเลย์ (Relay)** ที่มี 2 สถานะได้ → จึงเป็นที่มาของคำว่า **"Switching Algebra"** และหน่วย **"bit"**

### Boolean Functions & Axioms (Slides 4–5)
- ต่างจากเลขคณิตทั่วไป (เช่น $2 \times 3 = 6$) เพราะ **Boolean functions** มีอินพุตและเอาต์พุตเป็นเลขฐานสองเท่านั้น
- เซตของค่า 2 ค่า: $\{0, 1\}$ หรือ $\{\text{false}, \text{true}\}$ หรือ $\{\text{low}, \text{high}\}$
- มีตัวดำเนินการแบบ **2 อินพุต (Binary)** 2 ตัว (AND, OR) และ **1 อินพุต (Unary)** 1 ตัว (NOT)

### Simple Switch Circuit (Slide 6)
- **Switch Open (เปิด):** ไม่มีกระแสไหล → หลอดดับ → $V_{\text{out}} = +2.9\text{ V}$ (Logic `"1"`)
- **Switch Closed (ปิด):** ลัดวงจรผ่านสวิตช์ → กระแสไหล → หลอดติด → $V_{\text{out}} = 0\text{ V}$ (Logic `"0"`)

![[DLD_Ch3_S006.png|580]]

---

## 2 ทรานซิสเตอร์ MOS และหลักการ CMOS — Slides 7–9

**MOS = Metal Oxide Semiconductor** มี 2 ชนิดที่ทำงาน **ตรงข้ามกัน (Complementary)**:

| ชนิด | ต่อกับไฟเลี้ยง | เมื่อ Gate = `1` (+V) | เมื่อ Gate = `0` (0V) | หน้าที่หลัก |
|---|---|---|---|---|
| **N-type (NMOS)** | **GND** (ล่าง) | **ปิดสวิตช์ (Short / นำกระแส)** | เปิดสวิตช์ (Open) | **Pull-DOWN** ดึง $V_{\text{out}}$ ลง `0` เมื่ออินพุตเป็น `1` |
| **P-type (PMOS)** | **+2.9V / $V_{DD}$** (บน) | เปิดสวิตช์ (Open) | **ปิดสวิตช์ (Short / นำกระแส)** | **Pull-UP** ดึง $V_{\text{out}}$ ขึ้น `1` เมื่ออินพุตเป็น `0` |

![[DLD_Ch3_S007.png|450]] ![[DLD_Ch3_S008.png|450]]

> [!summary] กฎเหล็กของวงจร CMOS (Slide 9)
> สำหรับทุกๆ ชุดอินพุตที่เข้ามา **เอาต์พุตต้องต่อเข้ากับ GND หรือ +V อย่างใดอย่างหนึ่งเท่านั้น — ห้ามต่อทั้งสองพร้อมกัน (ลัดวงจร) และห้ามลอย (floating)!**

![[DLD_Ch3_S009.png|540]]

*(หมายเหตุ: Slide 10 ทบทวนช่วงแรงดันดิจิทัลเช่นเดียวกับ [[Chapter 1 - Introduction]]: `"0"` = `0–0.5V`, **Illegal** = `0.5–2.4V`, `"1"` = `2.4–2.9V`; ค่าปกติของ `"1"` ในเทคโนโลยีต่างๆ เช่น `+5V, +3.3V, +2.9V, +1.1V`)*

![[DLD_Ch3_S010.png|560]]

---

## 3 ลอจิกเกตทั้ง 7 ชนิด — Slides 11–16, 36–37

| เกต | สัญลักษณ์สมการ | เงื่อนไขที่เอาต์พุตเป็น `1` | `00` | `01` | `10` | `11` |
|---|---|---|---|---|---|---|
| **AND** | $x \cdot y,\; xy,\; x \land y$ *(product term)* | `1` เมื่อ **ทุกอินพุตเป็น `1`** | 0 | 0 | 0 | **1** |
| **OR** | $x + y,\; x \lor y$ *(sum term)* | `1` เมื่อ **มีอินพุตเป็น `1` อย่างน้อย 1 ตัว** | 0 | **1** | **1** | **1** |
| **NOT** | $\bar{x},\; x',\; \sim x$ *(inverter/complement)* | `1` เมื่ออินพุตเป็น `0` | `x=0→1` | `x=1→0` | — | — |
| **NAND** | $\overline{xy},\; (xy)'$ | `1` เมื่อ **มีอินพุตใดอินพุตหนึ่งเป็น `0`** | **1** | **1** | **1** | 0 |
| **NOR** | $\overline{x+y},\; (x+y)'$ | `1` เมื่อ **ทุกอินพุตเป็น `0`** | **1** | 0 | 0 | 0 |
| **XOR** *(Unequivalent)* | $x \oplus y = x'y + xy'$ | `1` เมื่ออินพุต **ต่างกัน** (ตัวเดียวเป็น `1`) | 0 | **1** | **1** | 0 |
| **XNOR** *(Equivalent)* | $(x \oplus y)' = xy + x'y'$ | `1` เมื่ออินพุต **เหมือนกัน** | **1** | 0 | 0 | **1** |

![[DLD_Ch3_S011.png|580]]

ภาพสไลด์แต่ละเกต:
![[DLD_Ch3_S012.png|280]] ![[DLD_Ch3_S013.png|280]] ![[DLD_Ch3_S014.png|280]]
![[DLD_Ch3_S015.png|280]] ![[DLD_Ch3_S016.png|280]] ![[DLD_Ch3_S036.png|280]] ![[DLD_Ch3_S037.png|280]]

---

## 4 การสร้างเกตด้วย CMOS และ Practice 3-input NOR — Slides 17–23

| เกต | โครงสร้าง **Pull-Up (PMOS ด้านบน)** | โครงสร้าง **Pull-Down (NMOS ด้านล่าง)** | วิธีสร้างแบบย่อ |
|---|---|---|---|
| **Inverter (NOT)** (S17) | 1 PMOS | 1 NMOS | In=0 → P นำ (Out=1); In=1 → N นำ (Out=0) |
| **NOR** (S18) | **อนุกรม (Serial)** | **ขนาน (Parallel)** | Out=1 เฉพาะเมื่อ A=0 AND B=0 |
| **OR** (S19) | NOR + Inverter | — | เติม CMOS Inverter ต่อท้าย NOR |
| **NAND** (S20) | **ขนาน (Parallel)** | **อนุกรม (Serial)** | Out=0 เฉพาะเมื่อ A=1 AND B=1 |
| **AND** (S21) | NAND + Inverter | — | เติม CMOS Inverter ต่อท้าย NAND |

> [!tip] เคล็ดลับจำ CMOS แบบไม่มีวันสลับ
> - **ด้านล่าง (NMOS = จริง/ON เมื่ออินพุตเป็น 1):**
>   - **NAND** (`(AB)'`) → ต้องการดึงลง `0` เมื่อ `A AND B` → ต่อ **NMOS อนุกรม**, **PMOS ขนาน**
>   - **NOR** (`(A+B)'`) → ต้องการดึงลง `0` เมื่อ `A OR B` → ต่อ **NMOS ขนาน**, **PMOS อนุกรม**
> - **ด้านบน (PMOS) กับด้านล่าง (NMOS) จะสลับอนุกรม↔ขนานกันเสมอ!**
> - AND/OR ใน CMOS ต้องใช้ **NAND+NOT** หรือ **NOR+NOT** (6 ทรานซิสเตอร์) จึงมี **NAND และ NOR เร็วกว่าและเล็กกว่า AND/OR เสมอ!**

![[DLD_Ch3_S017.png|360]] ![[DLD_Ch3_S018.png|360]] ![[DLD_Ch3_S019.png|360]]
![[DLD_Ch3_S020.png|360]] ![[DLD_Ch3_S021.png|360]]

*(Slide 22 แสดงเกต 3 อินพุต เช่น `ABC`, `(ABC)'` ทำได้ทั้งต่อเกต 2 อินพุตซ้อนกัน หรือสร้างเป็น CMOS ตัวเดียว)*

![[DLD_Ch3_S022.png|550]]

### Practice Solution (Slide 23): 3-input NOR gate ด้วย CMOS
- **Pull-Up Network (ด้านบน):** นำ **PMOS 3 ตัว** (รับอินพุต $A, B, C$) ต่อ **อนุกรม (Series)** กันระหว่าง $+V_{DD}$ กับ $Out$
- **Pull-Down Network (ด้านล่าง):** นำ **NMOS 3 ตัว** (รับอินพุต $A, B, C$) ต่อ **ขนาน (Parallel)** กันระหว่าง $Out$ กับ GND
- ตรวจสอบ: $Out = 1$ ก็ต่อเมื่อ $A = B = C = 0$ (PMOS ทั้ง 3 นำพร้อมกัน และ NMOS ทั้ง 3 ปิดหมด)

---

## 5 Logical Completeness — Slides 24–25

**Logical Completeness:** สามารถสร้าง **Truth Table ใดก็ได้** โดยใช้แค่เกต **`AND`, `OR`, `NOT`** เพียง 3 ชนิด:
1. นำทุกแถวที่เอาต์พุตเป็น **`1`** มาสร้างเป็น **AND term** (ถ้าอินพุตเป็น `0` ให้ใส่ `NOT`)
2. นำผลลัพธ์จากทุก AND gate มาเข้า **`OR` gate**

![[DLD_Ch3_S024.png|580]]

### Practice Solution (Slide 25)
ตาราง: `(0,0)→0, (0,1)→1, (1,0)→1, (1,1)→0` (คือ XOR!)
- แถวที่ให้ `C = 1`: `(A=0, B=1)` → $A'B$ และ `(A=1, B=0)` → $AB'$
- สมการ: **$C = A'B + AB'$** (ใช้ NOT 2 ตัว, AND 2 ตัว, OR 1 ตัว)

![[DLD_Ch3_S025.png|450]]

---

## 6 สมบัติและทฤษฎีบท Switching Algebra (T1–T12) — Slides 26–31, 65–66

### ลำดับความสำคัญของตัวดำเนินการ (Slide 26)
1. วงเล็บ (จากในสุดออกนอกสุด)
2. **Negation** (NOT / `'`)
3. **Multiplication** (AND / $\cdot$)
4. **Addition** (OR / $+$)

### ตารางทฤษฎีบทครบทั้ง 12 ข้อ (Duality Principle: สลับ `0↔1` และ `AND↔OR` สมการยังคงเป็นจริง!)

| รหัส | ชื่อ | รูปฝั่ง OR (Sum) | รูปฝั่ง AND (Product — Dual) |
|---|---|---|---|
| **T1** | Identities | $x + 0 = x$ | $x \cdot 1 = x$ |
| **T2** | Null elements | $x + 1 = 1$ | $x \cdot 0 = 0$ |
| **T3** | Idempotency | $x + x = x$ | $x \cdot x = x$ |
| **T4** | Involution | $(x')' = x$ | *(self-dual)* |
| **T5** | Complements | $x + x' = 1$ | $x \cdot x' = 0$ |
| **T6** | Commutativity | $x + y = y + x$ | $x \cdot y = y \cdot x$ |
| **T7** | Associativity | $(x + y) + z = x + (y + z)$ | $(x \cdot y) \cdot z = x \cdot (y \cdot z)$ |
| **T8** | **Distributivity** | $xy + xz = x(y + z)$ | **$(x+y)(x+z) = x + yz$** *(ระวัง! ต่างจากพีชคณิตทั่วไป)* |
| **T9** | **Covering (Absorption)** | $x + xy = x$ | $x(x + y) = x$ |
| **T10** | **Combining** | $xy + xy' = x$ | $(x + y)(x + y') = x$ |
| **T11** | **Elimination** | $x + x'y = x + y$ | $x(x' + y) = xy$ |
| **T12** | **Consensus** | $xy + x'z + yz = xy + x'z$ | $(x+y)(x'+z)(y+z) = (x+y)(x'+z)$ |

![[DLD_Ch3_S027.png|450]] ![[DLD_Ch3_S029.png|450]]

### วิธีพิสูจน์ (Slides 28, 30–31, 65–66)
1. **Perfect Induction (ลองครบทุกกรณีใน Truth Table):**
   - **T3 ($x+x=x$, $x \cdot x = x$):** เช็ค $x=0$ (`0+0=0, 0·0=0`) และ $x=1$ (`1+1=1, 1·1=1`) (Slide 28)
   - **T8 ($(x+y)(x+z) = x + yz$):** เทียบ LHS และ RHS ครบทั้ง 8 แถว → ได้ `0,0,0,1,1,1,1,1` เหมือนกันทุกแถว (Slide 30)
2. **Algebraic Proof (ใช้ทฤษฎีบทก่อนหน้า):**
   - **T9 Covering (Slide 31):**
     - $x + xy = x(1 + y) = x \cdot 1 = x$
     - $x(x + y) = xx + xy = x + xy = x$
   - **T12 Consensus — SOP (Slide 65):**
     $$xy + x'z + yz = xy + x'z + yz(x + x') = xy + x'z + xyz + x'yz = xy(1+z) + x'z(1+y) = xy + x'z$$
   - **T12 Consensus — POS (Slide 66):**
     $$(x+y)(x'+z)(y+z) = (x+y)(x'+z)(y+z+xx') = (x+y)(x'+z)(x+y+z)(x'+y+z)$$
     $$= [(x+y)(1+z)]\cdot[(x'+z)(1+y)] = (x+y)(x'+z)$$

![[DLD_Ch3_S028.png|420]] ![[DLD_Ch3_S030.png|420]]

---

## 7 สมการบูลีนกับวงจร และ Example 1 — Slides 32–35

- **Slide 32:** $z = x' + y'$ (ใช้ NOT 2 ตัว + OR 1 ตัว)
- **Slide 33:** วงจรเปรียบเทียบ T12 Consensus: `XY + X'Z + YZ` (3 AND + 3-in OR) ลดเหลือแค่ `XY + X'Z` (2 AND + 2-in OR)!
- **Example 1 (Slides 34–35):** วาดวงจรของทั้งสองข้างของกฎการแจกแจง $a + bc = (a + b)(a + c)$
  - ฝั่งซ้าย `a + bc`: ใช้ AND 1 ตัว (`bc`) + OR 1 ตัว (`a + bc`) — **2 เกต**
  - ฝั่งขวา `(a+b)(a+c)`: ใช้ OR 2 ตัว + AND 1 ตัว — **3 เกต**

![[DLD_Ch3_S032.png|300]] ![[DLD_Ch3_S033.png|360]] ![[DLD_Ch3_S035.png|360]]

---

## 8 กฎ DeMorgan และการแปลง NAND-NAND / NOR-NOR — Slides 38–42

> [!summary] กฎ DeMorgan (ออกสอบ 100%)
> $$(x + y)' = x' \cdot y' \qquad\text{และ}\qquad (x \cdot y)' = x' + y'$$
> **ท่องง่ายๆ:** *"ผ่าบาร์เปลี่ยนเครื่องหมาย"* (`+` ↔ `·`) หรือในรูปวงจร: *"เปลี่ยน AND ↔ OR ให้กลับทั้งอินพุตและเอาต์พุต"*

![[DLD_Ch3_S038.png|450]] ![[DLD_Ch3_S039.png|450]]

### Bubble Pushing: แปลงวงจร 2 ชั้นให้เป็นเกตชนิดเดียวกันหมด (Slides 40–42)
- **OR-AND → NOR-NOR (Slide 40):** เติมคู่ bubble ที่สายเชื่อมระหว่างชั้น → ชั้นหน้าเป็น **NOR**, ชั้นหลังเป็น bubble-input AND ซึ่งตาม DeMorgan คือ **NOR**!
- **AND-OR → NAND-NAND (Slide 41):** เติมคู่ bubble ที่สายเชื่อมระหว่างชั้น → ชั้นหน้าเป็น **NAND**, ชั้นหลังเป็น bubble-input OR ซึ่งตาม DeMorgan คือ **NAND**!
- **ตัวอย่าง Slide 42:** $F = XY + X'Z = [(XY)' \cdot (X'Z)']'$

![[DLD_Ch3_S040.png|360]] ![[DLD_Ch3_S041.png|360]] ![[DLD_Ch3_S042.png|360]]

---

## 9 รูปมาตรฐาน SOP (Minterm) และ POS (Maxterm) — Slides 43–48

ทุกนิพจน์ลอจิกเขียนได้ 2 รูปแบบมาตรฐาน:

| คุณสมบัติ | **SOP (Sum-of-Products)** | **POS (Product-of-Sums)** |
|---|---|---|
| **ชื่อแต่ละเทอมมาตรฐาน** | **Minterm** ($m_i$) | **Maxterm** ($M_i$) |
| **เลือกแถวไหนจาก Truth Table?** | แถวที่เอาต์พุต = **`1`** | แถวที่เอาต์พุต = **`0`** |
| **กฎการใส่ Complement (`'`)** | อินพุต **`0`** → ใส่ `'`; อินพุต `1` → ไม่ใส่ | อินพุต **`1`** → ใส่ `'`; อินพุต `0` → ไม่ใส่ |
| **การนำเทอมมารวมกัน** | นำ Product terms มา **OR (`+`)** กัน | นำ Sum terms มา **AND (`·`)** กัน |

- **ตัวอย่าง SOP (Slide 45):** แถวที่ `Z = 1` คือ `00, 10, 11` → $Z = X'Y' + XY' + XY$ (แต่ลดรูปได้เป็น $Z = X + Y'$!)
- **ตัวอย่าง POS (Slide 47):** แถวที่ `Z = 0` คือ `01, 10` → $Z = (X + Y')(X' + Y)$ (กระจายเช็คได้ $XY + X'Y'$)
- **ตัวอย่าง POS (Slide 48):** แถวที่ `Z = 0` คือ `01, 11` → $Z = (X + Y')(X' + Y')$ (กระจายได้ $XY' + X'Y' = Y'$)

![[DLD_Ch3_S045.png|360]] ![[DLD_Ch3_S047.png|340]] ![[DLD_Ch3_S048.png|340]]

---

## 10 ตัวอย่างโจทย์ทั้งหมด (Example 2–7) — Slides 49–60

### Example 2 (Slides 49–50) — จำแนกชนิดนิพจน์
- **a. `ab'`:** product of two literals / sum of 1 product term / product of two sum terms
- **b. `a'b + ad`:** sum of two product terms (SOP)
- **c. `(a + b)(b + a'd)`:** **none** (เทอมที่สองไม่ใช่ sum term)
- **d. `a' + b'`:** sum of two product terms / sum of two literals / product of one sum term

### Example 3 (Slides 51–52) — หานิพจน์จากวงจรแล้วแปลงเป็น SOP
จากวงจรใน Slide 51: $x = a \oplus b = a'b + ab'$, $y = (c + d)'$, $g = (xy)'$
- **Algebraic expression:** $g = x' + y' = (a'b + ab')' + c + d$
- **SOP form:** **$g = ab + a'b' + c + d$**

> [!warning] ข้อสังเกตจากสไลด์ (Slide 52)
> สไลด์ลืมพิมพ์เครื่องหมาย prime `'` หลังวงเล็บ `(a'b + ab')` ในบรรทัดแรก แต่บรรทัด SOP ได้คำตอบถูกต้องเป็น `ab + a'b' + c + d`

![[DLD_Ch3_S051.png|450]] ![[DLD_Ch3_S052.png|400]]

### Example 4 (Slides 53–54) — สร้าง Truth Table จาก $F = XY' + YZ + X'Y'Z'$
| $XYZ$ | $XY'$ | $YZ$ | $X'Y'Z'$ | **$F$** |
|---|---|---|---|---|
| `000` | 0 | 0 | 1 | **1** |
| `001` | 0 | 0 | 0 | **0** |
| `010` | 0 | 0 | 0 | **0** |
| `011` | 0 | 1 | 0 | **1** |
| `100` | 1 | 0 | 0 | **1** |
| `101` | 1 | 0 | 0 | **1** |
| `110` | 0 | 0 | 0 | **0** |
| `111` | 0 | 1 | 0 | **1** |

![[DLD_Ch3_S054.png|450]]

### Example 5 (Slides 55–56) — แปลงเป็น SOP
$$\begin{aligned}
(w + x' + z)(x + y + z)(w' + y + z') &= [z + (w + x')(x + y)](w' + y + z') \\
&= (z + wx + x'y)(w' + y + z') \\
&= z(w' + y) + z'(wx + x'y) \\
&= \mathbf{w'z + yz + wxz' + x'yz'}
\end{aligned}$$

> [!warning] ข้อสังเกตจากสไลด์ (Slides 55–56)
> โจทย์บนสไลด์พิมพ์ผิดเป็น `(w + x' + z)(w' + v + z)(x + v + z)` (ใช้ตัวแปร `v` และไม่มี `z'`) แต่ในเฉลย Slide 56 แก้ตัวแปรเป็น `y` และ `z'` ให้ตรงกับโจทย์ต้นฉบับในตำรา คือ **`(w + x' + z)(x + y + z)(w' + y + z')`**!

![[DLD_Ch3_S056.png|460]]

### Example 6 (Slides 57–58) — แปลง $a'c'd + a'cd' + bc$ เป็น POS
$$\begin{aligned}
a'c'd + a'cd' + bc &= c(b + a'd') + c'a'd \\
&= (c + a'd)(c' + b + a'd') \\
&= \mathbf{(c + a')(c + d)(c' + b + a')(c' + b + d')}
\end{aligned}$$

> [!warning] ข้อสังเกตจากสไลด์ (Slide 58)
> บรรทัดสุดท้ายในสไลด์พิมพ์วงเล็บแรกผิดเป็น `(c + d')` ซึ่งจริงๆ มาจากการกระจาย `(c + a'd) = (c + a')(c + d)` → ต้องเป็น **`(c + a')(c + d)`**!

![[DLD_Ch3_S058.png|460]]

### Example 7 (Slides 59–60) — สร้างด้วย 2-input NAND gates เท่านั้น (8 เกต, ห้ามใช้ NAND เป็น NOT)
$$f = w'y' + xyz + wyz' + x'y'z = y'(w' + x'z) + y(xz + wz')$$
- ฝั่งบน `y(xz + wz')`: 4 NAND gates → `[(xz)' · (wz')']' = xz + wz'` แล้ว NAND กับ `y` → `[y(xz + wz')]'`
- ฝั่งล่าง `y'(w' + x'z)`: 3 NAND gates → `[(x'z)' · w]' = w' + x'z` แล้ว NAND กับ `y'` → `[y'(w' + x'z)]'`
- เกตสุดท้าย (ตัวที่ 8): NAND สองฝั่งรวมกัน → ได้ $f$ ตามต้องการ!

> [!tip] ทำไมอินพุต `w` สีแดงจึงไม่ต้องมี prime `'`?
> เพราะ `(x'z)'` NAND `w` = $[w \cdot (x'z)']' = w' + x'z$ ตาม DeMorgan พอดี! นี่คือเหตุผลที่อาจารย์เน้นสีแดงที่ `w'` ในสมการ และ `w` ที่ขาเกตบนสไลด์ 60

![[DLD_Ch3_S060.png|550]]

---

## 11 การลดรูปวงจรและทางเลือกการสร้าง (TTL Package Count) — Slides 61–64

### เป้าหมายของ Logic Minimisation (Slides 61–62)
1. **ลดจำนวน literals** (จำนวนขาอินพุตของเกต → เกตเร็วขึ้นและลดปัญหา fan-in จำกัด)
2. **ลดจำนวนเกต / จำนวนแพ็กเกจ IC** (ลดต้นทุนการผลิต)
3. **ลดจำนวนชั้นของเกต (Levels)** (ลด Propagation Delay — แต่ปกติ minimum delay อาจต้องใช้เกตมากขึ้น)

### Alternative Logic Implementations (Slides 63–64)
ตัวอย่างฟังก์ชัน 3 ตัวแปรที่มี `Z = 1` ที่ `001, 011, 101, 110`:
- **$Z_1 = ABC' + A'C + B'C$** *(Two-Level SOP)*
  - **3 TTL packages:** `1× 6-INVs` (ชุดแรกไม่นับรวม), `1× 3-input AND`, `1× 3-input OR`
- **$Z_2 = (AB \cdot C') + ((AB)' \cdot C)$** *(Multi-Level)*
  - ข้อดี: ลด Fan-in ของเกตเหลือ 2 อินพุต
  - **3 TTL packages:** `1× 6-INVs`, `1× 2-input ANDs`, `1× 2-input OR`
- **$Z_3 = AB \oplus C$** *(Complex Gate: XOR)*
  - ข้อดี: **ใช้เกตน้อยที่สุด!**
  - **2 TTL packages:** `1× 2-input AND`, `1× 2-input XOR`

![[DLD_Ch3_S063.png|360]] ![[DLD_Ch3_S064.png|480]]

---

## เชื่อมโยงไปบทถัดไป
- แทนที่จะลดรูปด้วยมือด้วยทฤษฎีบท T1–T12 ใช้แผนผังภาพที่เร็วและไม่พลาด → [[Chapter 4 - Karnaugh Map]]
- สรุปสูตร T1–T12 + DeMorgan + errata ทั้งหมด → [[DLD Exam Cheat Sheet & Slide Errata]]
