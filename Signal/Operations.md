---
title: Signal Operations (ตัวดำเนินการกับสัญญาณ)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - operations
---

# Signal Operations (ตัวดำเนินการพื้นฐานสำหรับสัญญาณ)

- กลับไป: [[Chapter 1 Complete#6 ตัวดำเนินการกับสัญญาณ (Signal Operations) — Slides 97–148|Chapter 1 Complete]] | [[PDF 1#7 ตัวดำเนินการกับสัญญาณ (Operations)|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Basic Signals]] | [[System Types]] | [[Even-Odd]] | [[Exercises Ch1#ข้อ 3: เขียนสมการสัญญาณและแปลงรูปกราฟ CT (Slides 219–221)|แบบฝึกหัด 3–4]]

---

## 1. กระทำกับค่าของสัญญาณ — Range Operations (Slides 98–105)

ทำแบบ **จุดต่อจุด (Point-by-point)** ทั้ง CT และ DT:
- บวก $y = x_1 + x_2$, ลบ $y = x_1 - x_2$, คูณสัญญาณ $y = x_1 \cdot x_2$, หาร $y = x_1 / x_2$
- คูณค่าคงที่ $y(t) = c\,x(t)$: $|c|>1$ ขยายตามแนวตั้ง ($2x(t)$), $0<|c|<1$ ย่อตามแนวตั้ง ($0.5x(t)$)
- อินทิเกรต $\int$ และหาอนุพันธ์ $\frac{d}{dt}$

![[Ch1_S098.png|300]] ![[Ch1_S099.png|300]] ![[Ch1_S100.png|300]]
![[Ch1_S101.png|300]] ![[Ch1_S102.png|300]] ![[Ch1_S103.png|300]]
![[Ch1_S104.png|400]]

---

## 2. กระทำกับตัวแปรเวลา — Domain Operations (Slides 106–116)

1. **Time Shifting:** แทน $t \to t - t_0$ (หรือ $n \to n - n_0$)
   - $t_0 > 0$ ($x(t-2)$): เลื่อน**ขวา** = **Time Delay** | $t_0 < 0$ ($x(t+1)$): เลื่อน**ซ้าย** = **Time Advance**
2. **Time Scaling:** คูณตัวแปรเวลาด้วย $a > 0$
   - **CT ($y(t)=x(at)$):** $0<a<1$ ยืดออก (Slow Motion 0.5x), $a>1$ หดสั้นลง (Fast Forward 2x)
   - **DT ($y(n)=x(an)$):** **$a$ ต้องเป็นจำนวนเต็ม $> 1$ เท่านั้น** (เพราะ $n\in\mathbb{Z}$) = **Downsampling** เช่น $x(2n)$ ลดครึ่ง, $x(3n)$ เหลือ $1/3$
3. **Time Reflection:** คูณตัวแปรเวลาด้วย $-1$ → $y(t)=x(-t), y(n)=x(-n)$ (พลิกซ้าย-ขวา รอบแกน $t=0$ หรือ $n=0$)

![[Ch1_S108.png|450]] ![[Ch1_S109.png|450]]
![[Ch1_S110.png|450]] ![[Ch1_S111.png|450]]
![[Ch1_S113.png|450]] ![[Ch1_S114.png|450]]
![[Ch1_S115.png|450]] ![[Ch1_S116.png|450]]

---

## 3. การสร้างสัญญาณซับซ้อนด้วยสัญญาณพื้นฐาน (Slides 117–130)

> [!note] สูตรหน้าต่างประตู (Window / Gate)
> - พัลส์สูง $1$ ช่วง $[a, b]$: $u(t-a) - u(t-b)$
> - สามเหลี่ยมลาดขึ้น $0 \to (b-a)$ ช่วง $[a, b]$: $r(t-a)\big(u(t-a) - u(t-b)\big)$

- **Ex 1.14 (Bipolar Pulse):** $x(t) = (u(t)-u(t-1)) - (u(t-1)-u(t-2)) = u(t) - 2u(t-1) + u(t-2)$
- **Ex 1.15:** $x(t) = \big(u(t)-u(t-1)\big) + \big(1 - r(t-1)\big)\big(u(t-1)-u(t-3)\big)$
- **Ex 1.16:** $x(t) = r(t)\big(u(t)-u(t-1)\big) + \big(u(t-1)-u(t-2)\big)$
- **Ex 1.17:** $x(t) = e^{-t}\big(u(t)-u(t-3)\big)$

![[Ch1_S117.png|450]] ![[Ch1_S118.png|450]]
![[Ch1_S119.png|450]] ![[Ch1_S120.png|450]]
![[Ch1_S121.png|450]] ![[Ch1_S122.png|450]]
![[Ch1_S124.png|450]] ![[Ch1_S125.png|450]]
![[Ch1_S126.png|450]] ![[Ch1_S127.png|450]]
![[Ch1_S128.png|450]] ![[Ch1_S129.png|450]]
![[Ch1_S130.png|550]]

---

## 4. ใช้ Shift + Scale + Reflection ร่วมกัน (Slides 132–148)

> [!warning] ห้ามสลับลำดับโดยไม่ปรับพารามิเตอร์!
> - **Scaling** คูณเฉพาะตัวแปร $t$ | **Reflection** คูณ $-1$ เฉพาะตัวแปร $t$ | **Shift** แทนที่ $t$ ด้วย $t-t_0$

- **Ex 1.18: แปลง $x(t) \to x(2t-1)$**
  - วิธีที่ 1: Delay $1 \to x(t-1)$, Scale $2 \to x(2t-1)$
  - วิธีที่ 2: Scale $2 \to x(2t)$, Delay $0.5 \to x(2(t-0.5))=x(2t-1)$
- **Ex 1.19: แปลง $x(t) \to x(-t+1)$**
  - วิธีที่ 1: Advance $1 \to x(t+1)$, Reflect $\to x(-t+1)$
  - วิธีที่ 2: Reflect $\to x(-t)$, Delay $1 \to x(-(t-1))=x(-t+1)$

![[Ch1_S132.png|450]] ![[Ch1_S135.png|450]]
![[Ch1_S136.png|450]] ![[Ch1_S138.png|450]]
![[Ch1_S139.png|450]] ![[Ch1_S140.png|450]]
![[Ch1_S143.png|450]] ![[Ch1_S144.png|450]]
![[Ch1_S146.png|450]] ![[Ch1_S147.png|450]]
![[Ch1_S148.png|550]]

- ดู **แบบฝึกหัด 3.1, 3.2 และ 4.1–4.4** พร้อมภาพเฉลยลายมือใน [[Exercises Ch1#ข้อ 3: เขียนสมการสัญญาณและแปลงรูปกราฟ CT (Slides 219–221)|Exercises Ch1]]
