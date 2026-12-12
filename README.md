# TDS Analysis Panel

Excited-state analysis for Gaussian TD-DFT jobs, in one click.

TDS Analysis Panel reads the `.fchk` and `.log` files of a Gaussian TD-DFT calculation, runs [Multiwfn](http://sobereva.com/multiwfn/) in the background for every excited state and writes the results into Excel and Word tables laid out like a Supporting Information file.

![TDS Analysis Panel](poster.png)

## What you get

| Output | Contents |
|---|---|
| Absorption table | λ (nm), excitation energy (eV), oscillator strength, H→L contributions |
| Hole–electron | D<sub>CT</sub>, S<sub>r</sub>, H index, t index, HDI, EDI for every state |
| IFCT | CT% and LE% for fragments you define |
| Cube files (optional) | CDD, hole and electron cubes |
| Heat maps (optional) | TDM maps over all atoms and over fragments |

## Download

Go to **[Releases](../../releases/latest)** and download `TDS_Analysis_Panel_v1.5.1.zip`.
It contains the program, the user guide (PDF) and a short readme.

## Requirements

- Windows 10 or 11 (64-bit)
- Multiwfn 3.8 for Windows, free from <http://sobereva.com/multiwfn/> (not included)
- Gaussian TD-DFT output: `td=(nstates=N)`, preferably with `iop(9/40=4)`, plus the `.fchk` made with `formchk`
- No Python and no internet connection needed. Your data stays on your PC.

## Quick start

1. Unzip and double-click `TDS_Analysis_Panel.exe`. If Windows shows *Windows protected your PC*, click **More info → Run anyway**.
2. Click **Browse…** at the top and select `Multiwfn.exe`.
3. Add your `.fchk` and `.log` files (same name for each molecule).
4. Optional: double-click a molecule to define fragments for CT% / LE%.
5. Press **RUN ANALYSIS**. Results are saved in a `TDS_results` folder.

The full manual is in `TDS_Analysis_Panel_User_Guide.pdf` inside the zip.

## Trial and license

- **Free trial:** 5 molecules, all features, no time limit. Exported tables carry a TRIAL notice.
- **License:** Student (1 PC) and Lab (up to 5 PCs), 6 months or lifetime.
- To buy, open **License / Activate** in the program, copy your Machine ID and send it to me with the payment receipt.

## Contact

**Ahmad Ilyas**
WhatsApp: +92 311 4452758 · Email: m.ahmad.ilyas.0@gmail.com · [LinkedIn](https://www.linkedin.com/in/m-ahmadilyas)

Please report problems with the log file from `TDS_results\multiwfn_logs`.

## Citing

The calculations are performed by Multiwfn. If you publish results, please cite:

- T. Lu, F. Chen, *J. Comput. Chem.* **33**, 580–592 (2012)
- T. Lu, *J. Chem. Phys.* **161**, 082503 (2024)

---

© 2026 Ahmad Ilyas. TDS Analysis Panel is proprietary software; the program may be shared in its original form for the free trial, but not modified or resold. Multiwfn is the work of Dr. Tian Lu and is not part of this package.
