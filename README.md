# L2SW Design Verification Report (LaTeX)

Formal Design Verification (DV) assignment report for the **8-Port SGMII Layer-2 Ethernet Switch (`L2SW8G`)** project (HCMUT — Chuyên Đề Thiết Kế Vi Mạch).

## Contents

- [`REPORT/main.pdf`](REPORT/main.pdf) — Compiled full 5-chapter report PDF (`182` pages).
- [`REPORT/main.tex`](REPORT/main.tex) — Root LaTeX document.
- [`REPORT/Main_content/`](REPORT/Main_content/) — Five chapter `.tex` source files:
  1. `1.Chuong1_SystemVerilog_Fundamentals.tex`
  2. `2.Chuong2_UVM_Fundamentals.tex`
  3. `3.Chuong3_L2SW_Testbench_Architecture.tex`
  4. `4.Chuong4_EndToEnd_DataFlow_Scoreboard.tex`
  5. `5.Chuong5_Testcase_Implementation_Analysis.tex`
- [`REPORT/Input_picture/`](REPORT/Input_picture/) — All report diagrams and waveform figures.

## Quick Compile

```bash
cd REPORT
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```
