---
title: Energy & Power Signals (สัญญาณพลังงานและสัญญาณกำลัง)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - energy-power
---

# Energy & Power Signals (สัญญาณพลังงานและสัญญาณกำลัง)

- กลับไป: [[Chapter 1 Complete#4.4 สัญญาณพลังงาน (Energy) และสัญญาณกำลัง (Power) — Slides 49–57|Chapter 1 Complete]] | [[PDF 1#5.4 Energy / Power|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Periodic]] | [[Even-Odd]] | [[Exercises Ch1#ข้อ 2: Energy Signal หรือ Power Signal (Slide 218)|แบบฝึกหัดข้อ 2]]

---

## ที่มาและสูตรคำนวณ (Slides 49–51)

![[Ch1_S049.png|550]]

จากวงจรตัวต้านทาน $R$: $E = \int_{-\infty}^\infty R\,i^2(t)\,dt = \int_{-\infty}^\infty \frac{v^2(t)}{R}\,dt$, $P = R\,i^2(t) = \frac{v^2(t)}{R}$ โดย $P = \frac{dE}{dt}$ และ $E = \int P\,dt$
เมื่อกำหนด $R=1$ เพื่อใช้เป็นสูตรทั่วไปสำหรับสัญญาณ:

| Domain | Energy ($E$) | Power ($P$) |
|---|---|---|
| **CT** | $E = \int_{-\infty}^{\infty} x^2(t)\,dt$ | $P = \lim_{T\to\infty} \frac{1}{T} \int_{-T/2}^{T/2} x^2(t)\,dt$ |
| **DT** | $E = \sum_{n=-\infty}^{\infty} x^2(n)$ | $P = \lim_{N\to\infty} \frac{1}{2N+1} \sum_{n=-N}^{N} x^2(n)$ |

- **Energy Signal:** $0 < E < \infty$
- **Power Signal:** $0 < P < \infty$
- สัญญาณหนึ่ง **ไม่มีทางเป็นทั้ง Energy และ Power พร้อมกัน** (แต่สามารถ **ไม่เป็นทั้งสองอย่าง** ได้)

---

## กฎเหล็ก 3 ข้อ + แนวพิสูจน์ (Slides 55–57)

1. **สัญญาณคาบ (Periodic Signal) เป็น Power Signal เสมอ:** คิดเฉลี่ยแค่ 1 คาบ
   $$P_{CT} = \frac{1}{T}\int_T x^2(t)\,dt, \qquad P_{DT} = \frac{1}{N}\sum_{n=0}^{N-1} x^2(n)$$
2. **Energy Signal ไม่มีทางเป็น Power Signal:** ถ้า $E = C \in (0,\infty)$ จะได้ $P = \lim_{T\to\infty}\frac{1}{T}\cdot C = 0$ (ผิดเงื่อนไข $P>0$)
3. **Power Signal ไม่มีทางเป็น Energy Signal:** ถ้า $P = C \in (0,\infty)$ จะได้ $E = \lim_{T\to\infty} T \cdot \left(\frac{1}{T}\int_{-T/2}^{T/2} x^2(t)\,dt\right) = \lim_{T\to\infty} T \cdot C = \infty$ (ผิดเงื่อนไข $E<\infty$)

![[Ch1_S055.png|550]]

---

## ตัวอย่าง 1.5 – 1.7 และแบบฝึกหัดข้อ 2 (Slides 52–54, 218)

> [!example] ตัวอย่าง 1.5 – 1.7
> - **Ex 1.5:** $x(t) = e^{-t}\,(t\ge 0), \; 0\,(t<0)$
>   $$E = \int_0^\infty (e^{-t})^2 dt = \int_0^\infty e^{-2t}dt = \left.-\frac{1}{2}e^{-2t}\right|_0^\infty = 0 + \frac{1}{2} = \frac{1}{2} \implies \textbf{Energy Signal}$$
> - **Ex 1.6:** $x(n) = (1/2)^n\,(n\ge 0), \; 0\,(n<0)$
>   ใช้ **Pattern Matching** กับสูตรอนุกรมเรขาคณิต $\sum_{n=0}^\infty a^n = \frac{1}{1-a}$ ($|a|<1$):
>   $$E = \sum_{n=0}^\infty \left(\left(\frac{1}{2}\right)^n\right)^2 = \sum_{n=0}^\infty \left(\frac{1}{4}\right)^n = \frac{1}{1 - \frac{1}{4}} = \frac{4}{3} \implies \textbf{Energy Signal}$$
> - **Ex 1.7:** $x(n) = 2^n\,(n\ge 0), \; 0\,(n<0)$
>   $$E = \sum_{n=0}^\infty (2^n)^2 = \sum_{n=0}^\infty 4^n = \infty, \qquad P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=0}^N 4^n = \infty$$
>   (เพราะ $4^N$ แบบ Exponential โตเร็วกว่า $2N+1$ แบบ Linear) $\implies$ **ไม่เป็นทั้ง Energy และ Power**

- **แบบฝึกหัดข้อ 2 (Slide 218):** $x(t) = e^{-|2t|} \implies E = \int_{-\infty}^0 e^{4t}dt + \int_0^\infty e^{-4t}dt = \frac{1}{4}+\frac{1}{4} = \frac{1}{2} \implies$ **Energy Signal** → ดูภาพเฉลยลายมือใน [[Exercises Ch1#ข้อ 2: Energy Signal หรือ Power Signal (Slide 218)|Exercises Ch1]]
