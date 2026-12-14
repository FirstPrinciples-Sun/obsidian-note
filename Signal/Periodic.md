---
title: Periodic & Non-Periodic Signals (สัญญาณคาบ)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
tags:
  - signal
  - chapter1
  - periodic
---

# Periodic & Non-Periodic Signals (สัญญาณคาบ)

- กลับไป: [[Chapter 1 Complete#4.3 สัญญาณคาบ (Periodic) และไม่เป็นคาบ (Non-periodic) — Slides 41–48, 76–91|Chapter 1 Complete]] | [[PDF 1#5.3 Periodic / Non-periodic|PDF 1]] | แผนที่: [[00 Map Signal]]
- โยง: [[Even-Odd]] | [[Energy-Power]] | [[Basic Signals]] | [[Exercises Ch1#ข้อ 1: ตรวจสอบ Periodic Signal และหาคาบ (Slides 214–217)|แบบฝึกหัดข้อ 1]]

---

## นิยาม CT vs. DT (Slides 41–44, 76–78)

![[Ch1_S042.png|600]]

| หัวข้อ | Continuous-time (CT) | Discrete-time (DT) |
|---|---|---|
| เงื่อนไข | $x(t) = x(t+T)$ | $x(n) = x(n+N)$ |
| คาบ (Period) | $T$ (หน่วยเวลา เช่น วินาที) | $N$ (หน่วย Sample, **ต้องเป็นจำนวนเต็มบวกที่น้อยที่สุด**) |
| ความถี่ | $f = \frac{1}{T}$ (Hz), $\omega_0 = 2\pi f = \frac{2\pi}{T}$ (rad/s) | $F = \frac{1}{N}$ (รอบ/Sample), $\Omega_0$ (rad/Sample) |
| Sinusoid | $A\cos(\omega_0 t + \phi)$ **เป็นคาบเสมอ** ($T = \frac{2\pi}{\omega_0}$) | $A\cos(\Omega_0 n + \phi)$ **เป็นคาบ $\iff \Omega_0 = 2\pi\frac{k}{N}$** ($k, N \in \mathbb{Z}^+$) |

- **ทำไม DT Sinusoid ถึงมีเงื่อนไข $\Omega_0 = 2\pi\frac{k}{N}$?** (Slide 78):
  แทน $\Omega_0 = 2\pi\frac{k}{N}$ ลงใน $x(n+N)$:
  $$x(n+N) = A\cos\left(2\pi\frac{k}{N}(n+N)+\phi\right) = A\cos\left(2\pi\frac{k}{N}n + 2\pi k + \phi\right) = A\cos\left(2\pi\frac{k}{N}n + \phi\right) = x(n)$$
  *(เพราะ $\cos(\theta + 2\pi k) = \cos\theta$ เมื่อ $k\in\mathbb{Z}$)*
- **เชื่อมโยง:** ทุกสัญญาณที่เป็น Periodic จะเป็น **Power Signal เสมอ** (ดู [[Energy-Power#กฎเหล็ก 3 ข้อ + แนวพิสูจน์ (Slides 55–57)|Energy-Power]])

> [!warning] กับดักข้อสอบ DT (ตัวอย่าง 1.4 — Slides 45–48)
> **ห้ามใช้สูตร $T = \frac{2\pi}{\omega_0}$ กับสัญญาณ DT เด็ดขาด!**
> - **DT:** $x(n) = \sin\left(\frac{3\pi}{8}n\right)$ → ใช้ $\sin(\theta)=\sin(\theta+2\pi k)$:
>   $$\sin\left(\frac{3\pi}{8}n + 2\pi k\right) = \sin\left(\frac{3\pi}{8}\left(n + \frac{16}{3}k\right)\right) \implies N = \frac{16}{3}k$$
>   ต้องเลือก $k=3$ เพื่อให้ได้จำนวนเต็มบวกที่น้อยที่สุด $\implies \mathbf{N = 16}$ **Samples** *(กราฟแท่งซ้ำทุก 16 จุด)*
> - **CT:** $x(t) = \sin\left(\frac{3\pi}{8}t\right)$ → ใช้ $T = \frac{2\pi}{\omega_0} = \frac{2\pi}{3\pi/8} = \mathbf{\frac{16}{3}}$ วินาที (**คนละค่ากัน!**)

![[Ch1_S045.png|450]] ![[Ch1_S046.png|450]]
![[Ch1_S047.png|450]] ![[Ch1_S048.png|450]]

---

## รวมตัวอย่างทั้งหมดในบทที่ 1 (Slides 43, 79–91)

- **Ex (Slide 43):** $x(t) = A\cos(\omega_0 t+\phi) \implies T = \frac{2\pi}{\omega_0}$; เช่น $\sin(4\pi t)$ มี $\omega_0 = 4\pi \implies T = \frac{2\pi}{4\pi} = 0.5$ วินาที
- **Ex 1.8:** $x(n) = A\cos\left(\frac{3}{8}\pi n + \phi\right) \implies \Omega_0 = \frac{3\pi}{8} = 2\pi\frac{3}{16}$ ($k=3, N=16$) $\implies$ **Periodic, $N = 16$ Samples**
- **Ex 1.9:** $x(n) = \cos(2n) \implies \Omega_0 = 2$ ต้องเช็คว่า $\Omega_0/2\pi = 1/\pi$ เป็นจำนวนอตรรกยะ จึงเขียนเป็น $k/N$ ($k,N\in\mathbb{Z}$) ไม่ได้ $\implies$ **Non-periodic** *(ตัวเลขประกอบ: กราฟดูคล้ายคาบ 22 แต่ค่าจริง $x(0)=1 \neq x(22)\approx0.999843 \neq x(44)\approx0.999373$ ยืนยันว่าไม่ซ้ำกันจริง)*
- **Ex 1.10:** $x(t) = \cos(2t) \implies$ CT Sinusoid เป็น Periodic เสมอ! ได้ $\omega_0=2 \implies T = \frac{2\pi}{2} = \pi$
- **Ex 1.11 (ผลคูณ → แตกเป็นผลบวกก่อนแล้วหา ค.ร.น.):**
  $x(n) = A\sin\left(\frac{3}{8}\pi n\right)\cos\left(\frac{1}{8}\pi n\right) = \frac{A}{2}\left[\sin\left(\frac{\pi}{4}n\right) + \sin\left(\frac{\pi}{2}n\right)\right]$
  - $\frac{\pi}{4} = 2\pi\frac{1}{8} \implies N_1=8$ | $\frac{\pi}{2} = 2\pi\frac{1}{4} \implies N_2=4$
  - $\text{LCM}(8, 4) = \mathbf{8} \implies$ **Periodic, $N = 8$ Samples**
- **Ex 1.12 (ผลบวก DT):** $x(n) = \sin\left(\frac{3\pi}{4}n\right) + \sin\left(\frac{\pi}{3}n\right)$
  - $\frac{3\pi}{4} = 2\pi\frac{3}{8} \implies N_1=8\,(k=3)$ | $\frac{\pi}{3} = 2\pi\frac{1}{6} \implies N_2=6\,(k=1)$
  - $\text{LCM}(8, 6) = \mathbf{24} \implies$ **Periodic, $N = 24$ Samples**
- **Ex 1.13 (ผลบวก CT):** $x(t) = \sin\left(\frac{\pi}{2}t\right) + \sin\left(\frac{\pi}{3}t\right)$
  - $T_1 = \frac{2\pi}{\pi/2} = 4$ | $T_2 = \frac{2\pi}{\pi/3} = 6$ $\implies \text{LCM}(4, 6) = \mathbf{12} \implies$ **Periodic, $T = 12$ วินาที**

![[Ch1_S081.png|450]] ![[Ch1_S083.png|450]]
![[Ch1_S087.png|300]] ![[Ch1_S089.png|300]] ![[Ch1_S091.png|300]]

- ดู **แบบฝึกหัด 1.1–1.4** พร้อมเฉลยลายมือจริงได้ที่ [[Exercises Ch1#ข้อ 1: ตรวจสอบ Periodic Signal และหาคาบ (Slides 214–217)|Exercises Ch1]]
