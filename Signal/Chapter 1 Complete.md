---
title: Chapter 1 — Introduction to Signals and Systems (ฉบับสมบูรณ์)
course: EN 812102 Circuits, Signals and Systems
chapter: 1
lecturer: อ.ดร.นวภัค เอื้ออนันต์
sources:
  - Chapter 1.pptx (234 slides)
  - Lecture Recordings (16, 18 Part 1-2, 25, 30 พ.ย. & 2 ธ.ค. 2569)
tags:
  - signal
  - chapter1
  - EN812102
  - complete
---

# Chapter 1 — สัญญาณและระบบขั้นแนะนำ (Introduction to Signals and Systems)

> [!info] ภาพรวมของโน้ตฉบับสมบูรณ์
> โน้ตนี้ถอดเนื้อหา **ครบทุกหน้า (Slides 1–234)** จาก `Chapter 1.pptx` พร้อมภาพกราฟ/สไลด์ประกอบ และคำอธิบายเพิ่มเติมจาก **วิดีโอบรรยาย 6 คาบ** (16 พ.ย. – 2 ธ.ค. 2569)
> - สรุปตามคาบเรียน + จุดเน้นจากวิดีโอ: [[Lecture Notes Ch1]]
> - แบบฝึกหัดท้ายบทพร้อมภาพเฉลยลายมือ (Slides 214–234): [[Exercises Ch1]]
> - แผนผังรวม: [[00 Map Signal]] | [[Signal Graph.canvas|เปิด Canvas]]

---

## สารบัญ

