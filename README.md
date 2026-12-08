<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Resume ATS Score Checker — Java Swing Dual-Version ATS Keyword Evaluation Toolkit." width="100%">
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-Swing%20Toolkit-007BA7?style=flat-square&labelColor=050505&logo=openjdk&logoColor=F8FAFC">
  <img alt="Versions" src="https://img.shields.io/badge/Editions-2%20Java%20Scanners-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-javacode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A Java Swing resume evaluation toolkit featuring two ATS scanner iterations (`SampleATSScore` and `smapleatsscore`) alongside reference ATS notes.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-two-scanner-implementations">Two Scanner Implementations</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Evaluating how Applicant Tracking Systems parse resumes requires understanding both keyword matching mechanics and clean UI presentation.

This repository captures the evolution from an initial scanner layout to a refined high-visibility score interface:

**How do basic word matching and enhanced output sizing improve usability for job applicants?**

---

## ◆ The solution

Resume ATS Score Checker preserves two Swing implementations plus supporting ATS reference files on the `javacode` branch:

- `smapleatsscore.java`: Initial `700x500` `Simple Resume ATS Scanner` filtering short 1-character words (`length() > 1`)
- `SampleATSScore.java`: Upgraded `700x600` scanner with a dedicated 45%-height (`260px`) `26pt` bold score pane
- Side-by-side titled `JTextArea` panels for `Paste Resume Text` and `Job Description`
- Included reference documentation (`javapptsample1.pdf`, `typesofatsresumetext.docx`) explaining ATS formatting concepts

```text
Resume & Job Description Input
       ↓
Lowercase Normalization & Split
       ↓
Keyword Presence Scan
       ↓
Percentage Score Calculation
       ↓
Refined High-Visibility Score Readout
       ↺
```

Both Java classes and documentation files live on the `javacode` branch.

---

## ◆ How it works

<p align="center">
  <b>Open Scanner → Paste Resume → Paste JD → Scan Words → Review Score</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Initial Edition (`smapleatsscore`)**

Implements the core split-pane layout and token-length filter (`jdWords[i].length() > 1`).

</td>
<td width="33%" valign="top">

**Upgraded Edition (`SampleATSScore`)**

Expands the output panel to `45%` window height (`260px`) with `26pt` typography.

</td>
<td width="33%" valign="top">

**Reference Materials**

Includes `javapptsample1.pdf` and `typesofatsresumetext.docx` covering ATS resume structures.

</td>
</tr>
<tr>
<td valign="top">

**Rapid Iteration**

Supports instant `Clear` resets so users can test multiple resume drafts offline.

</td>
</tr>
</table>

---

## ◆ Two Scanner Implementations

Comparing the two implementations on `javacode` shows iterative UI refinement:

- `smapleatsscore.java` (`700x500`): Baseline Swing layout and keyword counting.
- `SampleATSScore.java` (`700x600`): Larger `resPane` (`700x260`) and `26pt` bold result display.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/scanner-v1-v2.svg" alt="Baseline & Upgraded Scanners" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/keyword-filter.svg" alt="Filtered Keyword Overlap" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Resume ATS Score Checker Workflow" width="100%">
</p>

Candidates can run either scanner edition offline and reference the included ATS documentation.

---

## ◆ Why Resume ATS Score Checker

Keeping both baseline and refined implementations shows how visual hierarchy—larger readable score panels and cleaner spacing—directly improves desktop UX.

**Two Java iterations. Supporting ATS docs. Zero cloud dependencies.**

---

## ◆ Product

### `SampleATSScore.java`

Enhanced `700x600` ATS scanner with `260px` high-contrast output pane.

### `smapleatsscore.java`

Baseline `700x500` Swing scanner with split input panes and keyword filter.

### Supporting Docs

`javapptsample1.pdf` and `typesofatsresumetext.docx` on the `javacode` branch.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Java (JDK) |
| Desktop UI | Java Swing (`JFrame`, `JTextArea`, `JScrollPane`) |
| Reference Files | `javapptsample1.pdf`, `typesofatsresumetext.docx` |
| Source Branch | `javacode` (`SampleATSScore.java`, `smapleatsscore.java`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Resume ATS Score Checker System Architecture" width="100%">
</p>

- All Java sources and reference documents reside on the `javacode` branch.

---

## ◆ Local Setup & Usage

Checkout the `javacode` branch where `SampleATSScore.java` and `smapleatsscore.java` reside:

```bash
git clone https://github.com/pothireddybhavyasri/resume_ats_score_checker.git
cd resume_ats_score_checker
git checkout javacode
javac SampleATSScore.java
java SampleATSScore
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/resume_ats_score_checker**](https://github.com/pothireddybhavyasri/resume_ats_score_checker)

---

## ◆ Built with purpose

> **Iterative UI refinement turns a basic keyword script into a clear, readable desktop utility.**

**Two scanner editions. Clear keyword feedback. Offline privacy.**
