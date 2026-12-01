# 8位硬连线模型机设计与实现 | 8-Bit Hardwired Model Computer Design

本项目为《计算机组成原理》课程大作业（湖南大学），围绕**硬连线控制（Hardwired Control）**与**模块化层次化设计**，在 **Quartus II** 平台上完成了 8 位简易模型机的架构搭建、功能/时序仿真与 **Altera Cyclone II (EP2C5T144C8)** FPGA 硬件验证，并附完整实验设计报告。

This repository presents the final course project for **Computer Organization (Hunan University)**, focusing on a **hardwired-control** 8-bit model computer designed modularly in **Quartus II** and verified through functional/timing simulation and hardware testing on an **Altera Cyclone II (EP2C5T144C8)** FPGA, accompanied by the full design report.

---

## 核心架构 | System Architecture

* **存储部件 | Memory:** 程序计数器（`PC`）与随机存取存储器（`RAM` / `LPM_RAM_IO` 初始化文件 `ram0.mif`）
* **数据通路 | Datapath:** 通用寄存器组（`reg_group`: `R0`–`R3`）、算术单元（`au`）、状态寄存器（`psw` 标志位 `GF`）及 `2-1` / `3-1` 多路复用器（`mux2_1`、`mux3_1`）
* **控制部件 | Control Unit:** 节拍状态机（`sm`）、指令寄存器（`ir`）、指令译码器（`ins_decode`）与控制信号生成逻辑（`con_signal`）
* **输入输出 | I/O Interface:** 通过三态门连接外部输入与输出总线，支持 12 条核心指令执行与 `HALT` 停机控制[cite: 11, 14, 15, 16, 17, 18, 20, 22, 23, 24]

---

## 性能指标 | Performance Highlights

* **目标器件 | Target Device:** Altera Cyclone II `EP2C5T144C8`
* **逻辑资源 | Logic Utilization:** 158 / 4,608 Logic Elements (`3%`)
* **时钟性能 | Timing Performance:** 最高时钟频率 `45.60 MHz`（最短时钟周期 `21.930 ns`，时序满足约束）[cite: 11]

---

## 仓库文件 | Repository Contents

* **设计报告 | Design Report:** `模型机设计报告-L2023010-ALBARATY THEYAZEN EMAD ABDO.pdf`（含总体架构、各模块接口与实现、仿真与下板测试程序及结果分析）
* **工程源码与文件 | Project Archive:** `基础版-ALBARATY THEYAZEN EMAD ABDO-L2023010.zip`（含 `my_small_computer` Quartus 工程文件、符号块 `.bsf`、顶层电路 `.bdf`、内存镜像 `ram0.mif` 及波形仿真文件 `.vwf`）[cite: 5, 6, 9, 11, 20]
