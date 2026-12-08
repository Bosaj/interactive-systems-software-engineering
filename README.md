[![CI & Observability](https://img.shields.io/badge/CI%2FCD-Passing-success?logo=githubactions&logoColor=white)](https://github.com/Bosaj/interactive-systems-software-engineering/actions)
[![SLSA Attestation](https://img.shields.io/badge/SLSA%20Level%203-Attested-blue?logo=githubactions&logoColor=white)](https://github.com/Bosaj/interactive-systems-software-engineering/attestations)
[![GHCR Container](https://img.shields.io/badge/GHCR-ghcr.io%2Fbosaj%2Finteractive-systems-software-engineering-brightgreen?logo=docker&logoColor=white)](https://github.com/Bosaj?tab=packages)
[![Project Roadmap](https://img.shields.io/badge/Project%20Roadmap-%2336-8A2BE2?logo=github&logoColor=white)](https://github.com/users/Bosaj/projects/36)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,3,5,30&height=200&section=header&text=ENIAD%20Software%20Engineering%20%26%20IHM&fontSize=32&animation=twinkling&fontAlignY=35&desc=ENIAD%20Berkane%20%7C%20Semestre%206%20Engineering%20Laboratory%20Suite&descSize=14&descAlignY=55" alt="ENIAD Software Engineering & Interactive Systems (Semestre 6) Banner" width="100%" />

<!-- Typing Animation -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&repeat=true&width=800&height=40&lines=Semestre%206%20Engineering%20Curriculum;React%20and%20React%20Native%20IHM%20Development;Software%20Engineering%20and%20UML%20Modeling;Operating%20Systems%20and%20Concurrency;Computer%20Networks%20and%20Operational%20Research" alt="Typing SVG" />
</p>

<!-- Quality & Community Badges -->
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/Bosaj/interactive-systems-software-engineering/actions"><img src="https://img.shields.io/badge/CI%20Pipeline-Passing-brightgreen?style=flat-square&logo=githubactions" alt="CI Status" /></a>
  <a href="https://github.com/Bosaj/interactive-systems-software-engineering"><img src="https://img.shields.io/github/stars/Bosaj/interactive-systems-software-engineering?style=flat-square&logo=github&color=00d9ff" alt="Stars" /></a>
  <a href="https://github.com/users/Bosaj/projects"><img src="https://img.shields.io/badge/Project_Board-Project_36-blue?style=flat-square&logo=github" alt="Project Board" /></a>
  <a href="https://github.com/stars/Bosaj/lists/eniad-academic-projects"><img src="https://img.shields.io/badge/Curated_List-ENIAD_Academic_Projects-gold?style=flat-square&logo=github" alt="Curated List" /></a>
  <img src="https://img.shields.io/badge/Institution-ENIAD%20Berkane-FF6B00?style=flat-square" alt="ENIAD Berkane" />
</p>

</div>

<!-- Divider -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider" width="100%" />

**Live showcase:** <https://bosaj.github.io/interactive-systems-software-engineering/> (README and notebooks rendered on GitHub Pages)

## 📖 Overview

**ENIAD Software Engineering & Interactive Systems (Semestre 6)** is an official engineering laboratory suite developed within the **State Engineering Degree in Artificial Intelligence & Digital Systems** at the **École Nationale d'Intelligence Artificielle et du Digital (ENIAD)**, Mohammed First University, Berkane, Morocco.

Engineering Suite for Semestre 6: React & React Native IHM, Software Engineering (UML/Design Patterns), Operating Systems Concurrency, Computer Networks (OSI/TCP-IP), Operational Research & Compiler Design.

---

## 🏗️ Technical Architecture

```mermaid
graph TD
    subgraph S6_Curriculum [Semestre 6 Engineering Curriculum - CI1 Spring]
        IHM[Développement d'IHM - React & React Native]
        GL[Génie Logiciel - UML & Design Patterns]
        SE[Systèmes d'Exploitation - Concurrency & Processes]
        NET[Réseaux Informatiques - OSI, TCP/IP & Sockets]
        RO[Recherche Opérationnelle - Optimization & Simplex]
        COMP[Compilation - Lexical & Syntax Analysis]
        STAT[Statistiques & Probabilités Appliquées]
    end
    IHM --> SENG[Advanced Software Engineering & Systems Integration]
    GL --> SENG
    SE --> SENG
    NET --> SENG
    RO --> SENG
    COMP --> SENG
    STAT --> SENG
    style S6_Curriculum fill:#0F172A,stroke:#00D9FF,stroke-width:2px,color:#fff
    style SENG fill:#7928CA,stroke:#fff,stroke-width:2px,color:#fff

```

---

## 📂 Curriculum & Laboratory Breakdown

| Module / Lab Directory | Technology Stack | Key Concepts & Deliverables |
|---|---|---|
| `Développement d'IHM` | React, React Native, Expo, TypeScript | Component lifecycle, state management, REST API integration, navigation routing, mobile views |
| `Génie Logiciel` | UML 2.5, Case Tools | Use cases, class diagrams, sequence diagrams, state machines, architectural patterns |
| `Système d'exploitation` | C / Shell / Concurrency | Multithreading, mutual exclusion, semaphores, process scheduling, memory virtualization |
| `Réseaux Informatique` | TCP/IP, Wireshark, Cisco | Network layer addressing, subnetting (CIDR), transport layer protocols, routing algorithms |
| `Recherche Operationenelle` | Linear Programming, Graph Theory | Simplex algorithm, duality, transport problems, PERT/CPM scheduling, maximum flow |
| `Compilation` | Formal Grammars, Automata | Regular expressions, lexer/parser design, LL(k)/LR(k) parsing tables, abstract syntax trees |
| `Statistiques` | Probability Theory, Estimation | Random variables, continuous/discrete distributions, confidence intervals, hypothesis testing |


---

## 📚 Technical Wiki & Documentation

Comprehensive architectural explanations, step-by-step lab walk-throughs, and methodology guides are available:
- **In-Repository Wiki Mirror**: [`docs/wiki/Home.md`](docs/wiki/Home.md)
- **Architecture Overview**: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Curriculum Matrix**: [`docs/CURRICULUM_MATRIX.md`](docs/CURRICULUM_MATRIX.md)
- **GitHub Wiki**: [https://github.com/Bosaj/interactive-systems-software-engineering/wiki](https://github.com/Bosaj/interactive-systems-software-engineering/wiki)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+) and npm
- Python 3.10+
- GCC / C++ Compiler
- Expo CLI (`npm install -g expo-cli`)

### Installation & Cloning
```bash
git clone https://github.com/Bosaj/interactive-systems-software-engineering.git
cd interactive-systems-software-engineering
```

---

## 📜 DevSecOps Governance & Standards

This repository adheres to strict open-source engineering and academic integrity standards:
- [LICENSE](LICENSE): Open-source MIT License.
- [CONTRIBUTING.md](CONTRIBUTING.md): Guidelines for submitting contributions, issue templates, and code formatting.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1 code of conduct.
- [SECURITY.md](SECURITY.md): Responsible vulnerability reporting procedures.
- [CHANGELOG.md](CHANGELOG.md): Version history following Keep a Changelog standards.
- [CITATION.cff](CITATION.cff): Machine-readable academic citation metadata.

---

## 👤 Author & Academic Credits

- **Engineer / Researcher**: **Oussama EL HADJI** ([@Bosaj](https://github.com/Bosaj))
- **Role**: AI & Automation Engineer @ Circet Morocco | ENIAD Engineering Graduate
- **Institution**: École Nationale d'Intelligence Artificielle et du Digital (ENIAD), Berkane, Morocco
- **Portfolio**: [bosaj.vercel.app](https://bosaj.vercel.app) • [LinkedIn](https://www.linkedin.com/in/oussama-elhadji)

---

<div align="center">
  <sub>Maintained with ❤️ by <a href="https://github.com/Bosaj">Oussama EL HADJI</a> • ENIAD Berkane</sub>
</div>
