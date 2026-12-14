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

> [!info] วิธีอ่านโน้ตบทที่ 1 ให้เข้าใจทะลุปรุโปร่ง
> บทที่ 1 วางรากฐานสำคัญที่สุดของทั้งวิชา: **เข้าใจว่าสัญญาณคืออะไร → แยกประเภทสัญญาณเป็น → รู้จักสัญญาณพื้นฐาน 6 ตัว → แปลงสัญญาณด้วยตัวดำเนินการ → วิเคราะห์คุณสมบัติระบบ 6 ด้าน → เข้าใจระบบ LTI เพื่อต่อยอดสู่บทที่ 2–5**
> - อ่านตามลำดับที่อาจารย์สอนในห้อง: [[Lecture Notes Ch1]]
> - ฝึกทำโจทย์ท้ายบท + ดูภาพเฉลยลายมือ + แนวข้อสอบ: [[Exercises Ch1]]
> - แผนผังเชื่อมโยงทุกเรื่อง: [[00 Map Signal]] | [[Signal Graph.canvas|เปิด Canvas]]

---

## สารบัญ

1. [[#1 สัญญาณคืออะไร (Signal) — Slides 1–9]]
2. [[#2 ระบบคืออะไร (System) และวงจรไฟฟ้า (Circuit) — Slides 10–14, 20]]
3. [[#3 ต้นไม้แห่งความรู้ของวิชา EN 812102 — Slides 15–19]]
4. [[#4 ประเภทของสัญญาณ 5 กลุ่ม — Slides 21–59]]
5. [[#5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96]]
6. [[#6 ตัวดำเนินการกับสัญญาณ (Signal Operations) — Slides 97–148]]
7. [[#7 การอธิบายระบบ + คุณสมบัติ 6 ประการ + ระบบ LTI — Slides 149–213]]
8. [[#8 ตารางเชื่อมโยงภาพรวมบทที่ 1 และก้าวต่อไปในบทที่ 2]]

---

## 1 สัญญาณคืออะไร (Signal) — Slides 1–9

> [!summary] นิยามออกสอบ
> **สัญญาณ (Signal)** คือ **ฟังก์ชันของตัวแปรอิสระ (เช่น เวลา)** ที่มี **ข่าวสาร (Information)** บรรจุอยู่ภายใน
> - **ความสำคัญของสัญญาณ:** เราใช้สัญญาณเป็น **สื่อกลางในการส่งและบันทึกข่าวสาร**

### คุณสมบัติร่วม 2 ข้อที่ทุกสัญญาณมีเหมือนกัน

#### ข้อ 1: ต้องมีสาระสำคัญ / ข่าวสาร (Information) บรรจุอยู่ภายใน (Slides 3–4)
หัวใจสำคัญของสัญญาณ **ไม่ได้อยู่ที่หน้าตาของรูปคลื่น** แต่อยู่ที่ข่าวสารที่แฝงอยู่ข้างใน:
- **สัญญาณเสียงพูด** → ข้อความที่ผู้พูดต้องการสื่อไปยังผู้ฟัง
- **สัญญาณโทรศัพท์** → บทสนทนาของคู่สาย
- **สัญญาณไฟจราจร** → สถานะของช่องทางการจราจร (เขียว/แดง/เหลือง)
- **สัญญาณคลื่นไฟฟ้าหัวใจ (ECG)** → สภาวะการทำงานของหัวใจผู้ป่วย
- **Digital Signal & Phase Shift Keying (PSK):** ส่งข้อมูลเลขฐาน 2 (`0` และ `1`) ผ่านระดับแรงดัน (เช่น `+5V / -5V` หรือ `0V / 5V`) หรือผ่านการกลับเฟสของคลื่นไซน์

![[Ch1_S004.png|650]]

#### ข้อ 2: ต้องเป็นฟังก์ชันของตัวแปรอิสระบางตัว (Slides 5–8)
ในชีวิตประจำวัน ตัวแปรอิสระมักเป็น **เวลา ($t$)** เช่น:
- สัญญาณเสียง = ความดันอากาศเทียบกับเวลา (1 มิติ — วัดเป็นแรงดันจากไมโครโฟนเทียบเวลา)
- สัญญาณไฟฟ้า = ความต่างศักย์ ($V$) หรือกระแสไฟฟ้า ($I$) เทียบกับเวลา
- สัญญาณวิทยุ = ความเข้มสนามแม่เหล็กไฟฟ้าเทียบกับเวลา
- สัญญาณแผ่นดินไหว = การสั่นสะเทือนของแผ่นดินเทียบกับเวลา
- สัญญาณไฟจราจร = สถานะหลอดไฟจราจรเทียบกับเวลา

> [!note] ตัวแปรอิสระไม่จำเป็นต้องเป็น "เวลา" เสมอไป และมีได้หลายมิติ!
> - **1 มิติ (1D):** สัญญาณเสียง (ตัวแปรอิสระ 1 ตัวคือเวลา $t$)
> - **2 มิติ (2D):** ภาพนิ่ง (ตัวแปรอิสระ 2 ตัวคือพิกัด $x, y$)
> - **3 มิติ (3D):** ภาพวิดีโอทั่วไป (ตัวแปรอิสระ 3 ตัวคือพิกัด $x, y$ และเวลา $t$)
> - **4 มิติ (4D):** **Realtime MRI** ถ่ายการเคลื่อนไหวของลิ้นและช่องปากขณะพูด (ตัวแปรอิสระ 4 ตัวคือปริภูมิ $x, y, z$ + เวลา $t$)

![[Ch1_S005.png|400]] ![[Ch1_S006.png|450]]

### สิ่งที่เราทำกับสัญญาณ 3 อย่างหลัก (Slide 9)
1. **บรรจุข่าวสารลงในสัญญาณ:** เพื่อส่งออกหรือบันทึกลงสื่อ เช่น ทีวีแปลงภาพเคลื่อนไหวเป็นคลื่นแม่เหล็กไฟฟ้าส่งทางสายอากาศ
2. **ดึงข่าวสารภายในสัญญาณออกมาใช้งาน:** เช่น รับข้อมูลดิจิทัลจากสาย Fiber Optic, แปลงคลื่นโทรศัพท์กลับเป็นเสียงพูด
3. **ปรับปรุงสัญญาณให้เหมาะสมกับงาน:** เช่น ขยายสัญญาณ (Amplify), กำจัดสัญญาณรบกวน (Noise removal), แยกช่องสัญญาณ, เข้ารหัส/ถอดรหัส (มักเป็นงาน Low-level ของวิศวกรโทรคมนาคม ส่วนสายคอมพิวเตอร์มักทำงานระดับสูงกว่า เช่น Computer Network)

---

## 2 ระบบคืออะไร (System) และวงจรไฟฟ้า (Circuit) — Slides 10–14, 20

> [!summary] นิยามออกสอบ
> **ระบบ (System)** คือ สิ่งที่:
> 1. รับ **Input Signal** เข้ามา
> 2. นำสัญญาณที่ได้มา **จัดการ / ประมวลผล / กระทำการต่างๆ**
> 3. ส่ง **Output Signal** ออกไป
> - **ความสำคัญของระบบ:** เราใช้ระบบเป็น **เครื่องมือในการจัดการกับสัญญาณ** (เพราะสัญญาณเป็นสิ่งที่เปลี่ยนตามเวลา จับต้องด้วยมือเปล่าแบบน็อตหรือเหล็กไม่ได้ จึงต้องอาศัยระบบในการจัดการ)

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
   - **Input:** คลื่น Shock wave จากการจุดระเบิดลงดิน → สะท้อนตามชั้นเปลือกโลก → เซนเซอร์เรียงยาวเป็นร้อยเมตรตรวจจับ → **Output:** คลื่นการสั่นสะเทือนที่สะท้อนกลับ นำมาสร้างภาพชั้นหิน (มองหารอยแตก Fault และชั้นหินโค้งรูปโดม/กระทะคว่ำที่กักเก็บน้ำมัน)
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
- **บทที่ 2 (Time Domain):** วิเคราะห์ระบบ LTI ทั้ง CT (Convolution Integral + สมการอนุพันธ์) และ DT (Convolution Sum + สมการผลต่าง) โดยใช้สมบัติ [[#5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96|Sifting Property ของ $\delta(t)$]]
- **บทที่ 3–4 (Transform Domain):** CT → **Laplace Transform (S-domain)** และ DT → **Z-Transform (Z-domain)** (ต่อยอดสู่วิชา Control และ Robotics)
- **บทที่ 5 (Frequency Domain):** **Fourier Transform**, **DTFT**, และ **Sampling Theorem** (ต่อยอดสู่ Digital Communication, Spectrum Analysis, Filter Design, Random Process และ DSP)

---

## 4 ประเภทของสัญญาณ 5 กลุ่ม — Slides 21–59

วิชานี้แบ่งสัญญาณตามคุณสมบัติออกเป็น **5 รูปแบบ** (ศึกษาคู่ขนานกันทั้ง CT และ DT):

### 4.1 Continuous-time (CT) vs. Discrete-time (DT) และ Mathematical Notation (Slides 22–26, 131)

| หัวข้อ | Continuous-time Signal (CT / Analog) | Discrete-time Signal (DT) |
|---|---|---|
| นิยาม | มีค่า **ทุกขณะเวลา** พล็อตได้กราฟเส้นต่อเนื่องไม่มีช่วงขาดตอน | มีค่า **เฉพาะบางขณะเวลา** พล็อตได้กราฟแท่ง/เข็มหมุด (แต่ละค่าเรียกว่า **Sample**) |
| ตัวแปรเวลา | $t \in \mathbb{R}$ (จำนวนจริง, หน่วยเช่น วินาที) | $n \in \mathbb{Z}$ (จำนวนเต็มเท่านั้น, หน่วย **Sample**) |
| สัญลักษณ์ | $x(t), y(t)$ | $x(n), y(n)$ |
| ตัวอย่าง | เสียง, ECG, ไฟบ้าน 220V 50Hz | เสียงที่บันทึกลง CD, ไฟล์ MP3, ข้อมูลในคอมพิวเตอร์ |
| เงื่อนไขวิชานี้ | วิเคราะห์เต็มรูปแบบ | โฟกัสเฉพาะ **Equal Space DT Signal** (ระยะห่างระหว่าง Sample เท่ากัน) |

![[Ch1_S026.png|650]]

> [!warning] กับดัก Mathematical Notation (ออกเตือนทุกปี!)
> 1. ตัวแปรอิสระในวิชานี้คือ **$t$ และ $n$** ส่วน $x, y$ เป็น **ชื่อสัญญาณ** (ตรงข้ามกับ Calculus ที่ให้ $x,y$ เป็นตัวแปรอิสระแล้วเขียน $f(x)$)
> 2. **ห้ามเขียน $x$ หรือ $y$ โดดๆ** ต้องเขียน $x(t), y(t)$ หรือ $x(n), y(n)$ เสมอ
> 3. **$x(t)$ หมายถึง $x$ เป็นฟังก์ชันของ $t$ ไม่ใช่ $x \times t$**
> 4. ตัวอย่างผิดบ่อย: $x(t+2) \neq xt + 2x$ แต่หมายถึง **สัญญาณ $x$ ณ เวลา $t+2$**

---

### 4.2 สัญญาณคู่ (Even) และสัญญาณคี่ (Odd) — Slides 27–40

> เจาะลึกเพิ่มเติมใน [[Even-Odd]] | เชื่อมโยง: สัญญาณ Even เป็นกรณีพิเศษของ [[#6.2 กระทำกับตัวแปรเวลา (Domain Operations — Slides 106–116)|Time Reflection]] ที่พลิกแล้วหน้าตาเหมือนเดิม!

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
> - **วิธีตรง (ใช้ $\sin(-\theta)=-\sin\theta,\; \cos(-\theta)=\cos\theta$):**
>   1. หา $x(-t) = (-t)\sin(-t) + \sin(-t)\cos(-t) + (-t)^2\sin(-t) + \cos^2(-t) = t\sin(t) - \sin(t)\cos(t) - t^2\sin(t) + \cos^2(t)$
>   2. $x_e(t) = \frac{x(t)+x(-t)}{2} = \frac{2t\sin(t) + 2\cos^2(t)}{2} = t\sin(t) + \cos^2(t)$
>   3. $x_o(t) = \frac{x(t)-x(-t)}{2} = \frac{2\sin(t)\cos(t) + 2t^2\sin(t)}{2} = \sin(t)\cos(t) + t^2\sin(t)$
> - **วิธีลัด (ใช้ได้เฉพาะการคูณหรือหาร ห้ามใช้กับบวกหรือลบ!):**
>   - กฎ: $\text{Even}\times\text{Even}=\text{Even}$, $\text{Odd}\times\text{Odd}=\text{Even}$, $\text{Even}\times\text{Odd}=\text{Odd}$
>   - แม่แบบ: $t \to \text{Odd}$, $\sin(t) \to \text{Odd}$, $\cos(t) \to \text{Even}$
>   - $t\cdot\sin(t) = \text{Odd}\cdot\text{Odd} = \mathbf{Even}$
>   - $\sin(t)\cdot\cos(t) = \text{Odd}\cdot\text{Even} = \mathbf{Odd}$
>   - $t\cdot t\cdot\sin(t) = (\text{Odd}\cdot\text{Odd})\cdot\text{Odd} = \text{Even}\cdot\text{Odd} = \mathbf{Odd}$
>   - $\cos(t)\cdot\cos(t) = \text{Even}\cdot\text{Even} = \mathbf{Even}$

![[Ch1_S036.png|300]] ![[Ch1_S037.png|300]] ![[Ch1_S040.png|300]]

---

### 4.3 สัญญาณคาบ (Periodic) และไม่เป็นคาบ (Non-periodic) — Slides 41–48, 76–91

> เจาะลึกเพิ่มเติมใน [[Periodic]] | เชื่อมโยง: ทุกสัญญาณ Periodic จะเป็น **Power Signal** เสมอ (ดู [[#4.4 สัญญาณพลังงาน (Energy) และสัญญาณกำลัง (Power) — Slides 49–57|หัวข้อ 4.4]])

![[Ch1_S042.png|600]]

| ประเภท | เงื่อนไข | คาบ & ความถี่ | Sinusoid |
|---|---|---|---|
| **CT** | $x(t) = x(t+T)$ | คาบ $T$ (วินาที), $f = \frac{1}{T}$ (Hz), $\omega = 2\pi f = \frac{2\pi}{T}$ (rad/s) | $A\cos(\omega_0 t + \phi)$ **เป็นคาบเสมอ** โดยมี $T = \frac{2\pi}{\omega_0}$ |
| **DT** | $x(n) = x(n+N)$ | คาบ $N \in \mathbb{Z}^+$ น้อยที่สุด (Sample), $F = \frac{1}{N}$ (รอบ/Sample) | $A\cos(\Omega_0 n + \phi)$ **เป็นคาบ $\iff \Omega_0 = 2\pi\frac{k}{N}$** ($k,N\in\mathbb{Z}^+$) |

- **Ex (Slide 43):** พิสูจน์ $x(t)=A\cos(\omega_0 t+\phi)$ มีคาบ $T=\frac{2\pi}{\omega_0}$ เพราะ $x(t+T)=A\cos(\omega_0 t + 2\pi + \phi) = A\cos(\omega_0 t+\phi) = x(t)$; เช่น $x(t)=\sin(4\pi t)$ มี $\omega_0=4\pi \implies T = \frac{2\pi}{4\pi} = 0.5$ วินาที

> [!warning] กับดักข้อสอบ DT (ตัวอย่าง 1.4 — Slides 45–48)
> **ห้ามใช้สูตร $T = \frac{2\pi}{\omega_0}$ กับสัญญาณ DT!** เพราะ $N$ เป็นจำนวน Sample ต้องเป็น **จำนวนเต็มบวกเท่านั้น**
> - **DT:** $x(n) = \sin\left(\frac{3\pi}{8}n\right)$ → ใช้ $\sin(\theta)=\sin(\theta+2\pi k)$:
>   $$\sin\left(\frac{3\pi}{8}n + 2\pi k\right) = \sin\left(\frac{3\pi}{8}\left(n + 2\pi k\cdot\frac{8}{3\pi}\right)\right) = \sin\left(\frac{3\pi}{8}\left(n + \frac{16}{3}k\right)\right)$$
>   ต้องการ $N = \frac{16}{3}k$ เป็นจำนวนเต็มบวกที่น้อยที่สุด → เลือก $k=3 \implies \mathbf{N = 16}$ **Samples** *(ถ้า $k=1,2$ ได้เศษส่วน; ถ้า $k=6$ ได้ $32$ ไม่เล็กสุด)*
> - **เทียบ CT:** $x(t) = \sin\left(\frac{3\pi}{8}t\right) \implies T = \frac{2\pi}{3\pi/8} = \mathbf{\frac{16}{3}}$ วินาที (**คนละค่ากัน!**)

![[Ch1_S047.png|450]] ![[Ch1_S048.png|450]]

#### ตัวอย่าง Periodic 1.8 – 1.13 แบบละเอียด (Slides 78–91)
- **ทำไม DT Sinusoid ถึงเป็นคาบก็ต่อเมื่อ $\Omega_0 = 2\pi\frac{k}{N}$?** (Slide 78): แทน $\Omega_0=2\pi\frac{k}{N}$ ลงใน $x(n+N) = A\cos\left(2\pi\frac{k}{N}(n+N)+\phi\right) = A\cos\left(2\pi\frac{k}{N}n + 2\pi k + \phi\right) = A\cos\left(2\pi\frac{k}{N}n + \phi\right) = x(n)$
- **Ex 1.8:** $x(n) = A\cos(\frac{3}{8}\pi n + \phi) \implies \Omega_0 = \frac{3\pi}{8} = 2\pi\cdot\frac{3}{16}$ ($k=3, N=16$) $\implies$ **Periodic, $N = 16$ Samples**
- **Ex 1.9:** $x(n) = \cos(2n) \implies \Omega_0 = 2$ ไม่มีตัว $\pi$ มาตัด จึงเขียนในรูป $2\pi\frac{k}{N}$ ($k,N\in\mathbb{Z}$) ไม่ได้ $\implies$ **Non-periodic** *(จากกราฟดูคล้ายคาบ 22 แต่ตรวจตารางค่าจริงพบว่า $x(0)=1 \neq x(22)=0.999843 \neq x(44)=0.999373$)*
- **Ex 1.10:** $x(t) = \cos(2t) \implies$ เป็น CT Sinusoid จึงเป็น Periodic เสมอ! ได้ $\omega_0=2 \implies T = \frac{2\pi}{2} = \pi$
- **Ex 1.11 (หลายความถี่คูณกัน → แตกเป็นผลบวกก่อน แล้วหา ค.ร.น.):**
  $x(n) = A\sin\left(\frac{3}{8}\pi n\right)\cos\left(\frac{1}{8}\pi n\right)$ ใช้ $\sin\theta\cos\phi = \frac{1}{2}[\sin(\theta-\phi)+\sin(\theta+\phi)]$:
  $$x(n) = \frac{A}{2}\left[\sin\left(\frac{\pi}{4}n\right) + \sin\left(\frac{\pi}{2}n\right)\right]$$
  - พจน์แรก: $\Omega_0 = \frac{\pi}{4} = 2\pi\frac{1}{8} \implies N_1 = 8$ | พจน์สอง: $\Omega_0 = \frac{\pi}{2} = 2\pi\frac{1}{4} \implies N_2 = 4$
  - ค.ร.น. ของ $8$ และ $4$ = **8** $\implies$ **Periodic, $N = 8$ Samples**
- **Ex 1.12:** $x(n) = \sin\left(\frac{3\pi}{4}n\right) + \sin\left(\frac{\pi}{3}n\right)$
  - $\frac{3\pi}{4} = 2\pi\frac{3}{8} \implies N_1 = 8\,(k=3)$ | $\frac{\pi}{3} = 2\pi\frac{1}{6} \implies N_2 = 6\,(k=1)$
  - ค.ร.น. ของ $8$ และ $6$ = **24** $\implies$ **Periodic, $N = 24$ Samples**
- **Ex 1.13:** $x(t) = \sin\left(\frac{\pi}{2}t\right) + \sin\left(\frac{\pi}{3}t\right)$
  - $T_1 = \frac{2\pi}{\pi/2} = 4$ | $T_2 = \frac{2\pi}{\pi/3} = 6$ $\implies$ ค.ร.น. ของ $4$ และ $6$ = **12** $\implies$ **Periodic, $T = 12$ วินาที**

![[Ch1_S081.png|450]] ![[Ch1_S083.png|450]]
![[Ch1_S087.png|300]] ![[Ch1_S089.png|300]] ![[Ch1_S091.png|300]]

---

### 4.4 สัญญาณพลังงาน (Energy) และสัญญาณกำลัง (Power) — Slides 49–57

> เจาะลึกเพิ่มเติมใน [[Energy-Power]]

จากพลังงานและกำลังสูญเสียในตัวต้านทาน $R$: $E = \int_{-\infty}^\infty R i^2(t)\,dt = \int_{-\infty}^\infty \frac{v^2(t)}{R}\,dt$ และ $P = R i^2(t) = \frac{v^2(t)}{R}$
เมื่อกำหนด $R=1$ เพื่อใช้เป็นสูตรทั่วไปสำหรับสัญญาณ:

| Domain | Energy ($E$) | Power ($P$) |
|---|---|---|
| **CT** | $E = \int_{-\infty}^{\infty} x^2(t)\,dt$ | $P = \lim_{T\to\infty}\frac{1}{T}\int_{-T/2}^{T/2} x^2(t)\,dt$ |
| **DT** | $E = \sum_{n=-\infty}^{\infty} x^2(n)$ | $P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N} x^2(n)$ |

- **Energy Signal:** $0 < E < \infty$ (จะได้ $P=0$)
- **Power Signal:** $0 < P < \infty$ (จะได้ $E=\infty$)
- **กฎสำคัญ 3 ข้อ (Slides 55–57):**
  1. **Periodic Signal เป็น Power Signal เสมอ** (คิดเฉลี่ย 1 คาบ): $P_{CT}=\frac{1}{T}\int_T x^2(t)\,dt$, $P_{DT}=\frac{1}{N}\sum_{n=0}^{N-1} x^2(n)$
  2. **Energy Signal ไม่มีทางเป็น Power Signal:** ถ้า $E=C<\infty \implies P = \lim_{T\to\infty}\frac{C}{T} = 0$ (ผิดเงื่อนไข $P>0$)
  3. **Power Signal ไม่มีทางเป็น Energy Signal:** ถ้า $P=C<\infty \implies E = \lim_{T\to\infty} T\cdot C = \infty$ (ผิดเงื่อนไข $E<\infty$)

> [!example] ตัวอย่าง 1.5 – 1.7 (Slides 52–54)
> - **Ex 1.5:** $x(t) = e^{-t}\,(t\ge 0), \; 0\,(t<0)$
>   $$E = \int_0^\infty (e^{-t})^2 dt = \int_0^\infty e^{-2t}dt = \left.-\frac{1}{2}e^{-2t}\right|_0^\infty = 0 + \frac{1}{2} = \frac{1}{2} \implies \textbf{Energy Signal}$$
> - **Ex 1.6:** $x(n) = \left(\frac{1}{2}\right)^n\,(n\ge 0), \; 0\,(n<0)$
>   ใช้สูตรอนุกรมเรขาคณิต $\sum_{n=0}^\infty a^n = \frac{1}{1-a}$ ($|a|<1$):
>   $$E = \sum_{n=0}^\infty \left(\left(\frac{1}{2}\right)^n\right)^2 = \sum_{n=0}^\infty \left(\frac{1}{4}\right)^n = \frac{1}{1 - \frac{1}{4}} = \frac{4}{3} \implies \textbf{Energy Signal}$$
> - **Ex 1.7:** $x(n) = 2^n\,(n\ge 0), \; 0\,(n<0)$
>   $$E = \sum_{n=0}^\infty (2^n)^2 = \sum_{n=0}^\infty 4^n = \infty, \qquad P = \lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=0}^N 4^n = \infty$$
>   (เพราะพจน์ Exponential $4^N$ โตเร็วกว่าพจน์ Linear $2N+1$ มาก) $\implies$ **ไม่เป็นทั้ง Energy และ Power Signal**

![[Ch1_S049.png|450]] ![[Ch1_S055.png|450]]

---

### 4.5 สัญญาณที่กำหนดค่าได้ (Deterministic) และสัญญาณสุ่ม (Random) — Slides 58–59

- **Deterministic Signal:** ทราบค่าแน่นอนทุกขณะเวลา คำนวณจากสูตรคณิตศาสตร์ได้เป๊ะๆ เช่น $\sin(2\pi t), (0.5)^n$
- **Random Signal:** ทำนายค่าแน่นอนไม่ได้ มีความไม่แน่นอนแฝง เช่น Noise, ECG, เสียงพูด, คลื่นแผ่นดินไหว (ต่อยอดในวิชา Stochastic ปี 3)

![[Ch1_S059.png|550]]

---

## 5 สัญญาณพื้นฐาน 6 ชนิด (Basic Signals) — Slides 60–96

> เจาะลึกเพิ่มเติมใน [[Basic Signals]]

เปรียบเสมือน **วัสดุก่อสร้าง (อิฐ เหล็กเส้น ตะปู ไม้)** ที่นำไปประกอบเป็นสัญญาณซับซ้อน (Building Blocks)

![[Ch1_S060.png|600]]

1. **Unit Step $u(t), u(n)$ (Slide 62):** ขั้นบันได 1 ขั้น ($1$ เมื่อ $t,n \ge 0$, $0$ เมื่อ $t,n < 0$)
   ![[Ch1_S062.png|550]]

2. **Unit Impulse $\delta(t), \delta(n)$ (Slides 63–72):**
   - **DT:** $\delta(n) = 1$ ที่ $n=0$ และ $0$ ที่อื่น (เข็มหมุดสูง 1 ต้นเดียว — สัญญาณที่เล็กที่สุด)
   - **CT:** $\delta(t) = 0\,(t\neq 0)$ และ $\int_{-\infty}^\infty \delta(t)\,dt = 1$ (เสาในจินตนาการ กว้าง $0$ สูง $\infty$ พื้นที่ $1$ มองจาก $\lim_{\Delta t\to 0} p_{\Delta t}(t)$ โดย $p_{\Delta t}(t)=\frac{1}{\Delta t}$ บน $(-\frac{\Delta t}{2},\frac{\Delta t}{2})$)
   - **Sifting Property (คุณสมบัติการกรอง — ใช้มากในบทที่ 2 Convolution):** เปรียบเหมือนตะแกรงร่อนกรองเอาค่า $x(t_0)$ ออกมาค่าเดียวในทางคณิตศาสตร์:
     $$x(t)\delta(t) = x(0)\delta(t), \qquad \int_{-\infty}^{\infty} x(t)\delta(t-t_0)\,dt = x(t_0)$$
   ![[Ch1_S063.png|450]] ![[Ch1_S065.png|450]]
   ![[Ch1_S066.png|450]] ![[Ch1_S068.png|450]]
   ![[Ch1_S069.png|450]] ![[Ch1_S071.png|450]]

3. **Unit Ramp $r(t), r(n)$ (Slides 73–74):** ทางลาดเอียง $45^\circ$ ($r(t)=t$ เมื่อ $t\ge 0$, $r(n)=n$ เมื่อ $n\ge 0$)
   - **ความสัมพันธ์ "ปู่ ($r$) – พ่อ ($u$) – ลูก ($\delta$)":** ดิฟลงมาเป็นลูก อินทิเกรตขึ้นไปเป็นพ่อ/ปู่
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

> เจาะลึกเพิ่มเติมใน [[Operations]]

แบ่งเป็น **2 กลุ่ม**:

### 6.1 กระทำกับค่าของสัญญาณ (Range Operations — Slides 98–105)
ทำ **จุดต่อจุด (Point-by-point)** ทั้ง CT และ DT ได้แก่ บวก ($x_1+x_2$), ลบ ($x_1-x_2$), คูณค่าคงที่ ($2x(t)$ ขยายแนวตั้ง, $0.5x(t)$ ย่อแนวตั้ง), คูณสัญญาณ ($x_1\cdot x_2$), หารสัญญาณ ($x_1/x_2$), อินทิเกรต ($\int$), และหาอนุพันธ์ ($\frac{d}{dt}$)

![[Ch1_S098.png|300]] ![[Ch1_S100.png|300]] ![[Ch1_S102.png|300]]
![[Ch1_S103.png|450]] ![[Ch1_S104.png|450]]

### 6.2 กระทำกับตัวแปรเวลา (Domain Operations — Slides 106–116)
1. **Time Shifting:** $y(t) = x(t-t_0)$ / $y(n)=x(n-n_0)$
   - $t_0 > 0$ (เช่น $x(t-2)$): เลื่อน**ขวา** = **Time Delay** (เกิดช้าลง) — *เหตุผล: ดู $u(t-1)$ เงื่อนไขเปลี่ยนเป็น $t-1\ge 0 \iff t\ge 1$ กราฟจึงไปเริ่มที่ $1$*
   - $t_0 < 0$ (เช่น $x(t+1)$): เลื่อน**ซ้าย** = **Time Advance** (เกิดก่อน)
2. **Time Scaling:**
   - **CT ($y(t)=x(at)$):** เหมือนปุ่มปรับความเร็ว YouTube — $0<a<1$ (0.5x) **ยืดออก** (Slow Motion ใช้เวลามากขึ้น 2 เท่า), $a>1$ (2x) **หดสั้นลง** (Fast Forward ใช้เวลาลดลงครึ่งเดียว)
   - **DT ($y(n)=x(an)$):** $a$ ต้องเป็น **จำนวนเต็ม $> 1$ เท่านั้น** (เพราะ $n\in\mathbb{Z}$ เป็นทศนิยมไม่ได้) = **Downsampling** เช่น $x(2n)$ เก็บเฉพาะ $n$ คู่ (ลดจุดครึ่งหนึ่ง), $x(3n)$ เก็บเฉพาะพหุคูณของ 3 (เหลือ $1/3$)
3. **Time Reflection:** $y(t)=x(-t)$ / $y(n)=x(-n)$ (พลิกซ้าย-ขวา รอบแกน $t=0$ หรือ $n=0$)

![[Ch1_S108.png|450]] ![[Ch1_S109.png|450]]
![[Ch1_S111.png|450]] ![[Ch1_S113.png|450]]
![[Ch1_S115.png|450]] ![[Ch1_S116.png|450]]

### 6.3 การสร้างสัญญาณซับซ้อนด้วยสัญญาณพื้นฐาน (Examples 1.14–1.17 — Slides 117–130)
เทคนิค **"ประตู/หน้าต่าง (Window/Gate)"** $[u(t-a)-u(t-b)]$ เพื่อตัดสัญญาณให้มีค่าเฉพาะช่วง $[a, b]$:

- **Ex 1.14 (Bipolar Pulse — Slides 118–121):** $+1$ บน $[0,1]$ และ $-1$ บน $[1,2]$
  - **Part A:** กล่องสูง $+1$ บน $[0,1]$ = $u(t)-u(t-1)$
  - **Part B:** กล่องกลับหัว $-1$ บน $[1,2]$ = $-(u(t-1)-u(t-2))$
  - **รวม:** $x(t) = (u(t)-u(t-1)) - (u(t-1)-u(t-2)) = u(t) - 2u(t-1) + u(t-2)$
- **Ex 1.15 (ขั้น + ลาดลง 1→3 — Slides 122–125):** $+1$ บน $[0,1]$, ลาดลงจาก $+1$ ที่ $t=1$ ถึง $-1$ ที่ $t=3$
  - **Part A:** $u(t)-u(t-1)$
  - **Part B:** จินตนาการกล่องสี่เหลี่ยมสูง $1$ บน $[1,3]$ คือ $[u(t-1)-u(t-3)]$ **ลบด้วย** สามเหลี่ยมลาดขึ้น $0\to 2$ บน $[1,3]$ คือ $r(t-1)[u(t-1)-u(t-3)]$ (เช็คจุด: $t=1 \to 1-0=1$, $t=2 \to 1-1=0$, $t=3 \to 1-2=-1$)
  - **รวม:** $x(t) = (u(t)-u(t-1)) + (1-r(t-1))(u(t-1)-u(t-3))$
- **Ex 1.16 (ลาดขึ้น + ขั้น — Slides 126–129):** ลาดขึ้น $0\to 1$ บน $[0,1]$, คงที่ $+1$ บน $[1,2]$
  - **Part A:** เอา $r(t)$ มาตัดจบด้วยประตู $0\to 1$ = $r(t)(u(t)-u(t-1))$
  - **Part B:** $u(t-1)-u(t-2)$
  - **รวม:** $x(t) = r(t)(u(t)-u(t-1)) + (u(t-1)-u(t-2))$
- **Ex 1.17 (Exponential จำกัดช่วง 0–3 — Slide 130):** $x(t) = e^{-t}(u(t)-u(t-3))$

![[Ch1_S118.png|300]] ![[Ch1_S121.png|300]] ![[Ch1_S124.png|300]]
![[Ch1_S125.png|300]] ![[Ch1_S129.png|300]] ![[Ch1_S130.png|300]]

### 6.4 ใช้ Shift + Scale + Reflection ร่วมกัน (Examples 1.18–1.19 — Slides 132–148)
**ข้อควรระวัง:** Time Shift กับ Time Scaling **ไม่มีสมบัติสลับที่!**
- **กฎจำ:** Time Scaling คูณ**เฉพาะตัวแปร $t$**, Time Reflection คูณ $-1$ **เฉพาะตัวแปร $t$**, Time Shift แทนที่ $t$ ด้วย $t-t_0$
- **Ex 1.18 ($x(t) \to x(2t-1)$) — Slides 133–140:** (จาก $x(t)$ ช่วง $[0, 3]$)
  - **วิธี 1 (Shift ก่อน):** $x(t) \xrightarrow{\text{Delay } 1} x(t-1)$ (ช่วง $[1,4]$) $\xrightarrow{\text{Scale } 2\text{ (คูณเฉพาะ }t)} x(2t-1)$ (หดครึ่ง → ช่วง $[0.5, 2]$)
  - **วิธี 2 (Scale ก่อน):** $x(t) \xrightarrow{\text{Scale } 2} x(2t)$ (ช่วง $[0,1.5]$) $\xrightarrow{\text{Delay } 0.5\text{ (แทน }t\to t-0.5)} x(2(t-0.5)) = x(2t-1)$ (ช่วง $[0.5, 2]$)
- **Ex 1.19 ($x(t) \to x(-t+1)$) — Slides 141–148:** (จาก $x(t)$ ช่วง $[0, 3]$)
  - **วิธี 1 (Advance ก่อน):** $x(t) \xrightarrow{\text{Advance } 1} x(t+1)$ (ช่วง $[-1,2]$) $\xrightarrow{\text{Reflect (คูณ }-1\text{ เฉพาะ }t)} x(-t+1)$ (ช่วง $[-2, 1]$)
  - **วิธี 2 (Reflect ก่อน):** $x(t) \xrightarrow{\text{Reflect}} x(-t)$ (ช่วง $[-3,0]$) $\xrightarrow{\text{Delay } 1\text{ (แทน }t\to t-1)} x(-(t-1)) = x(-t+1)$ (ช่วง $[-2, 1]$)

![[Ch1_S132.png|300]] ![[Ch1_S135.png|300]] ![[Ch1_S136.png|300]]
![[Ch1_S140.png|300]] ![[Ch1_S143.png|300]] ![[Ch1_S148.png|300]]

---

## 7 การอธิบายระบบ + คุณสมบัติ 6 ประการ + ระบบ LTI — Slides 149–213

> เจาะลึกวิธีพิสูจน์ครบทุกขั้นตอนของ **Ex 1.20–1.50** และ Block Diagrams ใน [[System Types]]

เราสามารถนำตัวดำเนินการมาต่อเป็นระบบได้ เช่น ระบบหาค่าเฉลี่ย 3 จุดของ DT (Slide 150):
$$y(n) = \frac{1}{3}\big(x(n) + x(n-1) + x(n-2)\big)$$

![[Ch1_S150.png|550]]

### สรุปคุณสมบัติ 6 ประการของระบบ (Slides 151–191)

1. **Memoryless vs. Having Memory (Ex 1.20–1.23):**
   - Memoryless: Output ปัจจุบันขึ้นกับ Input ปัจจุบันเท่านั้น → Ex 1.20 ($y(n)=|x(n)|$), Ex 1.21 ($y(t)=x^2(t)+2x(t)+1$)
   - Having Memory: ขึ้นกับอดีตหรืออนาคต (มี Shift/Scale/Reflect/Integrate ที่ไม่หักล้างกัน) → Ex 1.22 (3-pt avg), Ex 1.23 ($\int_{t-T}^{t+T} x^2(\tau)\,d\tau$)

2. **Causal vs. Noncausal (Ex 1.24–1.30):**
   - Causal: Output ปัจจุบันไม่ขึ้นกับ Input ในอนาคต → **ระบบ Realtime/Online ต้องเป็น Causal เท่านั้น** (Noncausal ใช้ได้เฉพาะแบบ **Offline** ที่มีข้อมูลบันทึกไว้ครบแล้ว)
   - กฎเช็ค: Memoryless $\to$ Causal; มี Time advance / Time reflection / Time scaling / Integrate เกิน $t$ $\to$ **Noncausal**
   - **Causal:** Ex 1.24 (3-pt avg อดีต), Ex 1.27 (**Accumulator** $y(n)=y(n-1)+x(n)$)
   - **Noncausal:** Ex 1.25 ($x(n+1)$), Ex 1.26 ($\int_{t-T}^{t+T}$), Ex 1.28 ($x(2n)$ ที่ $n=1\to x(2)$), Ex 1.29 ($x(-n)$ ที่ $n=-1\to x(1)$), Ex 1.30 ($x(0.5t)$ ที่ $t=-1\to x(-0.5)$)

3. **BIBO Stable vs. Unstable (Ex 1.31–1.33):**
   - Bounded Input ($|x|\le M_x < \infty$) $\implies$ Bounded Output ($|y|\le M_y < \infty$)
   - **Ex 1.31 Accumulator:** ป้อน $x(n)=u(n)$ ($\le 1$) ได้ $y(n)=n+1 \to \infty \implies$ **Unstable** *(ในคอมฯ เกิด Integer Overflow เช่นเกิน 8-bit `255`)*
   - **Ex 1.32** (3-pt avg): $\max|y(n)|\le M_x < \infty \implies$ **BIBO Stable**
   - **Ex 1.33** ($y(n)=|x(n)-x(n-1)|$): $\max|y(n)|\le 2M_x < \infty \implies$ **BIBO Stable** *(ระวังอสมการสามเหลี่ยม $\max|a-b| \le \max|a|+\max|b|$!)*
   ![[Ch1_S169.png|550]]

4. **Linear vs. Nonlinear (Ex 1.34–1.36):**
   - รวม **Homogeneity** + **Superposition**: ตรวจ $y_3(t) \stackrel{?}{=} ay_1(t)+by_2(t)$ เมื่อป้อน $ax_1+bx_2$
   - **Ex 1.34** $y(t)=Ax(t)+B$: $y_3 = Aax_1+Abx_2+B \neq Aax_1+Abx_2+(a+b)B \implies$ **Nonlinear** *(กับดัก!)*
   - **Ex 1.35** AM $y(t)=x(t)\cos(\omega_0 t)$: $y_3 = ay_1+by_2 \implies$ **Linear**
   - **Ex 1.36** $y(n)=(x(n)-x(n-1))^2$: $y_3 \neq ay_1+by_2 \implies$ **Nonlinear**
   ![[Ch1_S174.png|550]]

5. **Time Invariant vs. Time Variant (Ex 1.37–1.39):**
   - เทียบ $y_1(t)$ (ป้อน $x(t-t_0)$) กับ $y(t-t_0)$ (แทน $t\to t-t_0$ **ทุกตำแหน่งที่มี $t$**)
   - **Ex 1.37** $Ax(t)+B$: $y_1(t)=Ax(t-t_0)+B=y(t-t_0) \implies$ **Time Invariant**
   - **Ex 1.38** AM $x(t)\cos(\omega_0 t)$: $y_1(t)=x(t-t_0)\cos(\omega_0 t) \neq x(t-t_0)\cos(\omega_0(t-t_0)) \implies$ **Time Variant**
   - **Ex 1.39** $y(n)=x(2n)$: $y_1(n)=x(2n-n_0) \neq x(2(n-n_0))=x(2n-2n_0) \implies$ **Time Variant**
   ![[Ch1_S183.png|550]]

6. **Invertible vs. Non-invertible (Ex 1.40):**
   - จัดรูปสมการเขียน $x$ ในรูปของ $y$ ได้ = ย้อนกลับได้:
   - **Ex 1.40 Accumulator** $y(n)=y(n-1)+x(n) \iff x(n)=y(n)-y(n-1)$ (**First Difference** เป็น Inverse) $\implies$ **Invertible**
   ![[Ch1_S189.png|450]] ![[Ch1_S191.png|450]]

### การตรวจคุณสมบัติจากกราฟ Input-Output (Slides 192–203)
- **Memory (Ex 1.41–1.42):** จุดเริ่ม + จุดจบตรงกัน = Memoryless (1.41); จบไม่ตรง = Memory (1.42)
- **Causal (Ex 1.43–1.44):** จุดเริ่ม Output ห้ามมาก่อน Input (1.43 Causal, 1.44 Noncausal)
- **Time Invariant (Ex 1.45–1.46):** Shift เท่าแต่ขนาดคูณ $1.5$ (1.45 TV); Shift ไม่เท่า $t_0=1$ vs $2$ (1.46 TV)
- **Linear (Ex 1.47–1.48):** $x_3 = 2x_1 \pm x_2 \implies y_3 = 2y_1 \pm y_2$ (Linear)

![[Ch1_S194.png|300]] ![[Ch1_S195.png|300]] ![[Ch1_S196.png|300]] ![[Ch1_S197.png|300]]
![[Ch1_S199.png|300]] ![[Ch1_S200.png|300]] ![[Ch1_S202.png|300]] ![[Ch1_S203.png|300]]

### ระบบ Linear Time-Invariant (LTI) (Slides 204–213)
เมื่อรู้คู่ $(x_1, y_1)$ และเขียน $x_2(t) = \sum_k c_k x_1(t-t_k)$ ได้ จะคำนวณ Output ได้ทันที:
$$y_2(t) = \sum_k c_k y_1(t-t_k)$$
- **Ex 1.49 (CT LTI):** $x_2(t) = x_1(t) + 2x_1(t-1) - x_1(t-2) \implies y_2(t) = y_1(t) + 2y_1(t-1) - y_1(t-2)$
- **Ex 1.50 (DT LTI):** $x_1(n)=\{\underset{\uparrow}{1}, 2\}$, $x_2(n)=\{\underset{\uparrow}{2}, 3, -1, 2\}$, $y_1(n)=\{\underset{\uparrow}{2}, 1, 0, -1, -2\}$ → ตารางเทียบสัมประสิทธิ์ได้ $c_0=2, c_1=-1, c_2=1 \implies y_2(n) = \{\underset{\uparrow}{4}, 0, 1, -1, -3, 1, -2\}$ *(ดูตารางทีละหลักเต็มๆ ใน [[System Types#8. ระบบ LTI — Linear Time-Invariant (Slides 204–213)|System Types]])*

![[Ch1_S205.png|300]] ![[Ch1_S207.png|300]] ![[Ch1_S208.png|300]]
![[Ch1_S210.png|300]] ![[Ch1_S211.png|300]] ![[Ch1_S213.png|300]]

---

## 8 ตารางเชื่อมโยงภาพรวมบทที่ 1 และก้าวต่อไปในบทที่ 2

| ระบบตัวอย่างในบทที่ 1 | Memory? | Causal? | BIBO Stable? | Linear? | Time Invariant? | เป็น **LTI** หรือไม่? |
|---|---|---|---|---|---|---|
| $y(n) = \frac{1}{3}(x(n)+x(n-1)+x(n-2))$ | มี Memory | Causal | Stable | Linear | TI | **ใช่ (LTI)** |
| Accumulator: $y(n)=y(n-1)+x(n)$ | มี Memory | Causal | **Unstable** | Linear | TI | **ใช่ (LTI, แต่ไม่เสถียร)** *(แถม Invertible)* |
| $y(t) = Ax(t)+B\;(B\neq 0)$ | Memoryless | Causal | Stable | **Nonlinear** | TI | **ไม่ใช่** |
| AM: $y(t) = x(t)\cos(\omega_0 t)$ | Memoryless | Causal | Stable | Linear | **TV** | **ไม่ใช่** |
| $y(n) = x(2n)$ | มี Memory | **Noncausal** | Stable | Linear | **TV** | **ไม่ใช่** |
| $y(t) = x(t)+\sin(2\pi t)$ *(แบบฝึกหัด 5.1)* | Memoryless | Causal | Stable | **Nonlinear** | **TV** | **ไม่ใช่** |
| $y(n) = x^2(-n)$ *(แบบฝึกหัด 5.2)* | มี Memory | **Noncausal** | Stable | **Nonlinear** | **TV** | **ไม่ใช่** |

> [!tip] สะพานเชื่อมสู่บทที่ 2 และฝึกสอบ
> 1. **Sifting Property** ของ $\delta(t)$ ใน [[Basic Signals]] + สมบัติ **LTI** ใน [[System Types]] จะรวมร่างเป็น **Convolution Integral / Convolution Sum** ใน **บทที่ 2**
> 2. ไปทำโจทย์ท้ายบทและตรวจเฉลยลายมือทุกข้อ + แนวข้อสอบ 7 ข้อได้ที่ [[Exercises Ch1]]
