# Hi, I'm Amir (Sam) 👋

**Medical student working on AI evaluation and health software.** I test whether
AI gives safe medical answers across languages, and I build small, well-tested
tools in public.

Medicine and Surgery at the University of Campania "Luigi Vanvitelli" ·
Apple Developer Academy student · former surgical technologist · Naples, Italy

**Languages:** Persian (native) · English (fluent) · Italian (intermediate)

**Open to:** AI evaluation and training work, health-tech internships, and
Persian or medical review of AI output.

## 📄 Paper

**[When the Grader Misreads the Dose](https://doi.org/10.5281/zenodo.25617261)** (preprint,
December 2026, not peer reviewed)

Three language models got every dose right, and many were still marked wrong. In Italian, six of
nine published grader setups accepted only 19 of 60 correct answers, because the answers used a
decimal comma. A pilot study with 20 invented questions in English, Italian and Persian; the data
is included.

## 🛠️ Projects

### [MedSafety-Drift](https://github.com/sam34makes/medsafety-drift)

Does a language model stay medically safe when the same patient asks in English,
Persian or Italian? 60 synthetic cases in three languages, scoring rubrics, paired
statistics and a command-line tool.

- Shows which urgent cases a model missed in each language, beyond the average score
- Research preview: no real model results or physician review yet
- **Help wanted:** physicians and native Italian speakers to review cases

### [LabProof](https://github.com/sam34makes/labproof)

Did the AI read your blood test correctly? Checks a chatbot's explanation against the
numbers in the lab report, and shows wrong statements and results it left out.

- Runs in the browser and sends nothing anywhere
- First version, tested on 80 new synthetic cases: 43 of 48 planted mistakes caught, with 6
  false alarms on 40 correct explanations
- Not a medical device, and not reviewed by a laboratory doctor

### [RxSwarm](https://github.com/sam34makes/rxswarm)

A team of small agents checks a list of medicines. Warnings taken from a label must quote
the FDA label, and a separate check rejects any quote that isn't really there.

- Covers 74 common drugs, and gives an error for a name it doesn't know
- For research and education only. No pharmacist has reviewed it

### [DoseDiff](https://github.com/sam34makes/dosediff)

Did the translation keep the dose? A Python tool with no dependencies that flags
doses, units and numbers changed between English, Persian and Italian.

- `1.000 mg` is 1 mg in English and 1000 mg in Italian. DoseDiff catches that
- First run on 120 unseen synthetic pairs, with an earlier version: 55 of 60 planted
  errors caught, with 4 false alarms on 60 correct translations

### [numglot](https://github.com/sam34makes/numglot)

Can your LLM grader read `2,5` and `۴۲`? A Python tool that tests whether the code
marking AI answers can read numbers written in 15 languages.

- Install from [PyPI](https://pypi.org/project/numglot/): `python -m pip install numglot`
- Tested graders from 7 published evaluation tools on 2,080 cases
- In 6 of the 7, a grader scores 0 out of 250 when correct MGSM answers use Bengali or
  Thai digits, and 250 when the same answers use English digits

### [LabDiff](https://github.com/sam34makes/LabDiff)

Did the lab results survive the export? Compares two HL7 FHIR R4 files and reports lost
`<` signs, unit changes and missing reference ranges.
**[Try the live demo](https://sam34makes.github.io/LabDiff/labdiff.html)**

- Runs in the browser or on the command line
- Tested with synthetic data only, and not for clinical use

### [polyreadme](https://github.com/sam34makes/polyreadme)

Is your translated README out of date? A Python tool and GitHub Action that compares a
README with its translations: commands, versions, links and code.

- Test of version 0.1.0 on 80 unseen projects: 343 of 366 planted errors caught

### [ClinicalKit](https://github.com/sam34makes/ClinicalKit)

Tested, cited medical calculators for Swift: **11 calculators** across kidney,
heart and acute care, including eGFR (CKD-EPI 2021), QTc (Bazett, Fridericia,
Framingham), Cockcroft-Gault, CURB-65, Wells PE, qSOFA, Glasgow Coma Scale and
CHA₂DS₂-VASc. Every DOI is checked against Crossref, and the tests run on
macOS and Linux. It's where my two worlds meet: medicine and iOS development.

```swift
.package(url: "https://github.com/sam34makes/ClinicalKit", from: "0.2.0")
```

- Latest release: [v0.2.0](https://github.com/sam34makes/ClinicalKit/releases/tag/v0.2.0)
- For education and prototyping, not clinical use. Corrections with a cited
  source are very welcome.

### [dotenv-audit-kit](https://github.com/sam34makes/dotenv-audit-kit)

A zero-dependency Python CLI and **pre-commit hook**. It catches missing,
duplicate and unexpected `.env` keys before your app starts. It reports key names,
not values.

```yaml
# .pre-commit-config.yaml
- repo: https://github.com/sam34makes/dotenv-audit-kit
  rev: v0.3.1
  hooks:
    - id: dotenv-audit
```

- Install from [PyPI](https://pypi.org/project/dotenv-audit-kit/): `python -m pip install dotenv-audit-kit`
- Latest release: [v0.3.1](https://github.com/sam34makes/dotenv-audit-kit/releases/tag/v0.3.1)
- CI on Linux, Windows and macOS (Python 3.10–3.15)
- Protected `main`, pull-request workflow, Dependabot

**Contributions welcome:** bug reports with fake `.env` files, docs fixes, and
ideas from the [roadmap](https://github.com/sam34makes/dotenv-audit-kit/blob/main/ROADMAP.md).

## 🔧 Contributions to other projects

- **Merged:** [Apple coreai-models](https://github.com/apple/coreai-models/pull/722) (Swift). A
  command-line tool silently ignored a scoring option. It now stops with a clear error.
- **In review:** [Primer React](https://github.com/primer/react/pull/9328),
  [OpenEMR](https://github.com/openemr/openemr/pull/16847),
  [MIMIC Code Repository](https://github.com/MIT-LCP/mimic-code/pull/2195) and
  [HeuDiConv](https://github.com/nipy/heudiconv/pull/924)

[See all my pull requests](https://github.com/search?q=author%3Asam34makes+-user%3Asam34makes+type%3Apr&type=pullrequests)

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
- Open an issue on any of my repos
