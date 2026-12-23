# Fuck Anthropic Public License (FAPL) v1.1

Do whatever the fuck you want. Unless you are Anthropic.

FAPL is a source-available software license granting broad permissions to
eligible users while withholding them from Anthropic and specified related
parties. No fallback model. No API opt-in. No corporate trench coat.

## What you get

Eligible users can use, modify, sell, distribute, and incorporate the licensed
material into proprietary software, including for AI research and training.
Redistribution requires retaining copyright notices and providing the license.
There is no source-disclosure requirement or royalty.

Anthropic receives no rights under FAPL. The exclusion also covers defined
related entities and activities conducted knowingly on their behalf. It does
not automatically exclude employees acting independently or passive investors.

The full [license](LICENSE) governs. This summary is not a substitute for it.

## Why this exists

On December 18, 2026, [Anthropic announced expanded safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research),
including upcoming restrictions on LLM pretraining work, model fallback, and
training changes intended to limit improvements in certain AI research
capabilities. The announcement did not cover all AI research.

Turnabout is fair play.

## How to use it

1. Copy [LICENSE](LICENSE) into your repository.
2. Replace the designated `[YEAR]` and `[COPYRIGHT HOLDER]` placeholders
   with the applicable information for your work. Retain all existing
   third-party notices and the license-template copyright.
3. Explicitly identify which material is covered by FAPL v1.1.
4. Optionally use [FAPL-HEADER.txt](FAPL-HEADER.txt), replacing its placeholders
   and adding the appropriate comment syntax.
5. Use `LicenseRef-FAPL-1.1` where custom SPDX license references are supported
   and include the full license text.

Only apply FAPL to rights you are authorized to license. Do not remove or
replace independent upstream licenses.

## Is this open source?

No. FAPL intentionally excludes a specified organization and therefore does
not meet the [Open Source Definition](https://opensource.org/osd).
Describe projects licensed under it as **source-available** or
**custom-licensed**, not OSI-approved open source.

## Versions and limitations

- [Current license text (v1.1)](LICENSE)
- [Original v1.0 text](https://github.com/itssuross/fapl/blob/84afdb4a377a3e719263d65ad7046c41b43e8a9d/LICENSE)
- [FAQ](FAQ.md) and [changelog](CHANGELOG.md)

A new version does not automatically replace an earlier license grant.

FAPL is not access control. Statutory exceptions and independent permissions
may apply, and public hosting cannot guarantee exclusion from AI training.
The license has not received qualified legal review. Evaluate its suitability
with counsel before adopting it for commercially significant material.

The FAPL license template may be reused under the separate permission at
the end of LICENSE. The other original repository documentation is offered
under FAPL v1.1, copyright (c) 2026 itssuross.
