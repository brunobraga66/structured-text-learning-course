<div align="center">

<img src="./assets/readme-header.svg" alt="Structured Text Learning Course — Developer Learning Series, Volume 09; 100 exercises, 13 modules, 10 full projects, 103 PDF pages" width="1080">

[**Practice workbook (PDF)**](./Structured_Text_Practice_Workbook.pdf) &nbsp;·&nbsp; [Course roadmap](#02--course-roadmap) &nbsp;·&nbsp; [Getting started](#03--getting-started) &nbsp;·&nbsp; [Exercise index](#06--exercise-index) &nbsp;·&nbsp; [Resources](./resources/)

</div>

---

## 01 / Overview

Explore IEC 61131-3 Structured Text through simulated counters, function blocks, state machines, diagnostics and data integration. All tasks are offline, not safety logic or production control.

This repository is part of my personal learning portfolio. The aim is to build, test and refine independent solutions, using fictional engineering examples rather than production systems.

| Study format | Environment | Workbook |
| :--- | :--- | :--- |
| Self-paced · English | IEC 61131-3 | [103-page PDF](./Structured_Text_Practice_Workbook.pdf) |

### Practice workbook

The offline edition contains all 100 exercises, a clickable module index, hints and expected results where provided, space for notes and test evidence, and a resource guide.

**[Open the workbook](./Structured_Text_Practice_Workbook.pdf)** · [Download PDF](https://github.com/brunobraga66/structured-text-learning-course/raw/main/Structured_Text_Practice_Workbook.pdf) · [Download course ZIP](https://github.com/brunobraga66/structured-text-learning-course/archive/refs/heads/main.zip)

## 02 / Course roadmap

| No. | Module | Exercises | Stage |
| :---: | :--- | :---: | :--- |
| 01 | [Fundamentals](./exercises/01_Fundamentals/) | 01–06 | Foundation |
| 02 | [Conditions](./exercises/02_Conditions/) | 07–11 | Foundation |
| 03 | [Loops](./exercises/03_Loops/) | 12–16 | Foundation |
| 04 | [Functions](./exercises/04_Functions/) | 17–21 | Core practice |
| 05 | [Function Blocks](./exercises/05_Function_Blocks/) | 22–26 | Core practice |
| 06 | [State Machines](./exercises/06_State_Machines/) | 27–31 | Core practice |
| 07 | [Data and Diagnostics](./exercises/07_Data_and_Diagnostics/) | 32–36 | Core practice |
| 08 | [Simulation and Testing](./exercises/08_Simulation_and_Testing/) | 37–40 | Core practice |
| 09 | [Projects](./exercises/09_Projects/) | 41–44 | Core practice |
| 10 | [Advanced Simulation](./exercises/10_Advanced_Simulation/) | 45–60 | Advanced practice |
| 11 | [Testing and Diagnostics](./exercises/11_Testing_and_Diagnostics/) | 61–75 | Advanced practice |
| 12 | [Data and Integration Models](./exercises/12_Data_and_Integration_Models/) | 76–90 | Advanced practice |
| 13 | [Full Projects](./exercises/13_Full_Projects/) | 91–100 | Capstone |

## 03 / Getting started

```bash
git clone https://github.com/brunobraga66/structured-text-learning-course.git
cd structured-text-learning-course
```

Use an IEC 61131-3 Structured Text simulator; declarations and project setup depend on the chosen environment.

## 04 / Study workflow

| Step | Practice |
| :---: | :--- |
| 01 | Read the task in `exercises/` and identify the expected result. |
| 02 | Write an independent implementation in the matching `solutions/` file. |
| 03 | Use `resources/` where the exercise specifies an input. |
| 04 | Test normal, boundary and invalid cases; record the results. |
| 05 | Refactor for clarity and commit the improvement. |

```text
structured-text-learning-course/
├── assets/       # README visual identity
├── exercises/    # Original task statements and hints
├── solutions/    # Independent implementations and working copies
├── resources/    # Fictional datasets and practice assets
├── Structured_Text_Practice_Workbook.pdf
└── README.md
```

[Browse solutions](./solutions/) · [Resource guide](./resources/README.md)

## 05 / Full projects

Exercises 91–100 combine multiple skills into larger practical deliverables with acceptance criteria. Selected projects:

| No. | Project |
| :---: | :--- |
| 91 | [Production simulator](./exercises/13_Full_Projects/ex91.st) |
| 94 | [Recipe manager](./exercises/13_Full_Projects/ex94.st) |
| 100 | [Automation simulation toolkit](./exercises/13_Full_Projects/ex100.st) |

[Browse all ten full projects](./exercises/13_Full_Projects/)

## 06 / Exercise index

Expand a module to browse every exercise. The original task files remain the reference.

<details>
<summary><strong>01 / Fundamentals</strong> · 6 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 01 | [Boolean](./exercises/01_Fundamentals/ex01.st) |
| 02 | [Integer](./exercises/01_Fundamentals/ex02.st) |
| 03 | [Real](./exercises/01_Fundamentals/ex03.st) |
| 04 | [Time](./exercises/01_Fundamentals/ex04.st) |
| 05 | [Constant](./exercises/01_Fundamentals/ex05.st) |
| 06 | [Assignment](./exercises/01_Fundamentals/ex06.st) |

</details>

<details>
<summary><strong>02 / Conditions</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 07 | [Permission](./exercises/02_Conditions/ex07.st) |
| 08 | [IF](./exercises/02_Conditions/ex08.st) |
| 09 | [ELSIF](./exercises/02_Conditions/ex09.st) |
| 10 | [CASE](./exercises/02_Conditions/ex10.st) |
| 11 | [Tolerance](./exercises/02_Conditions/ex11.st) |

</details>

<details>
<summary><strong>03 / Loops</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 12 | [FOR](./exercises/03_Loops/ex12.st) |
| 13 | [WHILE](./exercises/03_Loops/ex13.st) |
| 14 | [REPEAT](./exercises/03_Loops/ex14.st) |
| 15 | [Array sum](./exercises/03_Loops/ex15.st) |
| 16 | [Min max](./exercises/03_Loops/ex16.st) |

</details>

<details>
<summary><strong>04 / Functions</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 17 | [Distance](./exercises/04_Functions/ex17.st) |
| 18 | [Capacity](./exercises/04_Functions/ex18.st) |
| 19 | [Tolerance function](./exercises/04_Functions/ex19.st) |
| 20 | [Clamp](./exercises/04_Functions/ex20.st) |
| 21 | [Test](./exercises/04_Functions/ex21.st) |

</details>

<details>
<summary><strong>05 / Function Blocks</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 22 | [Counter](./exercises/05_Function_Blocks/ex22.st) |
| 23 | [Reset](./exercises/05_Function_Blocks/ex23.st) |
| 24 | [TON](./exercises/05_Function_Blocks/ex24.st) |
| 25 | [TOF](./exercises/05_Function_Blocks/ex25.st) |
| 26 | [R_TRIG](./exercises/05_Function_Blocks/ex26.st) |

</details>

<details>
<summary><strong>06 / State Machines</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 27 | [Enum](./exercises/06_State_Machines/ex27.st) |
| 28 | [Transition](./exercises/06_State_Machines/ex28.st) |
| 29 | [Stop](./exercises/06_State_Machines/ex29.st) |
| 30 | [Latch](./exercises/06_State_Machines/ex30.st) |
| 31 | [Timeout](./exercises/06_State_Machines/ex31.st) |

</details>

<details>
<summary><strong>07 / Data and Diagnostics</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 32 | [Struct](./exercises/07_Data_and_Diagnostics/ex32.st) |
| 33 | [Records](./exercises/07_Data_and_Diagnostics/ex33.st) |
| 34 | [Alarm flags](./exercises/07_Data_and_Diagnostics/ex34.st) |
| 35 | [Counters](./exercises/07_Data_and_Diagnostics/ex35.st) |
| 36 | [Summary](./exercises/07_Data_and_Diagnostics/ex36.st) |

</details>

<details>
<summary><strong>08 / Simulation and Testing</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 37 | [Scan model](./exercises/08_Simulation_and_Testing/ex37.st) |
| 38 | [Boundary](./exercises/08_Simulation_and_Testing/ex38.st) |
| 39 | [Timer test](./exercises/08_Simulation_and_Testing/ex39.st) |
| 40 | [Fault test](./exercises/08_Simulation_and_Testing/ex40.st) |

</details>

<details>
<summary><strong>09 / Projects</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 41 | [Production counter](./exercises/09_Projects/ex41.st) |
| 42 | [Machine model](./exercises/09_Projects/ex42.st) |
| 43 | [Alarm monitor](./exercises/09_Projects/ex43.st) |
| 44 | [Dashboard model](./exercises/09_Projects/ex44.st) |

</details>

<details>
<summary><strong>10 / Advanced Simulation</strong> · 16 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 45 | [Pulse stretching](./exercises/10_Advanced_Simulation/ex45.st) |
| 46 | [Falling edge](./exercises/10_Advanced_Simulation/ex46.st) |
| 47 | [Debounce](./exercises/10_Advanced_Simulation/ex47.st) |
| 48 | [Watchdog model](./exercises/10_Advanced_Simulation/ex48.st) |
| 49 | [Hysteresis](./exercises/10_Advanced_Simulation/ex49.st) |
| 50 | [Scaling](./exercises/10_Advanced_Simulation/ex50.st) |
| 51 | [Clamp output](./exercises/10_Advanced_Simulation/ex51.st) |
| 52 | [Moving average](./exercises/10_Advanced_Simulation/ex52.st) |
| 53 | [Min max](./exercises/10_Advanced_Simulation/ex53.st) |
| 54 | [Batch count](./exercises/10_Advanced_Simulation/ex54.st) |
| 55 | [Shift rollover](./exercises/10_Advanced_Simulation/ex55.st) |
| 56 | [Sequence number](./exercises/10_Advanced_Simulation/ex56.st) |
| 57 | [Status word](./exercises/10_Advanced_Simulation/ex57.st) |
| 58 | [Alarm acknowledgement](./exercises/10_Advanced_Simulation/ex58.st) |
| 59 | [Function composition](./exercises/10_Advanced_Simulation/ex59.st) |
| 60 | [Event history](./exercises/10_Advanced_Simulation/ex60.st) |

</details>

<details>
<summary><strong>11 / Testing and Diagnostics</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 61 | [Scan order](./exercises/11_Testing_and_Diagnostics/ex61.st) |
| 62 | [Boundary tests](./exercises/11_Testing_and_Diagnostics/ex62.st) |
| 63 | [Timer reset](./exercises/11_Testing_and_Diagnostics/ex63.st) |
| 64 | [Timer restart](./exercises/11_Testing_and_Diagnostics/ex64.st) |
| 65 | [Counter overflow](./exercises/11_Testing_and_Diagnostics/ex65.st) |
| 66 | [Invalid config](./exercises/11_Testing_and_Diagnostics/ex66.st) |
| 67 | [Array bounds](./exercises/11_Testing_and_Diagnostics/ex67.st) |
| 68 | [State transition tests](./exercises/11_Testing_and_Diagnostics/ex68.st) |
| 69 | [Priority](./exercises/11_Testing_and_Diagnostics/ex69.st) |
| 70 | [Fault latch test](./exercises/11_Testing_and_Diagnostics/ex70.st) |
| 71 | [Reset edge](./exercises/11_Testing_and_Diagnostics/ex71.st) |
| 72 | [Diagnostic flags](./exercises/11_Testing_and_Diagnostics/ex72.st) |
| 73 | [Regression](./exercises/11_Testing_and_Diagnostics/ex73.st) |
| 74 | [Trace export](./exercises/11_Testing_and_Diagnostics/ex74.st) |
| 75 | [Test plan](./exercises/11_Testing_and_Diagnostics/ex75.st) |

</details>

<details>
<summary><strong>12 / Data and Integration Models</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 76 | [Scan input fixture](./exercises/12_Data_and_Integration_Models/ex76.st) |
| 77 | [Quality fixture](./exercises/12_Data_and_Integration_Models/ex77.st) |
| 78 | [Machine fixture](./exercises/12_Data_and_Integration_Models/ex78.st) |
| 79 | [Production fixture](./exercises/12_Data_and_Integration_Models/ex79.st) |
| 80 | [Good parts](./exercises/12_Data_and_Integration_Models/ex80.st) |
| 81 | [Alarm fixture](./exercises/12_Data_and_Integration_Models/ex81.st) |
| 82 | [Status table](./exercises/12_Data_and_Integration_Models/ex82.st) |
| 83 | [State model](./exercises/12_Data_and_Integration_Models/ex83.st) |
| 84 | [Recipe table](./exercises/12_Data_and_Integration_Models/ex84.st) |
| 85 | [Recipe selection](./exercises/12_Data_and_Integration_Models/ex85.st) |
| 86 | [Offset validation](./exercises/12_Data_and_Integration_Models/ex86.st) |
| 87 | [Runtime counters](./exercises/12_Data_and_Integration_Models/ex87.st) |
| 88 | [Report structure](./exercises/12_Data_and_Integration_Models/ex88.st) |
| 89 | [Data consistency](./exercises/12_Data_and_Integration_Models/ex89.st) |
| 90 | [Offline integration](./exercises/12_Data_and_Integration_Models/ex90.st) |

</details>

<details>
<summary><strong>13 / Full Projects</strong> · 10 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 91 | [Production simulator](./exercises/13_Full_Projects/ex91.st) |
| 92 | [Machine state simulator](./exercises/13_Full_Projects/ex92.st) |
| 93 | [Alarm monitor](./exercises/13_Full_Projects/ex93.st) |
| 94 | [Recipe manager](./exercises/13_Full_Projects/ex94.st) |
| 95 | [Quality monitor](./exercises/13_Full_Projects/ex95.st) |
| 96 | [Batch tracking](./exercises/13_Full_Projects/ex96.st) |
| 97 | [Diagnostics library](./exercises/13_Full_Projects/ex97.st) |
| 98 | [Event recorder](./exercises/13_Full_Projects/ex98.st) |
| 99 | [Shift dashboard model](./exercises/13_Full_Projects/ex99.st) |
| 100 | [Automation simulation toolkit](./exercises/13_Full_Projects/ex100.st) |

</details>

## 07 / Developer Learning Series

Independent software development courses in my learning portfolio. Volume numbers follow the published workbooks.

| Vol. | Course | Environment |
| :---: | :--- | :--- |
| 01 | [Python](https://github.com/brunobraga66/python-learning-course) | Python 3 |
| 02 | [C#](https://github.com/brunobraga66/csharp-learning-course) | .NET 10 |
| 06 | [SQL](https://github.com/brunobraga66/sql-learning-course) | PostgreSQL 15+ |
| 08 | [Algorithms & Data Structures](https://github.com/brunobraga66/algorithms-and-data-structures-learning-course) | Python 3 |
| 09 | **Structured Text** · Current course | IEC 61131-3 |
| 10 | [Linux & Bash](https://github.com/brunobraga66/linux-bash-learning-course) | Bash / Linux |
| 11 | [Docker](https://github.com/brunobraga66/docker-learning-course) | Docker / Compose |
| 12 | [Git & GitHub](https://github.com/brunobraga66/git-learning-course) | Git |

---

<div align="center">

**Learn. Build. Test. Improve.**

Personal learning portfolio · [@brunobraga66](https://github.com/brunobraga66)

</div>
