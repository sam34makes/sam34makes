# Hi, I'm Sam 👋

**Open-source learner and maintainer.** I build small, well-tested developer
tools in public, and I'm learning how healthy open-source projects are run:
issues, reviews, releases and docs people can actually use.

Medical student · first-year Apple Developer Academy student · learning AI and
prompt engineering · former surgical technologist and data analysis student.

## 🛠️ Open-source work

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

## 🌱 How I work in open source

- One focused change per pull request, with tests and clear docs
- Honest changelogs and release notes, with no inflated claims
- AI-assisted, human-verified: I use AI tools and prompt engineering to move
  faster, and I review and test everything I ship
- Learning by contributing to projects I use, starting with docs and small fixes

## 📚 What I'm learning

Python tooling · testing and CI · Swift and SwiftUI at the Academy ·
app and web design and deployment · AI and prompt engineering

## 🤝 Connect

- LinkedIn: [Amir (Sam) Hashemi](https://www.linkedin.com/in/amir-hashemi-8a671a2a6/)
- Open an issue or discussion on any of my repos