1. [[#1 สัญญาณคืออะไร (Signal) — Slides 1–9]]
2. [[#2 ระบบคืออะไร (System) และวงจรไฟฟ้า (Circuit) — Slides 10–14, 20]]
3. [[#3 ต้นไม้แห่งความรู้ของวิชา EN 812102 — Slides 15–19]]
4. [[#4 ประเภทของสัญญาณ 5 กลุ่ม — Slides 21–59]]
5. [[#5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96]]
6. [[#6 ตัวดำเนินการกับสัญญาณ (Signal Operations) — Slides 97–148]]
7. [[#7 การอธิบายระบบ + คุณสมบัติ 6 ประการ + ระบบ LTI — Slides 149–213]]
8. [[#8 แบบฝึกหัดท้ายบทและแนวข้อสอบ — Slides 214–234]]

---

## 1 สัญญาณคืออะไร (Signal) — Slides 1–9

> [!summary] นิยามออกสอบ
> **สัญญาณ (Signal)** คือ **ฟังก์ชันของตัวแปรอิสระ (เช่น เวลา)** ที่มี **ข่าวสาร (Information)** บรรจุอยู่ภายใน
> - **ความสำคัญของสัญญาณ:** เราใช้สัญญาณเป็น **สื่อกลางในการส่งและบันทึกข่าวสาร**

### คุณสมบัติร่วม 2 ข้อที่ทุกสัญญาณมีเหมือนกัน

#### ข้อ 1: ต้องมีสาระสำคัญ / ข่าวสาร (Information) บรรจุอยู่ภายใน (Slides 3–4)
หัวใจสำคัญของสัญญาณ **ไม่ได้อยู่ที่รูปคลื่น** แต่อยู่ที่ข่าวสารที่ซ่อนอยู่ข้างใน:
- **สัญญาณเสียงพูด** → ข้อความที่ผู้พูดต้องการสื่อไปยังผู้ฟัง
- **สัญญาณโทรศัพท์** → บทสนทนาของคู่สาย
- **สัญญาณไฟจราจร** → สถานะของช่องทางการจราจร (เขียว/แดง/เหลือง)
- **สัญญาณคลื่นไฟฟ้าหัวใจ (ECG)** → สภาวะการทำงานของหัวใจผู้ป่วย
- **Digital Signal & Phase Shift Keying (PSK):** ส่งข้อมูลเลขฐาน 2 (`0` และ `1`) ผ่านระดับแรงดัน (เช่น `+5V / -5V` หรือ `0V / 5V`) หรือผ่านการกลับเฟสของคลื่นไซน์

![[Ch1_S004.png|650]]

#### ข้อ 2: ต้องเป็นฟังก์ชันของตัวแปรอิสระบางตัว (Slides 5–8)
ในชีวิตประจำวัน ตัวแปรอิสระมักเป็น **เวลา ($t$)** เช่น:
- สัญญาณเสียง = ความดันอากาศเทียบกับเวลา (1 มิติ — วัดเป็นแรงดันจากไมโครโฟนเทียบเวลาได้)
- สัญญาณไฟฟ้า = ความต่างศักย์ ($V$) หรือกระแสไฟฟ้า ($I$) เทียบกับเวลา
- สัญญาณวิทยุ = ความเข้มสนามแม่เหล็กไฟฟ้าเทียบกับเวลา
- สัญญาณแผ่นดินไหว = การสั่นสะเทือนของแผ่นดินเทียบกับเวลา
- สัญญาณไฟจราจร = สถานะหลอดไฟจราจรเทียบกับเวลา

> [!note] ตัวแปรอิสระไม่จำเป็นต้องเป็น "เวลา" เสมอไป และมีได้มากกว่า 1 มิติ!
> - **1 มิติ (1D):** สัญญาณเสียง (ตัวแปรอิสระคือ $t$)
> - **2 มิติ (2D):** ภาพนิ่ง (ตัวแปรอิสระคือพิกัด $x, y$)
> - **3 มิติ (3D):** ภาพวิดีโอทั่วไป (ตัวแปรอิสระคือพิกัด $x, y$ และเวลา $t$)
> - **4 มิติ (4D):** **Realtime MRI** ถ่ายการเคลื่อนไหวของลิ้น/ช่องปากขณะพูด (ตัวแปรอิสระคือพิกัด 3 มิติ $x, y, z$ + เวลา $t$)

![[Ch1_S005.png|400]] ![[Ch1_S006.png|450]]

### สิ่งที่เราทำกับสัญญาณ 3 อย่างหลัก (Slide 9)
1. **บรรจุข่าวสารลงในสัญญาณ:** เพื่อส่งออกหรือบันทึกลงสื่อ เช่น ทีวีแปลงภาพเคลื่อนไหวเป็นคลื่นแม่เหล็กไฟฟ้าส่งทางสายอากาศ
2. **ดึงข่าวสารภายในสัญญาณออกมาใช้งาน:** เช่น รับข้อมูลดิจิทัลจากสาย Fiber Optic, แปลงคลื่นโทรศัพท์กลับเป็นเสียงพูด
3. **ปรับปรุงสัญญาณให้เหมาะสมกับงาน:** เช่น ขยายสัญญาณ (Amplify), กำจัดสัญญาณรบกวน (Noise removal), แยกช่องสัญญาณ, เข้ารหัส/ถอดรหัส (มักทำในระดับ Low-level / โทรคมนาคม ส่วนสายคอมพิวเตอร์มักทำงานระดับสูงกว่า เช่น Computer Network)

---

## 2 ระบบคืออะไร (System) และวงจรไฟฟ้า (Circuit) — Slides 10–14, 20

> [!summary] นิยามออกสอบ
> **ระบบ (System)** คือ สิ่งที่:
> 1. รับ **Input Signal** เข้ามา
> 2. นำสัญญาณที่ได้มา **จัดการ / ประมวลผล / กระทำการต่างๆ**
> 3. ส่ง **Output Signal** ออกไป
> - **ความสำคัญของระบบ:** เราใช้ระบบเป็น **เครื่องมือในการจัดการกับสัญญาณ** (เพราะสัญญาณเป็นสิ่งที่เปลี่ยนแปลงตามเวลา จับต้องด้วยมือเปล่าแบบน็อตหรือเหล็กไม่ได้ จึงต้องอาศัยระบบในการจัดการ)

### ตัวอย่างระบบ 3 ประเภทในสไลด์ (Slides 10–12)

1. **ระบบสื่อสารผ่านบรรยากาศด้วยคลื่นวิทยุ (Communication System):**
   - **Input:** เสียง, ภาพ, ข้อมูลดิจิทัล → ภาคส่ง → สายอากาศ → ชั้นบรรยากาศ → สายอากาศ → ภาครับ → **Output:** ข้อมูลแบบเดียวกับฝั่ง Input
   - **วัตถุประสงค์:** ส่งข้อมูลจากต้นทางไปยังปลายทาง
   ![[Ch1_S010.png|600]]

2. **ระบบให้น้ำแปลงผักอัตโนมัติ / Smart Farm (Control System):**
   - **Input:** ค่าความชื้นในดิน (วัดจากหัววัดความชื้น) → ไมโครคอนโทรลเลอร์ → วงจรขับปั๊มน้ำ → **Output:** น้ำรดแปลงผัก (เป็น Feedback Loop กลับเข้าแปลงผัก)
   - **วัตถุประสงค์:** ควบคุมความชื้นของแปลงผักให้อยู่ในช่วงที่ตั้งค่าไว้
   ![[Ch1_S011.png|600]]

3. **ระบบสำรวจน้ำมันใต้ดิน (Exploration / Seismic System):**
   - **Input:** คลื่น Shock wave จากการจุดระเบิดลงดิน → สะท้อนตามชั้นเปลือกโลก → เซนเซอร์เรียงยาวเป็นแถวตรวจจับ → **Output:** คลื่นการสั่นสะเทือนที่สะท้อนกลับ นำมาสร้างภาพชั้นหิน (มองหารอยแตก Fault และชั้นหินโค้งรูปโดม/กระทะคว่ำที่กักเก็บน้ำมัน)
   - **วัตถุประสงค์:** ทราบโครงสร้างชั้นหินใต้ดิน
   ![[Ch1_S012.png|600]]

### วงจรไฟฟ้าเกี่ยวข้องอะไรกับระบบ? (Slide 14)
ระบบส่วนใหญ่ในวิศวกรรม (ระบบไฟฟ้าอิเล็กทรอนิกส์, ระบบเชิงกล, ระบบควบคุม, ระบบสื่อสาร) ล้วนใช้วงจรไฟฟ้าเป็นส่วนประกอบหลักในการสร้าง จึงรวม 3 คำเป็นชื่อวิชา **Circuits, Signals and Systems** (วิชาพื้นฐานที่ต้องใช้คณิตศาสตร์ Calculus, Algebra, Exponential, Trigonometry)

---

## 3 ต้นไม้แห่งความรู้ของวิชา EN 812102 — Slides 15–19

โครงสร้างเนื้อหาทั้งหมดทั้งเทอมเชื่อมโยงกันเป็นลำดับขั้นจากฐานคณิตศาสตร์ขึ้นไปสู่การประยุกต์ใช้งาน:

![[Ch1_S015.png|450]] ![[Ch1_S016.png|450]]
![[Ch1_S017.png|450]] ![[Ch1_S018.png|450]]
![[Ch1_S019.png|650]]

- **บทที่ 1 (ฐาน):** สัญญาณคืออะไร → ระบบคืออะไร → ประเภทสัญญาณ → สัญญาณพื้นฐาน → Operations → ประเภทของระบบ → ปิดท้ายด้วยระบบ **Linear Time-Invariant (LTI)**
- **บทที่ 2 (Time Domain):** วิเคราะห์ระบบ LTI ทั้ง CT (Convolution Integral + สมการอนุพันธ์) และ DT (Convolution Sum + สมการผลต่าง)
- **บทที่ 3–4 (Transform Domain):** CT → **Laplace Transform (S-domain)** และ DT → **Z-Transform (Z-domain)** (ต่อยอดสู่วิชา Control และ Robotics)
- **บทที่ 5 (Frequency Domain):** **Fourier Transform**, **DTFT**, และ **Sampling Theorem** (ต่อยอดสู่ Digital Communication, Spectrum Analysis, Filter Design, Random Process และ DSP)

---

## 4 ประเภทของสัญญาณ 5 กลุ่ม — Slides 21–59

วิชานี้แบ่งสัญญาณตามคุณสมบัติออกเป็น **5 รูปแบบ** (ศึกษาคู่ขนานกันทั้ง CT และ DT):

### 4.1 Continuous-time (CT) vs. Discrete-time (DT) และ Mathematical Notation (Slides 22–26, 131)

| หัวข้อ | Continuous-time Signal (CT / Analog) | Discrete-time Signal (DT) |
|---|---|---|
| นิยาม | มีค่า **ทุกขณะเวลา** พล็อตได้กราฟเส้นต่อเนื่องไม่มีช่วงขาดตอน | มีค่า **เฉพาะบางขณะเวลา** พล็อตได้กราฟแท่ง/จุด (แต่ละค่าเรียกว่า **Sample**) |
| ตัวแปรเวลา | $t \in \mathbb{R}$ (จำนวนจริง, หน่วยเช่น วินาที) | $n \in \mathbb{Z}$ (จำนวนเต็มเท่านั้น, หน่วย **Sample**) |
| สัญลักษณ์ | $x(t), y(t)$ | $x(n), y(n)$ |
| ตัวอย่าง | เสียง, ECG, ไฟบ้าน 220V 50Hz | เสียงที่บันทึกลง CD, ไฟล์ MP3, ข้อมูลในคอมพิวเตอร์ |
| เงื่อนไขวิชานี้ | วิเคราะห์เต็มรูปแบบ | โฟกัสเฉพาะ **Equal Space DT Signal** (ระยะห่างระหว่าง Sample เท่ากัน) |

![[Ch1_S026.png|650]]

> [!warning] กับดัก Mathematical Notation (ออกเตือนทุกปี!)
> 1. ตัวแปรอิสระในวิชานี้คือ **$t$ และ $n$** ส่วน $x, y$ เป็น **ชื่อสัญญาณ** (ตรงข้ามกับ Calculus ที่เขียน $f(x)$)
> 2. **ห้ามเขียน $x$ หรือ $y$ โดดๆ** ต้องเขียน $x(t), y(t)$ หรือ $x(n), y(n)$ เสมอ
> 3. **$x(t)$ หมายถึง $x$ เป็นฟังก์ชันของ $t$ ไม่ใช่ $x \times t$**
> 4. ตัวอย่างผิดบ่อย: $x(t+2) \neq xt + 2x$ แต่หมายถึง **สัญญาณ $x$ ณ เวลา $t+2$**

---

### 4.2 สัญญาณคู่ (Even) และสัญญาณคี่ (Odd) — Slides 27–40

> เจาะลึกหัวข้อนี้ใน [[Even-Odd]]

- **สัญญาณคู่ (Even Signal):** สมมาตร (Symmetry) เทียบกับแกนตั้ง (ฝั่งซ้ายเป็นภาพในกระจกเงาของฝั่งขวา)
  $$x(-t) = x(t) \quad (\text{CT}), \qquad x(-n) = x(n) \quad (\text{DT})$$
  ตัวอย่าง: $\cos(t), t^2$ *(ทริคจำ: `Even` มี 4 ตัวอักษร = เลขคู่)*
- **สัญญาณคี่ (Odd Signal):** ปฏิสมมาตร (Anti-symmetry) เทียบกับแกนตั้ง (สะท้อนกระจกเงา + สะท้อนผิวน้ำกลับหัว)
  $$x(-t) = -x(t) \quad (\text{CT}), \qquad x(-n) = -x(n) \quad (\text{DT})$$
  ตัวอย่าง: $\sin(t), t^3, t$ *(ทริคจำ: `Odd` มี 3 ตัวอักษร = เลขคี่)*

![[Ch1_S029.png|650]]
![[Ch1_S030.png|450]] ![[Ch1_S031.png|450]]

#### การแยกส่วนประกอบคู่และคี่ (Slides 32–35)
สัญญาณทั่วไปมักประกอบด้วยส่วนคู่ ($x_e$) และส่วนคี่ ($x_o$) รวมกัน: $x(t) = x_e(t) + x_o(t)$
$$x_e(t) = \frac{x(t) + x(-t)}{2}, \qquad x_o(t) = \frac{x(t) - x(-t)}{2}$$
*(กรณี DT เปลี่ยน $t \to n$ เหมือนกันทุกประการ)*

**การพิสูจน์:** แทน $x(t)=x_e(t)+x_o(t)$ และใช้สมบัติ $x_e(-t)=x_e(t)$, $x_o(-t)=-x_o(t)$:
$$\frac{x(t)+x(-t)}{2} = \frac{(x_e(t)+x_o(t))+(x_e(t)-x_o(t))}{2} = \frac{2x_e(t)}{2} = x_e(t)$$
$$\frac{x(t)-x(-t)}{2} = \frac{(x_e(t)+x_o(t))-(x_e(t)-x_o(t))}{2} = \frac{2x_o(t)}{2} = x_o(t)$$

> [!example] ตัวอย่าง 1.1 (วิธีตรง) และ 1.2 (วิธีลัด) — Slides 36–40
> จงแยกส่วนประกอบคู่และคี่ของ $x(t) = t\sin(t) + \sin(t)\cos(t) + t^2\sin(t) + \cos^2(t)$
> - **วิธีตรง (ใช้ $\sin(-\theta)=-\sin\theta, \cos(-\theta)=\cos\theta$):** คำนวณ $x(-t) = t\sin(t) - \sin(t)\cos(t) - t^2\sin(t) + \cos^2(t)$ แล้วนำไปบวก/ลบกับ $x(t)$ หาร 2
> - **วิธีลัด (ใช้ได้เฉพาะการคูณหรือหาร ห้ามใช้กับบวกหรือลบ!):**
>   - กฎ: $\text{Even}\times\text{Even}=\text{Even}$, $\text{Odd}\times\text{Odd}=\text{Even}$, $\text{Even}\times\text{Odd}=\text{Odd}$
>   - จำแม่แบบ: $t \to \text{Odd}$, $\sin(t) \to \text{Odd}$, $\cos(t) \to \text{Even}$
>   - แยกทีละพจน์: $t\sin(t)$ (Even), $\sin(t)\cos(t)$ (Odd), $t^2\sin(t)$ (Odd), $\cos^2(t)$ (Even)
> - **คำตอบ:** $x_e(t) = t\sin(t) + \cos^2(t)$ และ $x_o(t) = \sin(t)\cos(t) + t^2\sin(t)$

![[Ch1_S036.png|450]] ![[Ch1_S040.png|450]]

---

### 4.3 สัญญาณคาบ (Periodic) และไม่เป็นคาบ (Non-periodic) — Slides 41–48, 76–91

> เจาะลึกหัวข้อนี้ใน [[Periodic]]

![[Ch1_S042.png|600]]

| ประเภท | เงื่อนไข | คาบ & ความถี่ | Sinusoid |
|---|---|---|---|
| **CT** | $x(t) = x(t+T)$ | คาบ $T$ (วินาที), $f = \frac{1}{T}$ (Hz), $\omega = 2\pi f = \frac{2\pi}{T}$ (rad/s) | $A\cos(\omega_0 t + \phi)$ **เป็นคาบเสมอ** โดยมี $T = \frac{2\pi}{\omega_0}$ |
| **DT** | $x(n) = x(n+N)$ | คาบ $N \in \mathbb{Z}^+$ น้อยที่สุด (Sample), $F = \frac{1}{N}$ (รอบ/Sample) | $A\cos(\Omega_0 n + \phi)$ **เป็นคาบ $\iff \Omega_0 = 2\pi\frac{k}{N}$** ($k,N\in\mathbb{Z}^+$) |

> [!warning] ข้อควรระวังสูงสุด (Slide 45–48)
> **ห้ามใช้สูตร $T = \frac{2\pi}{\omega_0}$ กับสัญญาณ DT!**
> ใน **ตัวอย่าง 1.4** $x(n) = \sin\left(\frac{3\pi}{8}n\right)$:
> - จัดรูป $\sin\left(\frac{3\pi}{8}n + 2\pi k\right) = \sin\left(\frac{3\pi}{8}\left(n + \frac{16}{3}k\right)\right) \implies N = \frac{16}{3}k$
> - เลือก $k=3$ เพื่อได้จำนวนเต็มบวกที่น้อยที่สุด $\implies \mathbf{N = 16}$ **Samples** (ถ้า $k=1,2$ ไม่เป็นจำนวนเต็ม; ถ้า $k=6$ ได้ $32$ ไม่เล็กที่สุด)
> - เทียบกับ **CT** $x(t) = \sin\left(\frac{3\pi}{8}t\right)$ จะได้ $T = \frac{2\pi}{3\pi/8} = \mathbf{\frac{16}{3}}$ วินาที (**คนละค่ากัน!**)

![[Ch1_S047.png|450]] ![[Ch1_S048.png|450]]

#### สรุปตัวอย่าง Periodic 1.8 – 1.13 (Slides 78–91)
- **Ex 1.8:** $x(n) = A\cos(\frac{3}{8}\pi n + \phi) \implies \Omega_0 = \frac{3\pi}{8} = 2\pi\frac{3}{16} \implies$ Periodic, $N = 16$ Samples
- **Ex 1.9:** $x(n) = \cos(2n) \implies \Omega_0 = 2 \neq 2\pi\frac{k}{N} \implies$ **Non-periodic** *(จากกราฟดูคล้ายคาบ 22 แต่ตรวจตารางค่าจริงพบว่า $x(0)=1 \neq x(22)=0.999843 \neq x(44)=0.999373$)*
- **Ex 1.10:** $x(t) = \cos(2t) \implies$ CT Sinusoid เป็นคาบเสมอ, $T = \frac{2\pi}{2} = \pi$
- **Ex 1.11:** $x(n) = A\sin(\frac{3}{8}\pi n)\cos(\frac{1}{8}\pi n) = \frac{A}{2}[\sin(\frac{\pi}{4}n) + \sin(\frac{\pi}{2}n)] \implies N_1=8, N_2=4 \implies N = \text{LCM}(8,4) = 8$
- **Ex 1.12:** $x(n) = \sin(\frac{3\pi}{4}n) + \sin(\frac{\pi}{3}n) \implies N_1=8\,(k=3), N_2=6\,(k=1) \implies N = \text{LCM}(8,6) = 24$
- **Ex 1.13:** $x(t) = \sin(\frac{\pi}{2}t) + \sin(\frac{\pi}{3}t) \implies T_1=4, T_2=6 \implies T = \text{LCM}(4,6) = 12$

![[Ch1_S081.png|450]] ![[Ch1_S083.png|450]]
![[Ch1_S087.png|300]] ![[Ch1_S089.png|300]] ![[Ch1_S091.png|300]]

---

### 4.4 สัญญาณพลังงาน (Energy) และสัญญาณกำลัง (Power) — Slides 49–57

> เจาะลึกหัวข้อนี้ใน [[Energy-Power]]

จากพลังงานและกำลังสูญเสียในตัวต้านทาน $R$: $E = \int_{-\infty}^\infty R i^2(t)\,dt = \int_{-\infty}^\infty \frac{v^2(t)}{R}\,dt$ และ $P = R i^2(t) = \frac{v^2(t)}{R}$
เมื่อกำหนด $R=1$ จะได้สูตรสำหรับสัญญาณทั่วไป:

| Domain | Energy ($E$) | Power ($P$) |
|---|---|---|
| **CT** | $E = \int_{-\infty}^{\infty} x^2(t)\,dt$ | $P = \lim_{T\to\infty}\frac{1}{T}\int_{-T/2}^{T/2} x^2(t)\,dt$ |
| **DT** | $E = \sum_{n=-\infty}^{\infty} x^2(n)$ | $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N} x^2(n)$ |

- **Energy Signal:** $0 < E < \infty$ (จะได้ $P=0$)
- **Power Signal:** $0 < P < \infty$ (จะได้ $E=\infty$)
- **กฎสำคัญ 3 ข้อ (Slides 55–57):**
  1. **Periodic Signal เป็น Power Signal เสมอ** ($P_{CT}=\frac{1}{T}\int_T x^2(t)\,dt$, $P_{DT}=\frac{1}{N}\sum_{n=0}^{N-1} x^2(n)$)
  2. **Energy Signal ไม่มีทางเป็น Power Signal** ($P = \lim_{T\to\infty}\frac{C}{T} = 0$)
  3. **Power Signal ไม่มีทางเป็น Energy Signal** ($E = \lim_{T\to\infty} T\cdot C = \infty$)
- **ตัวอย่าง 1.5–1.7:**
  - **Ex 1.5:** $x(t) = e^{-t}\,(t\ge 0) \implies E = \int_0^\infty e^{-2t}dt = \frac{1}{2} \implies$ **Energy Signal**
  - **Ex 1.6:** $x(n) = (\frac{1}{2})^n\,(n\ge 0) \implies E = \sum_{n=0}^\infty (\frac{1}{4})^n = \frac{1}{1-1/4} = \frac{4}{3} \implies$ **Energy Signal** *(Pattern Matching กับอนุกรมเรขาคณิต $\sum_{n=0}^\infty a^n = \frac{1}{1-a}, |a|<1$)*
  - **Ex 1.7:** $x(n) = 2^n\,(n\ge 0) \implies E = \sum_{n=0}^\infty 4^n = \infty$ และ $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=0}^N 4^n = \infty$ (Exponential $4^N$ โตเร็วกว่า Linear $2N+1$) $\implies$ **ไม่เป็นทั้ง Energy และ Power**

![[Ch1_S049.png|450]] ![[Ch1_S055.png|450]]

---

### 4.5 สัญญาณที่กำหนดค่าได้ (Deterministic) และสัญญาณสุ่ม (Random) — Slides 58–59

- **Deterministic Signal:** ทราบค่าแน่นอนทุกขณะเวลา คำนวณจากสูตรได้เป๊ะๆ เช่น $\sin(2\pi t), (0.5)^n$
- **Random Signal:** ทำนายค่าแน่นอนไม่ได้ มีความไม่แน่นอนแฝง เช่น Noise, ECG, เสียงพูด, คลื่นแผ่นดินไหว (ต่อยอดในวิชา Stochastic ปี 3)

![[Ch1_S059.png|550]]

---

## 5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96

> เจาะลึกหัวข้อนี้ใน [[Basic Signals]]

เปรียบเสมือน **วัสดุก่อสร้าง (อิฐ เหล็กเส้น ตะปู ไม้)** ที่นำไปประกอบเป็นสัญญาณซับซ้อน (Building Blocks)

![[Ch1_S060.png|600]]

1. **Unit Step $u(t), u(n)$ (Slide 62):** ขั้นบันได 1 ขั้น ($1$ เมื่อ $t,n \ge 0$, $0$ เมื่อ $t,n < 0$)
   ![[Ch1_S062.png|550]]

2. **Unit Impulse $\delta(t), \delta(n)$ (Slides 63–72):**
   - DT: $\delta(n) = 1$ ที่ $n=0$ และ $0$ ที่อื่น (เข็มหมุดสูง 1 ต้นเดียว)
   - CT: $\delta(t) = 0\,(t\neq 0)$ และ $\int_{-\infty}^\infty \delta(t)\,dt = 1$ (เสาในจินตนาการ กว้าง $0$ สูง $\infty$ พื้นที่ $1$ = $\lim_{\Delta t\to 0} p_{\Delta t}(t)$)
   - **Sifting Property (การกรอง — ใช้มากในบทที่ 2 Convolution):** เปรียบเหมือนตะแกรงร่อนกรองเอาค่า $x(t_0)$ ออกมาค่าเดียว:
     $$x(t)\delta(t) = x(0)\delta(t), \qquad \int_{-\infty}^{\infty} x(t)\delta(t-t_0)\,dt = x(t_0)$$
   ![[Ch1_S063.png|450]] ![[Ch1_S065.png|450]]
   ![[Ch1_S066.png|450]] ![[Ch1_S068.png|450]]
   ![[Ch1_S069.png|450]] ![[Ch1_S071.png|450]]

3. **Unit Ramp $r(t), r(n)$ (Slides 73–74):** ทางลาดเอียง $45^\circ$ ($r(t)=t$ เมื่อ $t\ge 0$, $r(n)=n$ เมื่อ $n\ge 0$)
   - **ความสัมพันธ์ "ปู่ ($r$) – พ่อ ($u$) – ลูก ($\delta$)":**
     $$\delta(t)=\frac{d}{dt}u(t) \iff u(t)=\int_{-\infty}^t \delta(\tau)\,d\tau, \qquad u(t)=\frac{d}{dt}r(t) \iff r(t)=\int_{-\infty}^t u(\tau)\,d\tau$$
   ![[Ch1_S073.png|450]] ![[Ch1_S074.png|450]]

4. **Sinusoidal Signal & เอกลักษณ์ตรีโกณมิติ (Slides 75–84):**
   - CT: $x(t)=A\cos(\omega_0 t + \phi)$ ($\omega_0$ หน่วย rad/s) | DT: $x(n)=A\cos(\Omega_0 n + \phi)$ ($\Omega_0$ หน่วย rad/Sample)
   ![[Ch1_S076.png|450]] ![[Ch1_S077.png|450]]
   ![[Ch1_S084.png|600]]

5. **Exponential Signal (Slides 92–95):**
   - CT $x(t) = Ae^{bt}$: $b<0$ ลดลงเรื่อยๆ ($e^{-t}$), $b>0$ เพิ่มขึ้นเรื่อยๆ ($e^t$)
   - DT $x(n) = Ar^n$: $0<r<1$ ลด, $r>1$ เพิ่ม, $-1<r<0$ ลดสลับ $+,-$, $r<-1$ เพิ่มสลับ $+,-$
   ![[Ch1_S093.png|450]] ![[Ch1_S094.png|450]]
   ![[Ch1_S095.png|500]]

6. **Complex Exponential Signal (Slide 96):**
   - CT: $x(t) = Ae^{(\alpha+j\beta)t} = Ae^{\alpha t}(\cos\beta t + j\sin\beta t)$ (จาก Euler $e^{j\theta}=\cos\theta+j\sin\theta$)
   - DT: $x(n) = Ar^n$, $r = a+jb = |r|e^{j\phi}$, $|r|=\sqrt{a^2+b^2}$, $\phi=\arctan(b/a) \implies x(n) = A|r|^n e^{j\phi n}$
   ![[Ch1_S096.png|600]]

---

## 6 ตัวดำเนินการกับสัญญาณ (Signal Operations) — Slides 97–148

> เจาะลึกหัวข้อนี้ใน [[Operations]]

แบ่งเป็น **2 กลุ่ม**:

### 6.1 กระทำกับค่าของสัญญาณ (Range Operations — Slides 98–105)
ทำ **จุดต่อจุด** ได้แก่ บวก ($x_1+x_2$), ลบ ($x_1-x_2$), คูณค่าคงที่ ($2x(t)$ ขยายแนวตั้ง, $0.5x(t)$ ย่อแนวตั้ง), คูณสัญญาณ ($x_1\cdot x_2$), หารสัญญาณ ($x_1/x_2$), อินทิเกรต ($\int$), และหาอนุพันธ์ ($\frac{d}{dt}$)

![[Ch1_S098.png|300]] ![[Ch1_S100.png|300]] ![[Ch1_S102.png|300]]
![[Ch1_S103.png|450]] ![[Ch1_S104.png|450]]

### 6.2 กระทำกับตัวแปรเวลา (Domain Operations — Slides 106–116)
1. **Time Shifting:** $y(t) = x(t-t_0)$ / $y(n)=x(n-n_0)$
   - $t_0 > 0$ (เช่น $x(t-2)$): เลื่อน**ขวา** = **Time Delay** (เกิดช้าลง)
   - $t_0 < 0$ (เช่น $x(t+1)$): เลื่อน**ซ้าย** = **Time Advance** (เกิดก่อน)
2. **Time Scaling:**
   - **CT ($y(t)=x(at)$):** เหมือนปุ่มปรับความเร็ว YouTube — $0<a<1$ (0.5x) **ยืดออก** (Slow Motion), $a>1$ (2x) **หดสั้นลง** (Fast Forward)
   - **DT ($y(n)=x(an)$):** $a$ ต้องเป็น **จำนวนเต็ม $> 1$ เท่านั้น** (เพราะ $n\in\mathbb{Z}$) = **Downsampling** เช่น $x(2n)$ ลดจุดครึ่งหนึ่ง, $x(3n)$ เหลือ $1/3$
3. **Time Reflection:** $y(t)=x(-t)$ / $y(n)=x(-n)$ (พลิกซ้าย-ขวา รอบแกน $t=0$ หรือ $n=0$)

![[Ch1_S108.png|450]] ![[Ch1_S109.png|450]]
![[Ch1_S111.png|450]] ![[Ch1_S113.png|450]]
![[Ch1_S115.png|450]] ![[Ch1_S116.png|450]]

### 6.3 การสร้างสัญญาณซับซ้อนด้วยสัญญาณพื้นฐาน (Examples 1.14–1.17 — Slides 117–130)
เทคนิค **"ประตู/หน้าต่าง"** $[u(t-a)-u(t-b)]$ เพื่อตัดสัญญาณให้เหลือเฉพาะช่วง $[a, b]$:
- **Ex 1.14 (Bipolar Pulse):** $x(t) = (u(t)-u(t-1)) - (u(t-1)-u(t-2)) = u(t) - 2u(t-1) + u(t-2)$
- **Ex 1.15 (ขั้น + ลาดลง — ยากที่สุดในชุดนี้):** $x(t) = (u(t)-u(t-1)) + (1-r(t-1))(u(t-1)-u(t-3))$
- **Ex 1.16 (ลาดขึ้น + ขั้น):** $x(t) = r(t)(u(t)-u(t-1)) + (u(t-1)-u(t-2))$
- **Ex 1.17 (Exponential จำกัดช่วง 0–3):** $x(t) = e^{-t}(u(t)-u(t-3))$

![[Ch1_S121.png|450]] ![[Ch1_S125.png|450]]
![[Ch1_S129.png|450]] ![[Ch1_S130.png|450]]

### 6.4 ใช้ Shift + Scale + Reflection ร่วมกัน (Examples 1.18–1.19 — Slides 132–148)
**ข้อควรระวัง:** Time Shift กับ Time Scaling **ไม่มีสมบัติสลับที่!**
- **กฎจำ:** Time Scaling คูณ**เฉพาะตัวแปร $t$**, Time Reflection คูณ $-1$ **เฉพาะตัวแปร $t$**, Time Shift แทนที่ $t$ ด้วย $t-t_0$
- **Ex 1.18 ($x(t) \to x(2t-1)$):**
  - วิธี 1: Delay 1 ($x(t-1)$) $\to$ Scale 2 ($x(2t-1)$)
  - วิธี 2: Scale 2 ($x(2t)$) $\to$ Delay 0.5 ($x(2(t-0.5))=x(2t-1)$)
- **Ex 1.19 ($x(t) \to x(-t+1)$):**
  - วิธี 1: Advance 1 ($x(t+1)$) $\to$ Reflect ($x(-t+1)$)
  - วิธี 2: Reflect ($x(-t)$) $\to$ Delay 1 ($x(-(t-1))=x(-t+1)$)

![[Ch1_S132.png|450]] ![[Ch1_S140.png|450]]
![[Ch1_S148.png|550]]

---

## 7 การอธิบายระบบ + คุณสมบัติ 6 ประการ + ระบบ LTI — Slides 149–213

> เจาะลึกหัวข้อนี้ใน [[System Types]]

เราสามารถนำตัวดำเนินการมาต่อเป็นระบบได้ เช่น ระบบหาค่าเฉลี่ย 3 จุดของ DT:
$$y(n) = \frac{1}{3}\big(x(n) + x(n-1) + x(n-2)\big)$$

![[Ch1_S150.png|600]]

### คุณสมบัติ 6 ประการของระบบ (Slides 151–191)

1. **Memoryless vs. Having Memory (Slides 152–156):**
   - Memoryless: $y$ ปัจจุบันขึ้นกับ $x$ ปัจจุบันเท่านั้น (Ex 1.20 $y(n)=|x(n)|$, Ex 1.21 $y(t)=x^2(t)+2x(t)+1$)
   - Having Memory: ขึ้นกับอดีตหรืออนาคต (Ex 1.22 ค่าเฉลี่ย 3 จุด, Ex 1.23 $\int_{t-T}^{t+T} x^2(\tau)\,d\tau$)

2. **Causal vs. Noncausal (Slides 157–166):**
   - Causal: Output ปัจจุบันไม่ขึ้นกับ Input ในอนาคต → **ระบบ Realtime/Online ต้องเป็น Causal เท่านั้น** (Noncausal ใช้ได้เฉพาะแบบ **Offline**)
   - กฎเช็ค: Memoryless $\to$ Causal; มี Time advance / Time reflection / Time scaling / Integrate เกิน $t$ $\to$ **Noncausal**
   - **Causal:** Ex 1.24 (ค่าเฉลี่ย $n, n-1, n-2$), Ex 1.27 (Accumulator $y(n)=y(n-1)+x(n)$)
   - **Noncausal:** Ex 1.25 ($x(n+1)$), Ex 1.26 ($\int_{t-T}^{t+T}$), Ex 1.28 ($x(2n)$), Ex 1.29 ($x(-n)$), Ex 1.30 ($x(0.5t)$)

3. **BIBO Stable vs. Unstable (Slides 167–172):**
   - Bounded Input ($|x|\le M_x < \infty$) $\implies$ Bounded Output ($|y|\le M_y < \infty$)
   - **Ex 1.31 Accumulator ($y(n)=y(n-1)+x(n)$):** ป้อน $x(n)=u(n)$ ($\le 1$) ได้ $y(n)=n+1 \to \infty \implies$ **Unstable** *(ในคอมฯ จะเกิด Integer Overflow)*
   - **Ex 1.32–1.33:** 3-pt avg ($\le M_x$) และ $|x(n)-x(n-1)|$ ($\le 2M_x$) $\implies$ **BIBO Stable** *(ระวัง $\max|a-b| \le \max|a|+\max|b|$)*
   ![[Ch1_S169.png|550]]

4. **Linear vs. Nonlinear (Slides 173–181):**
   - รวม **Homogeneity** + **Superposition**: ป้อน $ax_1+bx_2$ ต้องได้ $ay_1+by_2$
   - **Ex 1.34** $y(t)=Ax(t)+B \implies$ **Nonlinear** *(กับดัก!)* | **Ex 1.35** AM $y(t)=x(t)\cos(\omega_0 t) \implies$ **Linear** | **Ex 1.36** $(x(n)-x(n-1))^2 \implies$ **Nonlinear**
   ![[Ch1_S174.png|550]]

5. **Time Invariant vs. Time Variant (Slides 182–187):**
   - ป้อน $x(t-t_0)$ ได้ $y_1(t)$ เทียบกับ $y(t-t_0)$ (แทน $t\to t-t_0$ ทุกตำแหน่ง)
   - **Ex 1.37** $Ax(t)+B \implies$ **TI** | **Ex 1.38** AM $x(t)\cos(\omega_0 t) \implies$ **TV** | **Ex 1.39** $x(2n) \implies$ **TV**
   ![[Ch1_S183.png|550]]

6. **Invertible vs. Non-invertible (Slides 188–191):**
   - หาย้อนกลับจาก $y$ เป็น $x$ ได้: **Ex 1.40** Accumulator $y(n)=y(n-1)+x(n) \iff$ **First Difference** $x(n)=y(n)-y(n-1)$ (**Invertible**)
   ![[Ch1_S189.png|450]] ![[Ch1_S191.png|450]]

### การตรวจคุณสมบัติจากกราฟ Input-Output (Slides 192–203)
- **Memory (Ex 1.41–1.42):** เริ่มตรงกัน + จบตรงกัน = Memoryless (1.41); จบไม่ตรง = Memory (1.42)
- **Causal (Ex 1.43–1.44):** จุดเริ่ม Output ห้ามมาก่อน Input (1.43 Causal, 1.44 Noncausal)
- **Time Invariant (Ex 1.45–1.46):** Shift เท่าแต่ขนาดคูณ $1.5$ (1.45 TV); Shift ไม่เท่า $t_0=1$ vs $2$ (1.46 TV)
- **Linear (Ex 1.47–1.48):** $x_3 = 2x_1 \pm x_2 \implies y_3 = 2y_1 \pm y_2$ (Linear)

![[Ch1_S194.png|300]] ![[Ch1_S195.png|300]] ![[Ch1_S196.png|300]] ![[Ch1_S197.png|300]]
![[Ch1_S199.png|300]] ![[Ch1_S200.png|300]] ![[Ch1_S202.png|300]] ![[Ch1_S203.png|300]]

### ระบบ Linear Time-Invariant (LTI) (Slides 204–213)
เมื่อรู้คู่ $(x_1, y_1)$ แล้วป้อน $x_2(t) = \sum_k c_k x_1(t-t_k)$ จะได้ $y_2(t) = \sum_k c_k y_1(t-t_k)$ ทันที!
- **Ex 1.49 (CT LTI):** $x_2(t) = x_1(t) + 2x_1(t-1) - x_1(t-2) \implies y_2(t) = y_1(t) + 2y_1(t-1) - y_1(t-2)$
- **Ex 1.50 (DT LTI):** $x_1(n)=\{\underset{\uparrow}{1}, 2\}$, $x_2(n)=\{\underset{\uparrow}{2}, 3, -1, 2\}$, $y_1(n)=\{\underset{\uparrow}{2}, 1, 0, -1, -2\}$ → ตารางเทียบสัมประสิทธิ์ได้ $c_0=2, c_1=-1, c_2=1 \implies y_2(n) = \{\underset{\uparrow}{4}, 0, 1, -1, -3, 1, -2\}$

![[Ch1_S205.png|450]] ![[Ch1_S207.png|450]]
![[Ch1_S208.png|300]] ![[Ch1_S210.png|300]] ![[Ch1_S213.png|300]]

---

## 8 แบบฝึกหัดท้ายบทและแนวข้อสอบ — Slides 214–234

ดูโจทย์ เฉลยลายมือทุกหน้า (`Slides 214–232`) และแนวข้อสอบ 7 หัวข้อ (`Slides 233–234`) แบบละเอียดได้ที่ [[Exercises Ch1]]
