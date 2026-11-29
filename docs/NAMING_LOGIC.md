# Form branching and name lookup

**Platform:** Google Forms (hosted independently of GitHub).

This document records the selected educational name mapping and the intended two-question decision tree; it is **not executable code** and is not a direct export of the live Google Form.

## Questions

1. **Gender:** Female / Male (presented female first).
2. **Birth order within the mother's children of that gender:**
   - Female route: *What is your birth order among your mother's daughters?*
   - Male route: *What is your birth order among your mother's sons?*
   - Supported answers: First / Second / Third.

## Routing table

| Gender selected | Birth order selected | Name revealed |
|---|---|---|
| Female | First | Sia |
| Female | Second | Kumba |
| Female | Third | Finda |
| Male | First | Sahr |
| Male | Second | Tamba |
| Male | Third | Aiah |

## Conceptual logic

```text
Start
  |
  +-- Female --> Mother's daughters?
  |                +-- First  --> Sia
  |                +-- Second --> Kumba
  |                +-- Third  --> Finda
  |
  +-- Male ----> Mother's sons?
                   +-- First  --> Sahr
                   +-- Second --> Tamba
                   +-- Third  --> Aiah
```

## Scope and limitations

- The relevant count is **not overall birth order among all siblings**; daughters and sons are counted separately.
- This project demonstrates a **limited, sourced subset** of traditional Kono naming. It does not claim that all Kono people receive only these names or that naming practice is identical across families.
- Other published accounts differ on some daughter names, especially at and beyond the third position. See [research notes](SOURCES.md).
- The published Google Form is the live interactive artifact. The repository provides documentation and a link, not a replica of the form logic.
- Do not upload response spreadsheets or identifying information about participants.
