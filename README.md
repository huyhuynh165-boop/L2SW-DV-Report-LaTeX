# L2SW Design Verification Report (LaTeX)

Formal Design Verification (DV) assignment report and presentation materials for the **8-Port SGMII Layer-2 Ethernet Switch (`L2SW8G`)** project (HCMUT × Marvell — Chuyên Đề Thiết Kế Vi Mạch).

## Group Members

| No. | Name | Student ID | Main Scope |
| :-: | :--- | :--------: | :--- |
| 1 | Huỳnh Nhựt Huy | `2311149` | UVM Fundamentals (Ch. 1), L2SW Environment & Testbench Architecture (Ch. 2) |
| 2 | Bùi Nguyễn Quang Thương | `2313401` | SystemVerilog Fundamentals (Ch. 1), `l2sw_x4ports_test` Design & Verification (Ch. 3) |

## Canva Presentation (Part 1 — `l2sw_x8ports_test`, 37 Slides)

- **Title:** `L2SW8G UVM Design Verification — Part 1 (l2sw_x8ports_test)` (`ID: DAHekWu29ns`)
- **View Link:** https://www.canva.com/d/WHk-dXmfWt0KFse
- **Edit Link:** https://www.canva.com/d/gTwhZEorPnAcojJ
- **Local Companion Files:**
  - [`PRESENTATION/Marvell Presentation Template.pptx`](PRESENTATION/Marvell%20Presentation%20Template.pptx)
  - [`PRESENTATION/Chapter3_Presentation_Script.md`](PRESENTATION/Chapter3_Presentation_Script.md)

## Report Contents

- [`REPORT/main.pdf`](REPORT/main.pdf) — Compiled report PDF (`62` pages, updated for `v3.0`).
- [`REPORT/main.tex`](REPORT/main.tex) — Root LaTeX document (dual HCMUT × Marvell cover page, Group Contribution Form, Table of Contents, Chapters 1–3).
- [`REPORT/Main_content/`](REPORT/Main_content/) — Active LaTeX source files:
  - `0.Group_Contribution_Form.tex` — Minimalist Group Contribution Form with member signatures.
  - `1.Chuong1_SV_UVM_Fundamentals.tex` — Chapter 1: SystemVerilog and UVM Fundamentals.
  - `3.Chuong3_L2SW_Testbench_Architecture.tex` — Chapter 2: L2SW Testbench Architecture (`l2sw_x8ports_test`, Stages 0–5, incl. 8-port static routing map `MINI_3_0D_X8PORTS_PORT_MAP.png`).
  - `5.Chuong5_Testcase_Implementation_Analysis.tex` — Chapter 3: Testcase Implementation and Verification Analysis (`l2sw_x4ports_test`).
- [`REPORT/Input_picture/`](REPORT/Input_picture/) — Report diagrams, logos, signatures, and waveform figures.

## Quick Compile

```bash
cd REPORT
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

## Version History

- **`v3.0`** — Updated Chapters 1–2 (merged SV/UVM overview, redrawn IEEE/Marvell diagrams, added 8-port static routing map `Ingress → L2SW8G Core → Egress` after Fig. 2.9, high-level prose & format cleanup), dual HCMUT × Marvell cover page, Group Contribution Form with signatures, synced `REPORT/main.pdf` (`62` pages), and added Canva Part 1 presentation links & script.
- **`v2.0`** — Updated Chapter 3 diagrams (dark/BW palette), LaTeX report, and Chapter 3 presentation slides.
- **`v1.0`** — Initial upload: L2SW DV LaTeX report, figures, and compiled PDF.
