# Main units and sub-units

Enhetsregisteret has two kinds of entry, and each has its own organisation number.

A hovedenhet (main unit) is the legal entity: the limited company, the partnership, the sole proprietorship or the association. Signing authority, board, bankruptcy and liquidation all belong to the main unit. Public-sector units, including organisasjonsledd (`ORGL`), are served from the same `/enheter` endpoint. Brønnøysundregistrene's signatur and prokura documentation lists main units, sub-units and organisasjonsledd as three kinds of unit.

An underenhet (sub-unit) is a place where the main unit carries on an activity. Business entities and public administration must be registered with one or more sub-units, one for each separate activity. Entities that are neither must have one sub-unit if they have employees. Every sub-unit gets its own organisation number ([enhetsregisterloven § 4-7](https://lovdata.no/lov/2025-06-20-105/%C2%A74-7)).

A sub-unit's organisation number is valid under the same MOD-11 rule as any other (see [organisation-number.md](organisation-number.md)), so the check digit cannot tell you which kind of number you have.

## How they link

The open API has separate endpoints:

- Main units: `GET https://data.brreg.no/enhetsregisteret/api/enheter/{orgnr}`
- Sub-units: `GET https://data.brreg.no/enhetsregisteret/api/underenheter/{orgnr}`
- All sub-units of a main unit: `GET https://data.brreg.no/enhetsregisteret/api/underenheter?overordnetEnhet={orgnr}`

A sub-unit's `overordnetEnhet` field is the organisation number of its main unit. The response also carries a `_links.overordnetEnhet.href` link to that main unit.

The same field name means something else on a main unit. On `/enheter`, `overordnetEnhet` is the parent in the public-sector hierarchy, documented as "Organisasjonsnummeret til overordnet enhet i offentlig sektor". For example, 974760673 (REGISTERENHETEN I BRØNNØYSUND, organisation form `ORGL`, an organisasjonsledd) has `overordnetEnhet` 912660680, which is Nærings- og fiskeridepartementet (organisation form `STAT`). Both are served from `/enheter`. Do not treat a main unit's `overordnetEnhet` as a corporate parent: it is only set for public-sector units, and group relationships between companies are a different thing.

The sub-units checked for this reference all had organisation form `BEDR` (bedrift).

## What a sub-unit number returns

Checked live on 2026-12-20 with 994667084, a sub-unit of 974760673:

| Request | Result |
| --- | --- |
| `GET /enhetsregisteret/api/enheter/994667084` | 404 |
| `GET /enhetsregisteret/api/underenheter/994667084` | 200, with `overordnetEnhet` 974760673 |
| `GET /enhetsregisteret/api/enheter/994667084/roller` | 404 |
| `GET /fullmakt/enheter/994667084/signatur` | 404, message "Ingen treff ved oppslag/kontroll på signatur/prokura" |

`BEDR` is also on the signatur and prokura service's list of excluded organisation forms. So a sub-unit number gets you nothing about who can sign. You have to look up the main unit.

## Which one to check

| Question | Look up |
| --- | --- |
| Who can sign, who holds prokura | Main unit |
| Board, daglig leder, auditor, partners | Main unit |
| Bankrupt, under liquidation, forcibly dissolved | Main unit |
| Registered in Foretaksregisteret | Main unit |
| Organisation form, share capital, articles date | Main unit |
| Where an activity takes place (`beliggenhetsadresse`) | Sub-unit |
| Employees at one location (`antallAnsatte`) | Sub-unit |
| When one location started or closed (`oppstartsdato`, `nedleggelsesdato`) | Sub-unit |

Both main units and sub-units have a `registrertIMvaregisteret` field. The documentation describes the sub-unit field as whether the sub-unit is registered in the VAT register, without explaining how it relates to the main unit's own flag.

## Order of lookups

If you are given an organisation number and do not know what it is:

1. Check the MOD-11 digit locally.
2. Call `/enheter/{orgnr}`. A 200 means it is a main unit (or a deleted one; see [registration-states.md](registration-states.md)).
3. On 404, call `/underenheter/{orgnr}`. A 200 means it is a sub-unit. Read `overordnetEnhet` and look that number up on `/enheter`.
4. If both return 404, there is no unit with that number in the open data. A 410 means the unit has been removed from the open data for legal reasons.

A deleted sub-unit is returned with a `slettedato` (date deleted). The documentation's changelog says the response class for a deleted sub-unit was changed to `SlettetUnderEnhet`, but the specification spells it both `SlettetUnderEnhet` and `SlettetUnderenhet`. Test for `slettedato` instead of relying on the class name.
