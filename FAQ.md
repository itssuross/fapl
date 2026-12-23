# Frequently asked questions

This document explains the intended operation of FAPL v1.1. It does not add
to or override [LICENSE](LICENSE), and it is not legal advice.

## Can I sell software using FAPL material or keep my modifications private?

Yes, if you are eligible and comply with the license. You can distribute
proprietary derivatives without disclosing their source code. When distributing
covered material, retain the applicable copyright notices and include FAPL.
Independent additions can have different terms, but those terms cannot
expand permissions over the underlying FAPL material.

## Who is excluded?

Anthropic PBC, entities within the defined corporate-control relationships,
the specified business successors, and activities carried out knowingly on
their behalf or specifically for them. Section 1 defines the exact scope.

An employee building an independent hobby project is not excluded solely
because of employment. Passive investment, funding, and ordinary commercial
relationships do not automatically disqualify a person or organization.

## Can Anthropic use a contractor, subsidiary, or intermediary?

FAPL grants no rights for Restricted Activity and prohibits knowing
circumvention through targeted provision, authorization, or dedicated
services. The Trench Coat Clause is the joke; Section 4 is the operative rule.

Ordinary public availability, ordinary public-facing services, and incidental
benefit do not by themselves violate the license. There is no general duty to
investigate every incidental user.

## Can I use Claude or Anthropic's API?

Using unrelated Anthropic services is not forbidden by FAPL. Knowingly
sending covered material to Anthropic, for example in a private API request,
can implicate Section 4 even when you are not requesting model training.
Check the actual rights and exceptions before providing that material.

## What about AI training?

Eligible users may train AI models using material licensed under FAPL, subject
to its conditions and any independent legal obligations. FAPL grants no
permission to Restricted Entities or for Restricted Activity, including
training, evaluation, and distillation.

A license cannot guarantee that every training use is infringement,
that an AI model is a derivative work, or that a public repository will not
be ingested. Copyright exceptions, other rights, and the facts matter.
Section 4 reserves text-and-data-mining rights to the extent allowed by law;
a textual reservation alone is not guaranteed to satisfy every jurisdiction's
requirements for a machine-readable reservation.

## Can Anthropic view or fork my public repository?

FAPL does not control access to public repositories. Hosting platforms can
grant independent rights. [GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
include certain rights to view and fork publicly hosted content within the
service. Such rights are not a blanket authorization to train an AI model.
If preventing access is necessary, use separate access controls.

## What happens if Anthropic buys a company using FAPL software?

Eligibility is determined at the time the relevant rights are exercised.
Newly excluded entities receive no FAPL authorization for affected future
activities. Prior authorized activities are not retroactively invalidated,
and compliant downstream recipients retain independent grants. If a company
becomes eligible again, it may resume exercising rights subject to Section 6.

## What if I forget the copyright notice?

A violation terminates the affected grant. Section 6 provides prospective
automatic reinstatement for an unintentional violation corrected within
30 days after awareness or notice, whichever comes first. Other violations
require express permission from the affected Licensor. This cure does not
override the exclusion or retroactively authorize past violations.

## Is FAPL compatible with other licenses?

FAPL is not OSI-approved. Compatibility depends on the precise licensing
arrangement, not just the names of the licenses.

- MIT, BSD, and Apache-licensed components may often coexist with FAPL
  material, provided all upstream obligations are preserved. FAPL cannot
  retroactively remove permissions upstream authors already granted.
- Combining FAPL material into a GPL-covered derivative generally conflicts
  with GPL restrictions on additional downstream conditions unless a valid
  exception or separate permission resolves the conflict. Mere aggregation
  of independent programs is a different question.
- Proprietary components depend on their terms.
- Offering the same material under FAPL **or** an unrestricted permissive
  license lets Anthropic rely on the alternative license if it qualifies.

See the original [MIT](https://opensource.org/license/mit),
[BSD-2-Clause](https://opensource.org/license/bsd-2-clause),
[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), and
[GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) texts.

## Does FAPL cover model weights, datasets, or prompts?

Only to the extent they are expressly covered and the Licensor can grant
the relevant rights. FAPL is principally designed for software and related
documentation, not a comprehensive data or model license. Privacy, database
rights, third-party permissions, and other obligations may require additional
review.

## Can I copy or modify FAPL itself?

Everyone, including Anthropic, may reproduce and distribute the unmodified
license template and fill the designated placeholders. The separate template
permission grants no rights to software licensed under FAPL.
Do not represent modified legal terms as the canonical FAPL v1.1 text.

## What is the SPDX identifier?

`LicenseRef-FAPL-1.1` is a custom, version-specific reference in the
[SPDX LicenseRef format](https://spdx.github.io/spdx-spec/v2.3/other-licensing-information-detected/).
It is not an official SPDX License List entry or an OSI approval. Include the
full text for tools and recipients that require it. Registry and scanner
support for custom identifiers varies.

## Does v1.1 replace v1.0 automatically?

No. Only an authorized rights holder can offer the material under a new
license. Existing grants remain governed by the version under which they
were made, subject to its terms.
The [original v1.0 text](https://github.com/itssuross/fapl/blob/84afdb4a377a3e719263d65ad7046c41b43e8a9d/LICENSE)
is preserved at its original commit.

## Has a lawyer reviewed this?

No. The text was reviewed against primary licensing and legal sources, not
certified by legal counsel or tested in litigation. Relevant sources include
[U.S. copyright law](https://www.copyright.gov/title17/92chap1.html),
[Jacobsen v. Katzer](https://www.cafc.uscourts.gov/opinions-orders/08-1001.pdf),
and [EU Directive 2019/790](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019L0790).
The effects of the license, including its exclusion and reinstatement
provisions, depend on relevant law and the facts.
