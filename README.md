#  2-Bit ALU Design in Verilog

A simple and efficient **2-bit Arithmetic Logic Unit (ALU)** implemented in Verilog HDL.

---

## ✨ Features

* Supports 8 operations:

  * ➕ Addition
  * ➖ Subtraction
  * 🔗 AND
  * 🔀 OR
  * ⚡ XOR
  * 🚫 NAND
  * 🚫 NOR
  * 🔁 XNOR

---

## 🧠 Design Overview

* **Inputs:** 2-bit operands (`a`, `b`)
* **Selector:** 3-bit control signal (`sel`)
* **Output:** 3-bit result (`z`) to handle overflow

---

## ⚙️ Operation Table

| sel | Operation |
| --- | --------- |
| 000 | ADD       |
| 001 | SUB       |
| 010 | AND       |
| 011 | OR        |
| 100 | XOR       |
| 101 | NAND      |
| 110 | NOR       |
| 111 | XNOR      |

---

## 🧪 Simulation

* Testbench verifies all operations
* Includes multiple input combinations
* `$monitor` used for real-time output tracking

---

## 📸 Sample Output (Optional)

*Add your waveform screenshot here*

---

## 🚀 How to Run

```bash
# Compile
iverilog -o alu alu2bit.v alu2bit_tb.v

# Run
vvp alu
```

---

## 📁 Project Structure

```
src/   -> Design files  
tb/    -> Testbench  
docs/  -> Waveforms / images  
```

---



VINDYA G

---

## ⭐ If you like this project, give it a star!
