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

> [!warning] กับดักข้อสอบ DT (ตัวอย่าง 1.4 — Slides 45–48)
> **ห้ามใช้สูตร $T = \frac{2\pi}{\omega_0}$ กับสัญญาณ DT เด็ดขาด!**
> ตัวอย่าง 1.4: $x(n) = \sin\left(\frac{3\pi}{8}n\right)$ → ใช้ $\sin(\theta)=\sin(\theta+2\pi k)$ จัดรูปได้ $N = \frac{16}{3}k$ ต้องเลือก $k=3$ เพื่อให้ $N$ เป็นจำนวนเต็มบวกที่น้อยที่สุด $\implies \mathbf{N = 16}$ **Samples**
> ในขณะที่ CT $x(t) = \sin\left(\frac{3\pi}{8}t\right)$ จะได้ $T = \frac{2\pi}{3\pi/8} = \mathbf{\frac{16}{3}}$ วินาที (**คนละค่ากัน!**)

![[Ch1_S045.png|450]] ![[Ch1_S046.png|450]]
![[Ch1_S047.png|450]] ![[Ch1_S048.png|450]]

---

## รวมตัวอย่างทั้งหมดในบทที่ 1 (Slides 43, 79–91)

| ตัวอย่าง | สัญญาณ | วิธีคิดทีละขั้น | สรุป |
|---|---|---|---|
| **Ex (Slide 43)** | $A\cos(\omega_0 t+\phi)$, $\sin(4\pi t)$ | แทน $T=\frac{2\pi}{\omega_0}$ ได้ $\cos(\theta+2\pi)=\cos\theta$; $\omega_0=4\pi$ | Periodic, $T=0.5$ s |
| **Ex 1.8** | $x(n)=A\cos(\frac{3}{8}\pi n+\phi)$ | $\Omega_0 = \frac{3\pi}{8} = 2\pi\frac{3}{16} \implies k=3, N=16$ | Periodic, $N=16$ |
| **Ex 1.9** | $x(n)=\cos(2n)$ | $\Omega_0 = 2$ จัดเป็น $2\pi\frac{k}{N}$ ไม่ได้ ($x(0)=1 \neq x(22)=0.999843 \neq x(44)=0.999373$) | **Non-periodic** |
| **Ex 1.10** | $x(t)=\cos(2t)$ | CT Sinusoid ใช้ $\omega_0=2 \implies T = \frac{2\pi}{2} = \pi$ | Periodic, $T=\pi$ |
| **Ex 1.11** | $x(n)=A\sin(\frac{3}{8}\pi n)\cos(\frac{1}{8}\pi n)$ | $\frac{A}{2}[\sin(\frac{\pi}{4}n)+\sin(\frac{\pi}{2}n)] \implies N_1=8, N_2=4$ | $\text{LCM}(8,4) \implies N=8$ |
| **Ex 1.12** | $x(n)=\sin(\frac{3\pi}{4}n)+\sin(\frac{\pi}{3}n)$ | $\frac{3\pi}{4}=2\pi\frac{3}{8}\,(N_1=8)$, $\frac{\pi}{3}=2\pi\frac{1}{6}\,(N_2=6)$ | $\text{LCM}(8,6) \implies N=24$ |
| **Ex 1.13** | $x(t)=\sin(\frac{\pi}{2}t)+\sin(\frac{\pi}{3}t)$ | $T_1=\frac{2\pi}{\pi/2}=4$, $T_2=\frac{2\pi}{\pi/3}=6$ | $\text{LCM}(4,6) \implies T=12$ |

![[Ch1_S081.png|450]] ![[Ch1_S083.png|450]]
![[Ch1_S087.png|300]] ![[Ch1_S089.png|300]] ![[Ch1_S091.png|300]]

- ดู **แบบฝึกหัด 1.1–1.4** พร้อมเฉลยลายมือจริงได้ที่ [[Exercises Ch1#ข้อ 1: ตรวจสอบ Periodic Signal และหาคาบ (Slides 214–217)|Exercises Ch1]]
