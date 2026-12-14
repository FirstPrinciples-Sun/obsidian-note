---
title: Even & Odd Signals (สัญญาณคู่และสัญญาณคี่)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - even-odd
---

# Even & Odd Signals (สัญญาณคู่และสัญญาณคี่)

- กลับไป: [[Chapter 1 Complete#4.2 สัญญาณคู่ (Even) และสัญญาณคี่ (Odd) — Slides 27–40|Chapter 1 Complete]] | [[PDF 1#5.2 Even / Odd|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Periodic]] | [[Energy-Power]] | [[Operations]] | [[Basic Signals]] | [[Exercises Ch1#ข้อ 7: แยกส่วนประกอบ Even และ Odd (Slide 232)|แบบฝึกหัดข้อ 7]]

---

## นิยามและการดูกราฟ (Slides 27–31)

| ชนิด | ความหมายเชิงกราฟ | เงื่อนไข CT | เงื่อนไข DT | ตัวอย่างพื้นฐาน |
|---|---|---|---|---|
| **Even (คู่)** | สมมาตรเทียบแกนตั้ง (ภาพในกระจกเงา) | $x(-t) = x(t)$ | $x(-n) = x(n)$ | $\cos(t), t^2$ |
| **Odd (คี่)** | ปฏิสมมาตรเทียบแกนตั้ง (สะท้อนกระจก + เงาในน้ำ) | $x(-t) = -x(t)$ | $x(-n) = -x(n)$ | $\sin(t), t^3, t$ |

> [!tip] ทริคจำศัพท์จากในห้อง (กันจำสลับทุกปี)
> `Even` มี **4** ตัวอักษร (เลขคู่) = **คู่** | `Odd` มี **3** ตัวอักษร (เลขคี่) = **คี่**

![[Ch1_S029.png|600]]
![[Ch1_S030.png|450]] ![[Ch1_S031.png|450]]

---

## การแยกส่วนประกอบคู่และคี่ + พิสูจน์สูตร (Slides 32–35)

โดยทั่วไปสัญญาณหนึ่งจะประกอบขึ้นจากส่วนคู่ ($x_e$) และส่วนคี่ ($x_o$) รวมกัน: $x(t) = x_e(t) + x_o(t)$ และ $x(n) = x_e(n) + x_o(n)$

$$x_e(t) = \frac{x(t) + x(-t)}{2}, \qquad x_o(t) = \frac{x(t) - x(-t)}{2}$$
$$x_e(n) = \frac{x(n) + x(-n)}{2}, \qquad x_o(n) = \frac{x(n) - x(-n)}{2}$$

- **แนวพิสูจน์:** แทน $x(t) = x_e(t)+x_o(t)$ และ $x(-t) = x_e(-t)+x_o(-t) = x_e(t)-x_o(t)$ เข้าไปในสูตร พจน์ตรงข้ามจะหักล้างกันเหลือ $\frac{2x_e(t)}{2}=x_e(t)$ และ $\frac{2x_o(t)}{2}=x_o(t)$

---

## วิธีลัดในการวิเคราะห์ (Slides 38–40)

> [!warning] เงื่อนไขสำคัญของวิธีลัด
> ใช้ได้เฉพาะ **การคูณหรือการหาร** เท่านั้น **ห้ามใช้กับการบวกและการลบ**

- $\text{Even} \times \text{Even} = \text{Even}$ (เหมือน $+ \times + = +$)
- $\text{Odd} \times \text{Odd} = \text{Even}$ (เหมือน $- \times - = +$)
- $\text{Even} \times \text{Odd} = \text{Odd}$ (เหมือน $+ \times - = -$)
- แม่แบบพื้นฐาน: $t \to \text{Odd}$, $\sin(t) \to \text{Odd}$, $\cos(t) \to \text{Even}$

![[Ch1_S039.png|550]]

---

## ตัวอย่าง 1.1 & 1.2 + แบบฝึกหัดข้อ 7

> [!example] ตัวอย่าง 1.1 (วิธีตรง) และ 1.2 (วิธีลัด) — Slides 36–40
> $$x(t) = t\sin(t) + \sin(t)\cos(t) + t^2\sin(t) + \cos^2(t)$$
> - พจน์ 1: $t\cdot\sin(t) = \text{Odd}\cdot\text{Odd} = \text{Even}$
> - พจน์ 2: $\sin(t)\cdot\cos(t) = \text{Odd}\cdot\text{Even} = \text{Odd}$
> - พจน์ 3: $t\cdot t\cdot\sin(t) = (\text{Odd}\cdot\text{Odd})\cdot\text{Odd} = \text{Even}\cdot\text{Odd} = \text{Odd}$
> - พจน์ 4: $\cos(t)\cdot\cos(t) = \text{Even}\cdot\text{Even} = \text{Even}$
> - **คำตอบ:** $x_e(t) = t\sin(t) + \cos^2(t)$ และ $x_o(t) = \sin(t)\cos(t) + t^2\sin(t)$

![[Ch1_S036.png|300]] ![[Ch1_S037.png|300]] ![[Ch1_S040.png|300]]

- **แบบฝึกหัดข้อ 7 (Slide 232):** $x(t) = t^2\sin(t) + (\cos(t))^2 + t(\cos(t))^3 \implies x_e(t) = \cos^2(t)$, $x_o(t) = t^2\sin(t) + t\cos^3(t)$ → ดูภาพเฉลยลายมือใน [[Exercises Ch1#ข้อ 7: แยกส่วนประกอบ Even และ Odd (Slide 232)|Exercises Ch1]]
