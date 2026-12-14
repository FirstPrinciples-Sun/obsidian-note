---
title: Basic Signals (สัญญาณพื้นฐาน 6 ชนิด)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - basic-signals
---

# Basic Signals (สัญญาณพื้นฐาน 6 ชนิด / Building Blocks)

- กลับไป: [[Chapter 1 Complete#5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96|Chapter 1 Complete]] | [[PDF 1#6 สัญญาณพื้นฐาน 6 ตัว (Building Block)|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Operations]] | [[Periodic]] | [[System Types]]

![[Ch1_S060.png|600]]

---

## 1. Unit Step Function $u(t), u(n)$ (Slide 62)

$$u(t) = \begin{cases} 1, & t \ge 0 \\ 0, & t < 0 \end{cases} \qquad u(n) = \begin{cases} 1, & n \ge 0 \\ 0, & n < 0 \end{cases}$$

![[Ch1_S062.png|550]]

---

## 2. Unit Impulse Function $\delta(t), \delta(n)$ (Slides 63–72)

- **DT:** $\delta(n) = \begin{cases} 1, & n = 0 \\ 0, & n \neq 0 \end{cases}$ (แท่งเข็มหมุดสูง $1$ ที่ $n=0$)
- **CT:** $\delta(t) = 0 \text{ for } t \neq 0$ และ $\int_{-\infty}^\infty \delta(t)\,dt = 1$ (ความกว้าง $0$, ความสูง $\infty$, พื้นที่ใต้กราฟ $1$, สัญลักษณ์ลูกศรหัวตั้ง)
  - มองจากลิมิตพัลส์สี่เหลี่ยม $p_{\Delta t}(t) = \frac{1}{\Delta t}$ บนช่วง $(-\frac{\Delta t}{2}, \frac{\Delta t}{2})$: $\delta(t) = \lim_{\Delta t \to 0} p_{\Delta t}(t)$
- **Sifting Property (คุณสมบัติการกรอง — สำคัญมากในบท 2 Convolution):**
  - $x(t)\cdot\delta(t) = x(0)\cdot\delta(t) \implies \int_{-\infty}^\infty x(t)\delta(t)\,dt = x(0)$
  - เลื่อนไปที่ $t_0$:
    $$\int_{-\infty}^{\infty} x(t)\delta(t-t_0)\,dt = x(t_0)$$

![[Ch1_S063.png|450]] ![[Ch1_S065.png|450]]
![[Ch1_S066.png|450]] ![[Ch1_S068.png|450]]
![[Ch1_S069.png|450]] ![[Ch1_S071.png|450]]

---

## 3. Unit Ramp Function $r(t), r(n)$ (Slides 73–74)

$$r(t) = \begin{cases} t, & t \ge 0 \\ 0, & t < 0 \end{cases} \qquad r(n) = \begin{cases} n, & n \ge 0 \\ 0, & n < 0 \end{cases}$$

### ความสัมพันธ์ "ปู่ ($r$) – พ่อ ($u$) – ลูก ($\delta$)" (Slides 68–74)
$$\delta(t) = \frac{d}{dt}u(t) \iff u(t) = \int_{-\infty}^{t} \delta(\tau)\,d\tau$$
$$u(t) = \frac{d}{dt}r(t) \iff r(t) = \int_{-\infty}^{t} u(\tau)\,d\tau$$

![[Ch1_S073.png|450]] ![[Ch1_S074.png|450]]

---

## 4. Sinusoidal Signal + เอกลักษณ์ตรีโกณ (Slides 75–84)

- **CT:** $x(t) = A\cos(\omega_0 t + \phi)$ (เป็น Periodic เสมอ, $T = 2\pi/\omega_0$, $\omega_0$ หน่วย rad/s)
- **DT:** $x(n) = A\cos(\Omega_0 n + \phi)$ (เป็น Periodic $\iff \Omega_0 = 2\pi k/N$, $\Omega_0$ หน่วย rad/Sample)

![[Ch1_S075.png|450]] ![[Ch1_S076.png|450]]
![[Ch1_S077.png|450]] ![[Ch1_S084.png|450]]

---

## 5. Exponential Signal (Slides 92–95)

- **CT:** $x(t) = A e^{bt}$ ($b$ คือ Time constant): $b<0$ ลดลงเรื่อยๆ ($e^{-t}$), $b>0$ เพิ่มขึ้นเรื่อยๆ ($e^t$)
- **DT:** $x(n) = A r^n$:
  - $0 < r < 1$ ($0.8^n$): ลดลงเรื่อยๆ | $r > 1$ ($1.25^n$): เพิ่มขึ้นเรื่อยๆ
  - $-1 < r < 0$ ($(-0.8)^n$): ลดลงเรื่อยๆ และสลับ $+,-$ | $r < -1$ ($(-1.25)^n$): เพิ่มขึ้นเรื่อยๆ และสลับ $+,-$

![[Ch1_S093.png|450]] ![[Ch1_S094.png|450]]
![[Ch1_S095.png|550]]

---

## 6. Complex Exponential Signal (Slide 96)

- **CT:** $x(t) = A e^{(\alpha + j\beta)t} = A e^{\alpha t} e^{j\beta t} = A e^{\alpha t}\big(\cos(\beta t) + j\sin(\beta t)\big)$ (Euler: $e^{j\theta}=\cos\theta+j\sin\theta$)
- **DT:** $x(n) = A r^n$ โดย $r = a + jb = |r|e^{j\phi}$, $|r| = \sqrt{a^2 + b^2}$, $\phi = \arctan\left(\frac{b}{a}\right) \implies x(n) = A |r|^n e^{j\phi n}$

![[Ch1_S096.png|600]]
