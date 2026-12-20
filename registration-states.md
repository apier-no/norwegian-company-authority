# Registration states

The Enhetsregisteret API reports a unit's status as a set of independent fields. They are not one status code, so read each flag on its own. A deleted unit returns a different, shorter response.

All field names below are from `GET https://data.brreg.no/enhetsregisteret/api/enheter/{orgnr}` and its [documentation](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/no/index.html). The descriptions in quotes are the documentation's own wording. Date fields use the format `yyyy-MM-dd`.

## Konkurs (bankruptcy)

| Field | Documented meaning |
| --- | --- |
| `konkurs` | "Hvorvidt enheten er konkurs" (whether the unit is bankrupt), `true` or `false` |
| `konkursdato` | "Kjennelsesdato for konkursen": the date of the court ruling that opened the bankruptcy |

What it means: a court has opened bankruptcy proceedings. While they run, the debtor may not dispose of the estate's assets, receive payment of the estate's claims, or take on obligations for the estate ([konkursloven § 100](https://lovdata.no/lov/1984-06-08-58/%C2%A7100)). When bankruptcy is opened the court must appoint a trustee (bostyrer) at once ([konkursloven § 77](https://lovdata.no/lov/1984-06-08-58/%C2%A777)), and Enhetsregisteret records the trustee's name and business address ([enhetsregisterloven § 4-6](https://lovdata.no/lov/2025-06-20-105/%C2%A74-6)). The roles endpoint has a role group `BOBE` (Bostyrer) for this.

What it does not mean: the unit is not deleted. A live record checked on 2026-12-20 had `konkurs: true` and no `slettedato`. The flag also says nothing about the other status fields: in that record, `underAvvikling` and `underTvangsavviklingEllerTvangsopplosning` were both `false`.

## Under avvikling (voluntary liquidation)

| Field | Documented meaning |
| --- | --- |
| `underAvvikling` | "Hvorvidt enheten er under avvikling" (whether the unit is being wound up) |
| `underAvviklingDato` | "Dato virksomheten er meldt oppløst": the date the dissolution was reported |

What it means, for an AS: the general meeting has decided to dissolve the company ([aksjeloven § 16-1](https://lovdata.no/lov/1997-06-13-44/%C2%A716-1)) and the decision has been reported to Foretaksregisteret, which must happen at once ([§ 16-3](https://lovdata.no/lov/1997-06-13-44/%C2%A716-3)). The company must add "under avvikling" after its name on letters and other documents, and it may carry on business as far as that helps the winding up ([§ 16-5](https://lovdata.no/lov/1997-06-13-44/%C2%A716-5)).

What it does not mean: the company still exists while it is being wound up. It is finally dissolved only when the general meeting has approved the final accounts and that has been reported to Foretaksregisteret ([§ 16-10](https://lovdata.no/lov/1997-06-13-44/%C2%A716-10)).

## Under tvangsavvikling or tvangsoppløsning (compulsory dissolution)

| Field | Documented meaning |
| --- | --- |
| `underTvangsavviklingEllerTvangsopplosning` | "Hvorvidt enheten er under tvangsavvikling eller tvangsoppløsning" |
| `tvangsopplostPgaManglendeDagligLederDato` | Date dissolved by compulsion for lack of a daglig leder |
| `tvangsopplostPgaManglendeRevisorDato` | Date dissolved by compulsion for lack of an auditor |
| `tvangsopplostPgaManglendeRegnskapDato` | Date dissolved by compulsion for lack of annual accounts |
| `tvangsopplostPgaMangelfulltStyreDato` | Date dissolved by compulsion for lack of a board |
| `tvangsavvikletPgaManglendeSlettingDato` | "Dato virksomheten ble tvangsavviklet pga manglende sletting" |

A live example on 2026-12-20 had `underTvangsavviklingEllerTvangsopplosning: true` and `tvangsopplostPgaManglendeRegnskapDato`, with `konkurs: false`.

What it means, for an AS: if the general meeting does not decide to dissolve, the district court (tingretten) must order the company dissolved in the cases set out in [aksjeloven § 16-15](https://lovdata.no/lov/1997-06-13-44/%C2%A716-15). These include no qualifying board reported to Foretaksregisteret, no auditor reported where one is required, and annual accounts not filed within six months of the deadline. After the court's order, the company is wound up under the rules in konkursloven and dekningsloven ([§ 16-18](https://lovdata.no/lov/1997-06-13-44/%C2%A716-18)).

What it does not mean: it is not the same as bankruptcy. `konkurs` can be `false` while this flag is `true`.

## Slettet (deleted)

A deleted unit is still returned with HTTP 200, but with fewer fields. This was confirmed live on 2026-12-20 for two units deleted on 2026-12-01; the response had only `organisasjonsnummer`, `navn`, `organisasjonsform`, `historiskeNavn`, `respons_klasse`, `slettedato` and `_links`.

| Field | Documented meaning |
| --- | --- |
| `respons_klasse` | `SlettetEnhet` for a deleted main unit (`Enhet` for an active one) |
| `slettedato` | "Dato enheten ble slettet" (the date the unit was deleted) |

Other HTTP results mean different things:

- 404: no main unit with that number. It may be a sub-unit (try `/underenheter/{orgnr}`) or not exist at all.
- 410 Gone: the unit has been removed from the open data, for example for legal reasons. The documentation asks you to treat this as a request to delete any copies or cached data you hold.

The signatur and prokura API answers a deleted unit with HTTP 200, `status.rutineStatus.kode` `NA` and a `slettedato` in `enhet` (also confirmed live on the same two units).

What deletion does not mean: deleting a business from Foretaksregisteret does not affect the partners' liability for its obligations or board members' personal liability ([foretaksregisterloven § 8-3](https://lovdata.no/lov/2025-06-20-106/%C2%A78-3) third paragraph).

To check whether a unit is deleted, test whether `slettedato` is present.

## MVA-registrert (VAT-registered)

| Field | Documented meaning |
| --- | --- |
| `registrertIMvaregisteret` | "Hvorvidt enheten er registrert i Mva-registeret" |
| `registreringsdatoMerverdiavgiftsregisteret` | "Dato for registrering i Mva-registeret" |

Live responses on 2026-12-20 also had `frivilligMvaRegistrertBeskrivelser` (a list of descriptions for voluntary VAT registration, such as "Utleier av bygg eller anlegg") and `registreringsdatoMerverdiavgiftsregisteretEnhetsregisteret`.

What it means: the unit is entered in Merverdiavgiftsregisteret, one of the registers linked to Enhetsregisteret ([enhetsregisterloven § 1-4](https://lovdata.no/lov/2025-06-20-105/%C2%A71-4) second paragraph). Its VAT number is its organisation number.

What it does not mean: the flag records registration only. It does not tell you whether a unit that is not registered ought to be, or whether a particular invoice may include VAT.

## Related flags

- `registrertIForetaksregisteret`: whether the unit is in Foretaksregisteret. Public bodies such as the `ORGL` units in [organisation-number.md](organisation-number.md) return `false`.
- `paategninger`: notes the registrar has added to the entry. In Foretaksregisteret, the registrar can add a note where third parties should know something about the registered information, and must add one when a role holder has resigned from the role, has been given a bankruptcy quarantine or a court-imposed disqualification that bars the role, has lost legal capacity, or has died ([foretaksregisterloven § 8-2](https://lovdata.no/lov/2025-06-20-106/%C2%A78-2)).

The signatur and prokura API repeats `konkurs`, `underAvvikling` and `underTvangsavviklingEllerTvangsopplosning` under `enhet`, but as the strings `"true"` and `"false"`, not JSON booleans.
