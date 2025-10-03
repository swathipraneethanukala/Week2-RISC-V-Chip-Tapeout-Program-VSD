# BabySoC Fundamentals & Functional Modelling  

## 📌 Understanding System-on-Chip (SoC)  
A **System-on-a-Chip (SoC)** is an integrated circuit that brings together the essential parts of a computer system into a single silicon chip. Instead of relying on multiple discrete components, SoCs combine processing, memory, communication, and special-purpose blocks in a compact, efficient design.  

### 🔑 Key Components of an SoC
- **CPU (Central Processing Unit):** Executes instructions, manages data flow, and performs arithmetic/logic operations.  
- **Memory:**  
  - **RAM:** Temporary storage for active tasks and data.  
  - **ROM/Flash:** Permanent storage for instructions and system data.  
- **Peripherals / I/O Ports:** Enable communication with external devices (USB, cameras, sensors, displays).  
- **Interconnects:** Data highways connecting CPU, memory, and peripherals.  
- **Specialized Blocks:** Such as GPUs, DSPs, PLLs, or wireless modules, depending on the SoC’s purpose.  

### ✅ Why SoCs Matter
- **Compact & Portable** – Ideal for small devices like smartphones and IoT gadgets.  
- **Energy Efficient** – Optimized for low power consumption.  
- **High Performance** – Fast data transfer between tightly packed components.  
- **Cost Effective** – Single-chip integration reduces manufacturing cost.  
- **Reliable** – Fewer external components mean fewer points of failure.  

---

## 🚀 BabySoC as a Learning Model  
**BabySoC** is a simplified open-source SoC built on the **RVMYTH RISC-V CPU core**, designed for educational use. It demonstrates how digital and analog blocks can be integrated into a single chip.  

### 🧩 BabySoC Components
- **RVMYTH (RISC-V CPU):** Lightweight CPU core handling data processing and instruction execution.  
- **PLL (Phase-Locked Loop):** Provides stable and synchronized clock signals for all modules.  
- **10-bit DAC (Digital-to-Analog Converter):** Converts digital signals from the CPU into analog outputs (e.g., audio or video).  

By combining these, BabySoC showcases both **digital control** and **digital-to-analog interfacing**—key concepts in real-world SoC design.  

---

## 🛠️ Role of Functional Modelling  
Before moving to **RTL (Register Transfer Level)** and **physical chip design**, SoC development begins with **functional modelling**.  

### Why Functional Modelling?
- Validates system **behavior** at an early stage.  
- Tests **data flow** between components (e.g., CPU → DAC).  
- Identifies and corrects logical errors before hardware implementation.  

For BabySoC, functional modelling uses:  
- **Icarus Verilog** → to simulate the design.  
- **GTKWave** → to analyze waveforms and verify correct operation.  

---

## 📖 Summary  
The **BabySoC** project offers a hands-on way to understand **SoC fundamentals**. With its compact design (RVMYTH CPU + PLL + DAC), it demonstrates how processors, timing units, and analog converters interact in an SoC. Functional modelling provides the first step toward a complete hardware design flow, bridging theory with practice in chip design and embedded systems.  

