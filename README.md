# Find Your Kono Name 🇸🇱

**A Journey Through Ancestry, Lineage & Identity**

An interactive, no-code cultural heritage experience introducing visitors to selected traditional **Kono birth-order names** from Sierra Leone.

### [🌍 Try the live name-discovery experience](https://docs.google.com/forms/d/e/1FAIpQLSc0_f2cWbsIAMmZjFEiIUkMeeG_zBMkTA0LzlRAgU-r2I1Wfg/viewform?usp=header)

> **Every name carries a history. Come discover yours.**

## About the project

The Kono people have their own language, cultural identity, and ancestral traditions. Their homeland is in eastern Sierra Leone, and **Koidu Town** is the capital of Kono District. This experience highlights a naming custom in which certain names correspond to a child's birth order **among their mother's daughters or among their mother's sons**—two separate sequences.

The project was created to honor the creator's mother, who was born in Koidu Town, and to share a meaningful part of maternal ancestry with a wider audience.

## How it works

1. Open the [live Google Form](https://docs.google.com/forms/d/e/1FAIpQLSc0_f2cWbsIAMmZjFEiIUkMeeG_zBMkTA0LzlRAgU-r2I1Wfg/viewform?usp=header).
2. Select **Female** or **Male**.
3. Choose your birth order **among your mother's daughters or sons**, respectively.
4. The form routes you to a corresponding traditional name reveal.

The experience uses **Google Forms sections and conditional routing**, rather than a custom-coded application. A QR code provides another way to open the same experience.

## Naming guide featured in this project

| Mother's daughters | Name | Mother's sons | Name |
|---|---|---|---|
| First | **Sia** | First | **Sahr** |
| Second | **Kumba** | Second | **Tamba** |
| Third | **Finda** | Third | **Aiah** |

**Important:** These are the six names selected for this educational experience, **not an exhaustive list** of Kono names. The mapping is based on published accounts, which vary for some names and later birth orders. In particular, sources differ about the name/placement of the third daughter; see [Sources and research notes](docs/SOURCES.md). Family, community, and regional practices may vary.

## Design and technical approach

- **Platform:** Google Forms
- **Interaction:** Two user questions, with conditional section branching
- **Data design:** Birth-order lookup table separated by gender and maternal sibling sequence
- **Entry point:** Shareable form link and QR code
- **Visuals:** Custom cultural-heritage header design
- **Documentation:** Source review, naming decisions, and branching specification

See [Naming logic](docs/NAMING_LOGIC.md) for the documented decision tree.

## Cultural and historical context

Kono cultural identity is distinct from that of the Mende people; **Kono** is the language spoken by the Kono people. Researchers have documented historical relationships and oral traditions involving the Kono and Vai, but specific migration accounts should be understood as **oral traditions and scholarly interpretations**, not settled historical certainty.

Koidu Town is a major center of Kono District; calling it the *original birthplace of all Kono people* would go beyond the available evidence.

## Research and sources

Read [SOURCES.md](docs/SOURCES.md) for links, supporting evidence, and limitations.

## Privacy

This repository includes **no form submissions, participant data, or private Google Sheets response records**. The publicly linked Google Form is maintained separately by its creator.

## Project status

**Live experience available** through Google Forms. This repository is a portfolio and documentation companion; it does **not** host or execute the form itself.

---

*Created in honor of the creator's mother, her maternal lineage, and the preservation of Kono cultural heritage for future generations.*
