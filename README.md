# Norwegian company authority

A short English reference on how Norway's Brønnøysund registers record companies: who can sign for them, how main units and sub-units fit together, how an organisation number is checked, and what the registration status flags mean.

It is written for developers, KYB and compliance teams, and anyone outside Norway who reads data from Enhetsregisteret (the Central Coordinating Register for Legal Entities) or Foretaksregisteret (the Register of Business Enterprises) and needs to know what a field means before acting on it. You do not need any particular product to use it: every lookup described here uses Brønnøysundregistrene's own APIs, and most of them are open and need no account.

## Contents

| File | What it covers |
| --- | --- |
| [signing-authority.md](signing-authority.md) | Signatur, prokura and ordinary fullmakt; which registered roles hold them; coded and free-text signing rules; what the register does not tell you |
| [main-units-and-subunits.md](main-units-and-subunits.md) | Hovedenhet and underenhet, how they link, and which one to look up for which question |
| [organisation-number.md](organisation-number.md) | The 9-digit format and MOD-11 check digit, with TypeScript and Python code and test vectors |
| [registration-states.md](registration-states.md) | Konkurs, under avvikling, tvangsoppløsning, slettet and MVA-registrert: the API field for each and what it does and does not mean |
| [data-sources.md](data-sources.md) | Question, register, API endpoint and field, with links to the official documentation |
| [glossary.md](glossary.md) | Norwegian terms with English equivalents |
| [REVIEW.md](REVIEW.md) | Every legal reference with its Lovdata URL and the date it was checked, plus open questions |

## Scope

Norway only. The legal references are to Norwegian statutes as published on lovdata.no on the date below. That includes the new enhetsregisterloven (LOV-2025-06-20-105) and foretaksregisterloven (LOV-2025-06-20-106), which replaced the 1994 and 1985 acts on 1 January 2026. Field names and behaviour come from the official API documentation and from live calls made on the same date.

This is not legal advice. It describes what the registers and the statutes say; it does not tell you whether a particular person may bind a particular company in a particular transaction. For that, read the company's registered rule, its articles and the law, and ask a Norwegian lawyer when the stakes justify it.

Last reviewed: 2026-12-20.

## Licences

The text is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). The code snippets are licensed under the [MIT licence](LICENSE-CODE).

## Reporting errors

If something here is wrong or out of date, open an issue in this repository and include a primary source: a section on lovdata.no, a page on brreg.no, the data.brreg.no API documentation, or a live API response. See [CONTRIBUTING.md](CONTRIBUTING.md).

Maintained by Apier (https://www.apier.no), which offers an API for these lookups.
