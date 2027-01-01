# Linear Synchronous Motors for Needle-free Jet Injection

LaTeX source of the Ph.D. thesis by **Nick Ngoc Linh Do**, [Auckland Bioengineering Institute](https://www.auckland.ac.nz/en/abi.html), University of Auckland, November 2019.

Supervised by Dr Bryan Ruddy and co-supervised by Dr Andrew Taberner.

![Prototype handheld jet injector, shown without the drug ampoule](chap5/images/assemnly_without_ampoule.png)

*The prototype injector built in Chapter 5, shown without its drug ampoule.*

## Contents

- [Overview](#overview)
- [Key results](#key-results)
- [Thesis structure](#thesis-structure)
- [Building the PDF](#building-the-pdf)
- [Repository layout](#repository-layout)
- [Publications](#publications)
- [Citing this thesis](#citing-this-thesis)
- [Credits and licensing](#credits-and-licensing)

## Overview

Needle-free jet injection (NFJI) delivers liquid drugs through the skin as a narrow, high-speed jet of fluid. Driving the jet with an electric motor makes it controllable, but the voice coil motors used previously are too large and heavy for a practical handheld device at common injection volumes (1 mL).

This thesis investigates whether linear synchronous motors can do the same job with much less mass. It:

1. **Models** the motors using two approaches: semi-analytical harmonic modelling for the permanent magnet motor, and response surface modelling with artificial neural networks for all three motor types.
2. **Optimizes** each motor type against the same 1 mL injection requirements and compares them.
3. **Builds and tests** a handheld injector around the best performer, a permanent magnet linear synchronous motor.

## Key results

### Comparing the motor types

Each motor was optimized for the highest average jet speed in a 1 mL injection, under the same mass limits and with 1.5 kW of electrical power. These are model predictions from Chapter 4.

| Motor type | 325 g | 375 g | 425 g |
| --- | ---: | ---: | ---: |
| Permanent magnet linear synchronous motor (PMLSM) | **229 m/s** | **240 m/s** | **250 m/s** |
| Linear transverse flux motor (LTFM) | 170 m/s | 183 m/s | 197 m/s |
| Linear flux switching motor (LFSM) | 155 m/s | 164 m/s | 172 m/s |

For the PMLSM, the two modelling approaches gave almost identical optimization results.

### The prototype

The prototype was designed for the lowest motor mass that could reach a 200 m/s jet through a 200 µm nozzle.

| Quantity | Design | Measured |
| --- | ---: | ---: |
| Motor constant | 7.2 N/√W | 6.6 N/√W |
| Electrical power at the rated 250 N | 1.2 kW | 1.4 kW (from the measured motor constant) |

- **Size:** 322 g nominal motor mass and 80 mm stroke. The complete hand piece weighs 622 g.
- **Cogging force:** 4 N peak to peak, down from about 14 N, after shortening the back-iron from 79 mm to 71 mm.
- **Water jet test:** 134 m/s average jet velocity (from piston travel; 144 m/s from the force sensor) in a 0.1 s constant-voltage test at a nominal 1.4 kW, below the 200 m/s design target.
- **Porcine tissue tests:** about 85% of the expended volume was delivered into the tissue, averaged over three injections.
- **Known limitation:** speed control worked well, but closed-loop position control did not and is left as future work.

## Thesis structure

| Part | Topic | Source |
| --- | --- | --- |
| Chapter 1 | Introduction and motivation | [`chap1/introduction.tex`](chap1/introduction.tex) |
| Chapter 2 | Background: jet injection, linear motors, electromagnetic theory, modelling and optimization methods | [`chap2/background.tex`](chap2/background.tex) |
| Chapter 3 | PMLSM design with harmonic modelling | [`chap3/PMLSM_design_with_HM_techniques.tex`](chap3/PMLSM_design_with_HM_techniques.tex) |
| Chapter 4 | PMLSM, LFSM and LTFM design with response surface modelling | [`chap4/PMLSM_design_with_RSM_techniques.tex`](chap4/PMLSM_design_with_RSM_techniques.tex) |
| Chapter 5 | Prototype design, construction and validation | [`chap5/experimental_realization.tex`](chap5/experimental_realization.tex) |
| Chapter 6 | Conclusions, future work and thesis outputs | [`chap6/conclusions.tex`](chap6/conclusions.tex) |
| Appendix A | Design of a portable pulsed power system for NFJI | [`appA/appendix_a_main.tex`](appA/appendix_a_main.tex) |

## Building the PDF

The repository holds the source only, not a compiled PDF.

You need a TeX distribution with pdfLaTeX, BibTeX and `latexmk`. A full [TeX Live](https://www.tug.org/texlive/) or [MacTeX](https://www.tug.org/mactex/) install covers this. Run the build from the repository root, because figure paths are relative to it:

```bash
latexmk -pdf dissertation_main.tex
```

This writes `dissertation_main.pdf`. To clear the intermediate files and keep the PDF:

```bash
latexmk -c dissertation_main.tex
```

**On Overleaf:** upload the repository as a project, set `dissertation_main.tex` as the main document and choose the pdfLaTeX compiler.

**For single-sided printing:** change `\documentclass[twoside]{um}` to `\documentclass[oneside]{um}` in `dissertation_main.tex`. The default two-sided layout adds blank pages so that chapters open on the right.

## Repository layout

```text
.
├── dissertation_main.tex     Main file: title page details and chapter order
├── um.cls                    Document class: fonts, margins, headings, title page
├── references.bib            Bibliography used by the thesis
├── My collection old.bib     Earlier reference library export, not used by the build
├── frontmatter/              Abstract, acknowledgements, abbreviations
├── chap1/ … chap6/           One folder per chapter, with any figures alongside
│   ├── chap2/images/         Background figures
│   ├── chap3/images/         Harmonic modelling figures
│   ├── chap4/images/         PMLSM figures
│   ├── chap4/images2/        LFSM figures
│   ├── chap4/images3/        LTFM figures
│   ├── chap5/images/         Design, simulation and measurement figures
│   ├── chap5/images_concept/ Renders of the design concept
│   └── chap5/images_exp/     Tissue injection photographs
├── appA/                     Appendix A and its figures
├── images/                   University crest for the title page
└── LICENSES/                 GPL-3.0 text, covering um.cls only
```

## Publications

The thesis work was reported in five peer-reviewed papers, all by N. N. L. Do, A. J. Taberner and B. P. Ruddy:

1. "Design of a linear permanent magnet synchronous motor for needle-free jet injection," *IEEE Energy Conversion Congress and Exposition (ECCE)*, 2017. [doi:10.1109/ECCE.2017.8096806](https://doi.org/10.1109/ECCE.2017.8096806)
2. "Design of a Portable Pulsed Power System for Needle-free Jet Injection," *IEEE Energy Conversion Congress and Exposition (ECCE)*, 2018. [doi:10.1109/ECCE.2018.8557608](https://doi.org/10.1109/ECCE.2018.8557608)
3. "A Linear Permanent Magnet Synchronous Motor for Large Volume Needle-free Jet Injection," *IEEE Transactions on Industry Applications*, 2018. [doi:10.1109/TIA.2018.2880417](https://doi.org/10.1109/TIA.2018.2880417)
4. "Design of a Linear Permanent Magnet Transverse Flux Motor for Needle-free Jet Injection," *International Symposium on Linear Drives for Industry Applications (LDIA)*, 2019. [doi:10.1109/LDIA.2019.8770975](https://doi.org/10.1109/LDIA.2019.8770975)
5. "Application of Linear Permanent Magnet Flux-Switching Motors to Needle-free Jet Injection," *IEEE Energy Conversion Congress and Exposition (ECCE)*, 2019.

## Citing this thesis

```bibtex
@phdthesis{Do2019thesis,
  author = {Do, Nick Ngoc Linh},
  title  = {Linear Synchronous Motors for Needle-free Jet Injection},
  school = {University of Auckland},
  year   = {2019}
}
```

## Credits and licensing

The document class, `um.cls`, is adapted from the [University of Malta dissertation template](https://github.com/jp-um/university_of_malta_LaTeX_dissertation_template) by Dr Jean-Paul Ebejer and is licensed under [GPL-3.0](LICENSES/GPL-3.0.txt). That licence covers `um.cls` only.

No licence has been specified for the thesis text and figures. Please contact the author before reusing them. Some Chapter 2 figures come from other publications, as noted in their captions, and remain subject to their original rights.

The research was supported by the University of Auckland, the Auckland Bioengineering Institute and the MedTech Centre of Research Excellence, with computing resources from the New Zealand eScience Infrastructure (NeSI).
