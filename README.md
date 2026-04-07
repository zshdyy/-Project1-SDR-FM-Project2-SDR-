# 基于 LabVIEW 的通信原理虚拟仪器系统 (LabVIEW-based Communication Systems)

![Tool](https://img.shields.io/badge/Tools-LabVIEW-orange.svg)
![Course](https://img.shields.io/badge/Course-Communication%20Principles-blue.svg)
![Topic](https://img.shields.io/badge/Topic-SDR%20%26%20Simulation-success.svg)

## 📌 项目概览
本项目利用 **LabVIEW** 图形化开发平台，设计并实现了一套完整的通信原理实验仿真系统。项目突破了传统纯代码仿真的局限，通过构建 **虚拟仪器（Virtual Instruments, VIs）**，实现了信号波形的实时观测、系统参数的动态调节以及通信链路的端到端仿真。

---

## 📂 Project 1: 基带传输与信号分析 (LabVIEW VI)

### 核心实现
* **图形化建模**: 完全采用 LabVIEW 框图程序（Block Diagram）构建通信链路。
* **实时频谱分析**: 利用 LabVIEW 内置的信号处理库，实现了信号在时域和频域的同步展示。
* **参数化交互**: 通过前面板（Front Panel）旋钮与控制量，实时调整信道噪声与滤波器参数，观察眼图（Eye Diagram）的变化。

### 包含文件
* `Project1(1).pdf`: 记录了 LabVIEW 程序架构、前面板设计以及实验数据的详细报告。
* **关键截图**: 记录了系统运行时的波形和星座图。

---

## 📂 Project 2: 数字调制解调系统设计

### 核心实现
* **完成成员**: 张洪源完成。
* **复杂体制实现**: 在 LabVIEW 环境下实现了更高级的线路编码（如 HDB3）或调制方案。
* **误码率分析模块**: 编写了专门的对比逻辑，实时计算并展示在不同信噪比下的误码表现。
* **层次化设计**: 采用 SubVI（子 VI）的设计思路，将信源编码、调制、信道模拟、解调等功能模块化，提高了系统的可维护性。

### 包含文件
* pro2docx.docx`: 详述了利用 LabVIEW 进行系统搭建、调试及性能优化的协作报告。

---

## 🛠️ 开发环境与技术栈
* **核心平台**: **LabVIEW 2020** (National Instruments)
* **专用模块**: Modulation Toolkit / NI-DAQmx (如有涉及硬件交互)
* **核心技术**: 状态机架构、多线程数据处理、子 VI 调用。

## 📸 LabVIEW 前面板展示
*(下面展示了项目在 LabVIEW 中运行时的图形化界面与仿真波形)*

![LabVIEW 仿真截图 1](Project1/image_4f36cd.png)
![LabVIEW 仿真截图 2](Project2/image_4f3a30.png)
![前面板 UI 细节](Project2/image_4f3a4e.png)
