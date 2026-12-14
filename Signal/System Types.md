---
title: System Types & LTI Systems (ชนิดของระบบและระบบ LTI)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - systems
  - LTI
---

# System Types & LTI Systems (ชนิดของระบบและระบบ LTI)

- กลับไป: [[Chapter 1 Complete#7 การอธิบายระบบ + คุณสมบัติ 6 ประการ + ระบบ LTI — Slides 149–213|Chapter 1 Complete]] | [[PDF 1#8 การอธิบายระบบ + ประเภทของระบบ|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Operations]] | [[Basic Signals]] | [[คาบที่ 2]] | [[Exercises Ch1#ข้อ 5: ตรวจสอบคุณสมบัติ 5 ข้อของระบบจากสมการ (Slides 225–229)|แบบฝึกหัด 5–6]]

---

![[Ch1_S150.png|550]]

## 1. Memoryless vs. Having Memory (Slides 152–156)

- **Memoryless:** Output ปัจจุบันขึ้นกับ Input ณ เวลาปัจจุบันเท่านั้น
- **Having Memory:** ขึ้นกับ Input ในอดีต ($t-t_0, n-n_0$) หรืออนาคต ($t+t_0, n+n_0$) ด้วย (มี Time shift/reflection/scaling หรือ Integrate ที่ไม่หักล้างกัน)
- **Ex 1.20:** $y(n) = |x(n)| \implies$ **Memoryless**
- **Ex 1.21:** $y(t) = x^2(t) + 2x(t) + 1 \implies$ **Memoryless**
- **Ex 1.22:** $y(n) = \frac{1}{3}(x(n)+x(n-1)+x(n-2)) \implies$ **Having Memory**
- **Ex 1.23:** $y(t) = \int_{t-T}^{t+T} x^2(\tau)\,d\tau \implies$ **Having Memory**

---

## 2. Causal vs. Noncausal (Slides 157–166)

- **Causal (สมเหตุผล):** Output ปัจจุบันไม่ขึ้นกับ Input ในอนาคต → **ระบบ Realtime/Online ต้องเป็น Causal เท่านั้น** (Noncausal ใช้ได้เฉพาะแบบ **Offline**)
- กฎเช็ค: (1) Memoryless $\to$ Causal เสมอ, (2) Time shift ต้องเป็น Time delay เท่านั้น, (3) มี Time reflection หรือ Time scaling $\to$ **Noncausal**, (4) ขอบเขตอินทิเกรตห้ามเกิน $t$
- **Ex 1.24:** $y(n) = \frac{1}{3}(x(n)+x(n-1)+x(n-2)) \implies$ **Causal**
- **Ex 1.25:** $y(n) = \frac{1}{3}(x(n+1)+x(n)+x(n-1)) \implies$ **Noncausal** (มี $x(n+1)$)
- **Ex 1.26:** $y(t) = \int_{t-T}^{t+T} x^2(\tau)\,d\tau \implies$ **Noncausal** (ขอบเขตบน $t+T$)
- **Ex 1.27 (Accumulator):** $y(n) = y(n-1) + x(n) \implies$ **Causal**
- **Ex 1.28:** $y(n) = x(2n) \implies$ **Noncausal** ($n=1: y(1)=x(2)$)
- **Ex 1.29:** $y(n) = x(-n) \implies$ **Noncausal** ($n=-1: y(-1)=x(1)$)
- **Ex 1.30:** $y(t) = x(0.5t) \implies$ **Noncausal** ($t=-1: y(-1)=x(-0.5)$)

---

## 3. BIBO Stable vs. Unstable (Slides 167–172)

- **นิยาม:** Bounded Input ($|x| \le M_x < \infty$) $\implies$ Bounded Output ($|y| \le M_y < \infty$) สำหรับทุก $t$ หรือ $n$
- **Ex 1.31 (Accumulator):** ป้อน $x(n)=u(n)$ ($\max|x(n)|=1$) ได้ $y(n)=n+1 \xrightarrow{n\to\infty} \infty \implies$ **Unstable** *(ในคอมฯ ทำให้เกิด Overflow!)*
- **Ex 1.32:** $y(n) = \frac{1}{3}(x(n)+x(n-1)+x(n-2)) \implies \max|y(n)| \le M_x < \infty \implies$ **BIBO Stable**
- **Ex 1.33:** $y(n) = |x(n) - x(n-1)| \implies \max|y(n)| \le \max|x(n)| + \max|x(n-1)| = 2M_x < \infty \implies$ **BIBO Stable**
  *(ระวัง: $\max|a - b| \le \max|a| + \max|b|$ ไม่ใช่ $\max|a| - \max|b|$)*

![[Ch1_S169.png|550]]

---

## 4. Linear vs. Nonlinear (Slides 173–181)

- รวม **Homogeneity** + **Superposition**: ป้อน $ax_1+bx_2$ ต้องได้ Output เป็น $ay_1+by_2$
- **Ex 1.34:** $y(t) = Ax(t)+B \implies$ **Nonlinear** *(กับดัก!)*
- **Ex 1.35 (Amplitude Modulation):** $y(t) = x(t)\cos(\omega_0 t) \implies$ **Linear**
- **Ex 1.36:** $y(n) = (x(n)-x(n-1))^2 \implies$ **Nonlinear**

![[Ch1_S174.png|550]]

---

## 5. Time Invariant vs. Time Variant (Slides 182–187)

- วิธีพิสูจน์: ป้อน $x(t-t_0)$ ได้ $y_1(t)$ เทียบกับ $y(t-t_0)$ (แทน $t \to t-t_0$ **ทุกตำแหน่งที่มี $t$**)
- **Ex 1.37:** $y(t) = Ax(t)+B \implies$ **Time Invariant**
- **Ex 1.38 (AM):** $y(t) = x(t)\cos(\omega_0 t) \implies$ **Time Variant**
- **Ex 1.39:** $y(n) = x(2n) \implies x(2n-n_0) \neq x(2(n-n_0)) \implies$ **Time Variant**

![[Ch1_S183.png|550]]

---

## 6. Invertible vs. Non-invertible (Slides 188–191)

- ระบบ $h$ ย้อนกลับได้ ถ้ามีระบบ $h_{inv}$ ที่รับ $y(t)$ แล้วคืนค่า $x(t)$ ได้
- **Ex 1.40 (Accumulator):** $y(n) = y(n-1)+x(n) \iff x(n) = y(n) - y(n-1)$ (**First Difference** เป็น Inverse) $\implies$ **Invertible**

![[Ch1_S189.png|450]] ![[Ch1_S191.png|450]]

---

## 7. ตรวจระบบจากกราฟ Input-Output (Slides 192–203)

- **Memory (Ex 1.41–1.42):** จุดเริ่ม + จุดจบตรงกัน = Memoryless (1.41); จบไม่ตรง = Memory (1.42)
- **Causal (Ex 1.43–1.44):** จุดเริ่ม Output ห้ามมาก่อน Input (1.43 Causal, 1.44 Noncausal)
- **Time Invariant (Ex 1.45–1.46):** Shift เท่าแต่ขนาด $1.5$ เท่า (1.45 TV); Shift ไม่เท่า $t_0=1$ vs $2$ (1.46 TV)
- **Linear (Ex 1.47–1.48):** $x_3 = 2x_1 \pm x_2 \implies y_3 = 2y_1 \pm y_2$ (Linear)

![[Ch1_S194.png|300]] ![[Ch1_S195.png|300]] ![[Ch1_S196.png|300]] ![[Ch1_S197.png|300]]
![[Ch1_S199.png|300]] ![[Ch1_S200.png|300]] ![[Ch1_S202.png|300]] ![[Ch1_S203.png|300]]

---

## 8. ระบบ LTI — Linear Time-Invariant (Slides 204–213)

หากรู้คู่ $(x_1, y_1)$ และ $x_2(t) = \sum_k c_k x_1(t-t_k)$ จะได้ $y_2(t) = \sum_k c_k y_1(t-t_k)$ ทันที!
- **Ex 1.49 (CT LTI):** $x_2(t) = x_1(t) + 2x_1(t-1) - x_1(t-2) \implies y_2(t) = y_1(t) + 2y_1(t-1) - y_1(t-2)$
- **Ex 1.50 (DT LTI):** $x_1(n)=\{\underset{\uparrow}{1}, 2\}$, $x_2(n)=\{\underset{\uparrow}{2}, 3, -1, 2\}$, $y_1(n)=\{\underset{\uparrow}{2}, 1, 0, -1, -2\} \implies x_2(n)=2x_1(n)-x_1(n-1)+x_1(n-2) \implies y_2(n)=\{\underset{\uparrow}{4}, 0, 1, -1, -3, 1, -2\}$

![[Ch1_S205.png|300]] ![[Ch1_S206.png|300]] ![[Ch1_S207.png|300]]
![[Ch1_S208.png|300]] ![[Ch1_S209.png|300]] ![[Ch1_S210.png|300]]
![[Ch1_S211.png|400]] ![[Ch1_S213.png|400]]

- ดู **แบบฝึกหัด 5.1, 5.2, 6.1, 6.2** พร้อมภาพเฉลยลายมือใน [[Exercises Ch1#ข้อ 5: ตรวจสอบคุณสมบัติ 5 ข้อของระบบจากสมการ (Slides 225–229)|Exercises Ch1]]
