<div align="center">

# 🏭 Structured Text Learning Course

**From fundamentals to practical engineering projects.**

![Exercises](https://img.shields.io/badge/Exercises-100-B45309?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-13-475569?style=for-the-badge)

[📘 Workbook](./Structured_Text_Practice_Workbook.pdf) · [🗺️ Roadmap](#-course-roadmap) · [📂 Exercises](#-exercise-index)

</div>

## 👋 Why I built this

I want to become a better programmer through hands-on practice, connecting Structured Text to practical engineering and industrial automation. All examples use fictional data. Use an offline PLC simulator only. These exercises are not safety logic or production equipment control.

## 📘 Practice workbook

[**Download the modern 100-exercise PDF workbook**](./Structured_Text_Practice_Workbook.pdf) — 103 A4 pages in English, with a clickable module index, one exercise per page, hints and expected results where provided, space for tests and notes, 10 Full Projects, and a resource guide. Download the [repository ZIP](https://github.com/brunobraga66/structured-text-learning-course/archive/refs/heads/main.zip) to study offline with the supplied sample inputs.

## 🗺️ Course roadmap

| Module | Exercises |
| :--- | :---: |
| [Fundamentals](./exercises/01_Fundamentals/) | 01–06 |
| [Conditions](./exercises/02_Conditions/) | 07–11 |
| [Loops](./exercises/03_Loops/) | 12–16 |
| [Functions](./exercises/04_Functions/) | 17–21 |
| [Function Blocks](./exercises/05_Function_Blocks/) | 22–26 |
| [State Machines](./exercises/06_State_Machines/) | 27–31 |
| [Data and Diagnostics](./exercises/07_Data_and_Diagnostics/) | 32–36 |
| [Simulation and Testing](./exercises/08_Simulation_and_Testing/) | 37–40 |
| [Projects](./exercises/09_Projects/) | 41–44 |
| [Advanced Simulation](./exercises/10_Advanced_Simulation/) | 45–60 |
| [Testing and Diagnostics](./exercises/11_Testing_and_Diagnostics/) | 61–75 |
| [Data and Integration Models](./exercises/12_Data_and_Integration_Models/) | 76–90 |
| [Full Projects](./exercises/13_Full_Projects/) | 91–100 |

## 💻 Getting started

Use an IEC 61131-3 Structured Text simulator; declarations and project setup depend on the chosen environment.

## 📁 Repository structure

- `exercises/` — original statements and hints.
- `solutions/` — working copies for independent implementations.

## 📂 Exercise index

<details>
<summary>01 · Fundamentals</summary>

- [01 — Boolean](./exercises/01_Fundamentals/ex01.st)
- [02 — Integer](./exercises/01_Fundamentals/ex02.st)
- [03 — Real](./exercises/01_Fundamentals/ex03.st)
- [04 — Time](./exercises/01_Fundamentals/ex04.st)
- [05 — Constant](./exercises/01_Fundamentals/ex05.st)
- [06 — Assignment](./exercises/01_Fundamentals/ex06.st)

</details>

<details>
<summary>02 · Conditions</summary>

- [07 — Permission](./exercises/02_Conditions/ex07.st)
- [08 — IF](./exercises/02_Conditions/ex08.st)
- [09 — ELSIF](./exercises/02_Conditions/ex09.st)
- [10 — CASE](./exercises/02_Conditions/ex10.st)
- [11 — Tolerance](./exercises/02_Conditions/ex11.st)

</details>

<details>
<summary>03 · Loops</summary>

- [12 — FOR](./exercises/03_Loops/ex12.st)
- [13 — WHILE](./exercises/03_Loops/ex13.st)
- [14 — REPEAT](./exercises/03_Loops/ex14.st)
- [15 — Array sum](./exercises/03_Loops/ex15.st)
- [16 — Min max](./exercises/03_Loops/ex16.st)

</details>

<details>
<summary>04 · Functions</summary>

- [17 — Distance](./exercises/04_Functions/ex17.st)
- [18 — Capacity](./exercises/04_Functions/ex18.st)
- [19 — Tolerance function](./exercises/04_Functions/ex19.st)
- [20 — Clamp](./exercises/04_Functions/ex20.st)
- [21 — Test](./exercises/04_Functions/ex21.st)

</details>

<details>
<summary>05 · Function Blocks</summary>

- [22 — Counter](./exercises/05_Function_Blocks/ex22.st)
- [23 — Reset](./exercises/05_Function_Blocks/ex23.st)
- [24 — TON](./exercises/05_Function_Blocks/ex24.st)
- [25 — TOF](./exercises/05_Function_Blocks/ex25.st)
- [26 — R_TRIG](./exercises/05_Function_Blocks/ex26.st)

</details>

<details>
<summary>06 · State Machines</summary>

- [27 — Enum](./exercises/06_State_Machines/ex27.st)
- [28 — Transition](./exercises/06_State_Machines/ex28.st)
- [29 — Stop](./exercises/06_State_Machines/ex29.st)
- [30 — Latch](./exercises/06_State_Machines/ex30.st)
- [31 — Timeout](./exercises/06_State_Machines/ex31.st)

</details>

<details>
<summary>07 · Data and Diagnostics</summary>

- [32 — Struct](./exercises/07_Data_and_Diagnostics/ex32.st)
- [33 — Records](./exercises/07_Data_and_Diagnostics/ex33.st)
- [34 — Alarm flags](./exercises/07_Data_and_Diagnostics/ex34.st)
- [35 — Counters](./exercises/07_Data_and_Diagnostics/ex35.st)
- [36 — Summary](./exercises/07_Data_and_Diagnostics/ex36.st)

</details>

<details>
<summary>08 · Simulation and Testing</summary>

- [37 — Scan model](./exercises/08_Simulation_and_Testing/ex37.st)
- [38 — Boundary](./exercises/08_Simulation_and_Testing/ex38.st)
- [39 — Timer test](./exercises/08_Simulation_and_Testing/ex39.st)
- [40 — Fault test](./exercises/08_Simulation_and_Testing/ex40.st)

</details>

<details>
<summary>09 · Projects</summary>

- [41 — Production counter](./exercises/09_Projects/ex41.st)
- [42 — Machine model](./exercises/09_Projects/ex42.st)
- [43 — Alarm monitor](./exercises/09_Projects/ex43.st)
- [44 — Dashboard model](./exercises/09_Projects/ex44.st)

</details>

<details>
<summary>10 · Advanced Simulation</summary>

- [45 — Pulse stretching](./exercises/10_Advanced_Simulation/ex45.st)
- [46 — Falling edge](./exercises/10_Advanced_Simulation/ex46.st)
- [47 — Debounce](./exercises/10_Advanced_Simulation/ex47.st)
- [48 — Watchdog model](./exercises/10_Advanced_Simulation/ex48.st)
- [49 — Hysteresis](./exercises/10_Advanced_Simulation/ex49.st)
- [50 — Scaling](./exercises/10_Advanced_Simulation/ex50.st)
- [51 — Clamp output](./exercises/10_Advanced_Simulation/ex51.st)
- [52 — Moving average](./exercises/10_Advanced_Simulation/ex52.st)
- [53 — Min max](./exercises/10_Advanced_Simulation/ex53.st)
- [54 — Batch count](./exercises/10_Advanced_Simulation/ex54.st)
- [55 — Shift rollover](./exercises/10_Advanced_Simulation/ex55.st)
- [56 — Sequence number](./exercises/10_Advanced_Simulation/ex56.st)
- [57 — Status word](./exercises/10_Advanced_Simulation/ex57.st)
- [58 — Alarm acknowledgement](./exercises/10_Advanced_Simulation/ex58.st)
- [59 — Function composition](./exercises/10_Advanced_Simulation/ex59.st)
- [60 — Event history](./exercises/10_Advanced_Simulation/ex60.st)

</details>

<details>
<summary>11 · Testing and Diagnostics</summary>

- [61 — Scan order](./exercises/11_Testing_and_Diagnostics/ex61.st)
- [62 — Boundary tests](./exercises/11_Testing_and_Diagnostics/ex62.st)
- [63 — Timer reset](./exercises/11_Testing_and_Diagnostics/ex63.st)
- [64 — Timer restart](./exercises/11_Testing_and_Diagnostics/ex64.st)
- [65 — Counter overflow](./exercises/11_Testing_and_Diagnostics/ex65.st)
- [66 — Invalid config](./exercises/11_Testing_and_Diagnostics/ex66.st)
- [67 — Array bounds](./exercises/11_Testing_and_Diagnostics/ex67.st)
- [68 — State transition tests](./exercises/11_Testing_and_Diagnostics/ex68.st)
- [69 — Priority](./exercises/11_Testing_and_Diagnostics/ex69.st)
- [70 — Fault latch test](./exercises/11_Testing_and_Diagnostics/ex70.st)
- [71 — Reset edge](./exercises/11_Testing_and_Diagnostics/ex71.st)
- [72 — Diagnostic flags](./exercises/11_Testing_and_Diagnostics/ex72.st)
- [73 — Regression](./exercises/11_Testing_and_Diagnostics/ex73.st)
- [74 — Trace export](./exercises/11_Testing_and_Diagnostics/ex74.st)
- [75 — Test plan](./exercises/11_Testing_and_Diagnostics/ex75.st)

</details>

<details>
<summary>12 · Data and Integration Models</summary>

- [76 — Scan input fixture](./exercises/12_Data_and_Integration_Models/ex76.st)
- [77 — Quality fixture](./exercises/12_Data_and_Integration_Models/ex77.st)
- [78 — Machine fixture](./exercises/12_Data_and_Integration_Models/ex78.st)
- [79 — Production fixture](./exercises/12_Data_and_Integration_Models/ex79.st)
- [80 — Good parts](./exercises/12_Data_and_Integration_Models/ex80.st)
- [81 — Alarm fixture](./exercises/12_Data_and_Integration_Models/ex81.st)
- [82 — Status table](./exercises/12_Data_and_Integration_Models/ex82.st)
- [83 — State model](./exercises/12_Data_and_Integration_Models/ex83.st)
- [84 — Recipe table](./exercises/12_Data_and_Integration_Models/ex84.st)
- [85 — Recipe selection](./exercises/12_Data_and_Integration_Models/ex85.st)
- [86 — Offset validation](./exercises/12_Data_and_Integration_Models/ex86.st)
- [87 — Runtime counters](./exercises/12_Data_and_Integration_Models/ex87.st)
- [88 — Report structure](./exercises/12_Data_and_Integration_Models/ex88.st)
- [89 — Data consistency](./exercises/12_Data_and_Integration_Models/ex89.st)
- [90 — Offline integration](./exercises/12_Data_and_Integration_Models/ex90.st)

</details>

<details>
<summary>13 · Full Projects</summary>

- [91 — Production simulator](./exercises/13_Full_Projects/ex91.st)
- [92 — Machine state simulator](./exercises/13_Full_Projects/ex92.st)
- [93 — Alarm monitor](./exercises/13_Full_Projects/ex93.st)
- [94 — Recipe manager](./exercises/13_Full_Projects/ex94.st)
- [95 — Quality monitor](./exercises/13_Full_Projects/ex95.st)
- [96 — Batch tracking](./exercises/13_Full_Projects/ex96.st)
- [97 — Diagnostics library](./exercises/13_Full_Projects/ex97.st)
- [98 — Event recorder](./exercises/13_Full_Projects/ex98.st)
- [99 — Shift dashboard model](./exercises/13_Full_Projects/ex99.st)
- [100 — Automation simulation toolkit](./exercises/13_Full_Projects/ex100.st)

</details>

## 📦 Resources

[Sample input files](./resources/) are provided for file-based exercises. The final chapter (91–100) contains complete projects with deliverables and acceptance checks.

## 🌐 My learning series

- [🐍 Python](https://github.com/brunobraga66/python-learning-course)
- [💜 C#](https://github.com/brunobraga66/csharp-learning-course)
- [🦀 Rust](https://github.com/brunobraga66/rust-learning-course)
- [🗃️ SQL](https://github.com/brunobraga66/sql-learning-course)
- [🐘 PostgreSQL](https://github.com/brunobraga66/postgresql-learning-course)
- 🏭 Structured Text — **You are here**
- [🔌 C](https://github.com/brunobraga66/c-learning-course)
- [🧠 Algorithms & Data Structures](https://github.com/brunobraga66/algorithms-and-data-structures-learning-course)
- [⚙️ C++](https://github.com/brunobraga66/cpp-learning-course)
- [🐧 Linux & Bash](https://github.com/brunobraga66/linux-bash-learning-course)
- [🐳 Docker](https://github.com/brunobraga66/docker-learning-course)
- [🌿 Git & GitHub](https://github.com/brunobraga66/git-learning-course)

---

**Learn. Build. Test. Improve. Repeat.**
