# Hi, I'm Amir (Sam) 👋

**Medical student working on AI evaluation and health software.** I test whether
AI gives safe medical answers across languages, and I build small, well-tested
tools in public.

Medicine and Surgery at the University of Campania "Luigi Vanvitelli" ·
Apple Developer Academy student · former surgical technologist · Naples, Italy

**Languages:** Persian (native) · English (fluent) · Italian (intermediate)

**Open to:** AI evaluation and training work, health-tech internships, and
Persian or medical review of AI output.

## 🛠️ Projects

### [MedSafety-Drift](https://github.com/sam34makes/medsafety-drift)

Does a language model stay medically safe when the same patient asks in English,
Persian or Italian? 60 synthetic cases in three languages, scoring rubrics, paired
statistics and a command-line tool.

- Shows which urgent cases a model missed in each language, beyond the average score
- Research preview: no real model results or physician review yet
- **Help wanted:** physicians and native Italian speakers to review cases

### [DoseDiff](https://github.com/sam34makes/dosediff)

Did the translation keep the dose? A Python tool with no dependencies that flags
doses, units and numbers changed between English, Persian and Italian.

- `1.000 mg` is 1 mg in English and 1000 mg in Italian. DoseDiff catches that
- Second test round, 120 unseen synthetic pairs: 55 of 60 planted errors caught, with
  4 false alarms on 60 correct translations

### [ClinicalKit](https://github.com/sam34makes/ClinicalKit)

Tested, cited medical calculators for Swift: **11 calculators** across kidney,
heart and acute care, including eGFR (CKD-EPI 2021), QTc (Bazett, Fridericia,
Framingham), Cockcroft-Gault, CURB-65, Wells PE, qSOFA, Glasgow Coma Scale and
CHA₂DS₂-VASc. Every DOI is checked against Crossref, and 36 reference-value tests
run on macOS and Linux. It's where my two worlds meet: medicine and iOS development.

```swift
.package(url: "https://github.com/sam34makes/ClinicalKit", from: "0.2.0")
```

- Latest release: [v0.2.0](https://github.com/sam34makes/ClinicalKit/releases/tag/v0.2.0)
- For education and prototyping, not clinical use. Corrections with a cited
  source are very welcome.

### [dotenv-audit-kit](https://github.com/sam34makes/dotenv-audit-kit)

A zero-dependency Python CLI and **pre-commit hook**. It catches missing,
duplicate and unexpected `.env` keys before your app starts, and never prints
configuration values.

```yaml
# .pre-commit-config.yaml
- repo: https://github.com/sam34makes/dotenv-audit-kit
  rev: v0.2.0
  hooks:
    - id: dotenv-audit
```

- Latest release: [v0.2.0](https://github.com/sam34makes/dotenv-audit-kit/releases/tag/v0.2.0)
- CI on Linux, Windows and macOS (Python 3.10–3.15)
- Protected `main`, pull-request workflow, Dependabot, value-free output by design

**Contributions welcome:** bug reports with fake `.env` files, docs fixes, and
ideas from the [roadmap](https://github.com/sam34makes/dotenv-audit-kit/blob/main/ROADMAP.md).

## 🌱 How I work in open source

- One focused change per pull request, with tests and clear docs
- Honest changelogs and release notes, with no inflated claims
- AI-assisted, human-verified: I use AI tools and prompt engineering to move
  faster, and I review and test everything I ship
- Learning by contributing to projects I use, starting with docs and small fixes

## 📚 What I'm learning

Evaluating language models · Python tooling, testing and CI · Swift and SwiftUI ·
prompt engineering · FHIR health data

## 🤝 Connect

- LinkedIn: [Amir (Sam) Hashemi](https://www.linkedin.com/in/amir-hashemi-8a671a2a6/)
- Open an issue or discussion on any of my repos
