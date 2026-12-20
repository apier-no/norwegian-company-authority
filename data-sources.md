# Data sources

Every endpoint below is run by Brønnøysundregistrene. The ones marked "open" need no key or account. The open lookup endpoints were called on 2026-12-20; the bulk downloads, the control service and the authorised roles endpoint are described from the documentation only. Paths are relative to `https://data.brreg.no` unless another host is given.

Official documentation:

- Enhetsregisteret API: [Norwegian](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/no/index.html), [English](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/en/index.html)
- Signatur and prokura API (Fullmakttjenesten): [Norwegian](https://data.brreg.no/fullmakt/docs/index.html)
- [About the organisation number](https://www.brreg.no/en/about-us-2/our-registers/about-the-central-coordinating-register-for-legal-entities-ccr/about-the-organisation-number/)
- [Data about signature rights and power of procuration](https://www.brreg.no/en/use-of-data-from-the-bronnoysund-register-centre/datasets-and-api/data-about-signature-rights-and-power-of-procuration/)

## Question to field

| Question | Endpoint | Field | Notes |
| --- | --- | --- | --- |
| Is this number well formed? | None | None | MOD-11 check, done locally. See [organisation-number.md](organisation-number.md). |
| Does a main unit with this number exist? | `GET /enhetsregisteret/api/enheter/{orgnr}` (open) | `respons_klasse`, `navn`, `organisasjonsform.kode` | 200 for active and deleted units, 404 if none, 410 if removed from the open data. |
| Is it a sub-unit, and whose? | `GET /enhetsregisteret/api/underenheter/{orgnr}` (open) | `overordnetEnhet` | Here `overordnetEnhet` is the main unit. On `/enheter` the same name means the public-sector parent. |
| Which sub-units does a main unit have? | `GET /enhetsregisteret/api/underenheter?overordnetEnhet={orgnr}` (open) | `_embedded.underenheter[]` | Paged. |
| What kind of entity is it? | `GET /enhetsregisteret/api/enheter/{orgnr}` (open) | `organisasjonsform.kode` | Full code list at `GET /enhetsregisteret/api/organisasjonsformer`. |
| Who is on the board, who is daglig leder, who is the auditor? | `GET /enhetsregisteret/api/enheter/{orgnr}/roller` (open) | `rollegrupper[].type.kode`, `rollegrupper[].roller[].type.kode` | Group codes such as `STYR`, `DAGL`, `REVI`; role codes such as `LEDE`, `MEDL`, `VARA`. Code lists at `/enhetsregisteret/api/roller/rollegruppetyper` and `/enhetsregisteret/api/roller/rolletyper`. No signatur or prokura here. |
| Who can sign? | `GET /fullmakt/enheter/{orgnr}/signatur` (open) | `status.rutineStatus`, `status.regelStatus`, `signeringsKombinasjon.kombinasjon[]`, `signeringsGrunnlag` | Returns name and date of birth only. See [signing-authority.md](signing-authority.md). |
| Who holds prokura? | `GET /fullmakt/enheter/{orgnr}/prokura` (open) | Same as above | |
| Can this specific person sign? | `GET /fullmakt/enheter/{orgnr}/{signatur or prokura}/kontroll?fodselsnummer={list}` on `https://data.vcert.brreg.no` | Control status `OK` or `NA` | Needs an enterprise certificate (virksomhetssertifikat). Takes national identity numbers. |
| Roles with national identity numbers | `GET /enhetsregisteret/autorisert-api/enheter/{orgnr}/roller` | As for `/roller` | Needs a Maskinporten token with scope `brreg:data:enhetsregisteret:roller` (credit reference agencies and financial institutions can apply) or `brreg:data:enhetsregisteret:auto:roller` (public sector, automatic). |
| Is it bankrupt? | `GET /enhetsregisteret/api/enheter/{orgnr}` (open) | `konkurs`, `konkursdato` | See [registration-states.md](registration-states.md). |
| Is it being wound up? | Same | `underAvvikling`, `underAvviklingDato` | |
| Is it being dissolved by compulsion? | Same | `underTvangsavviklingEllerTvangsopplosning` and the `tvangsopplost...Dato` / `tvangsavviklet...Dato` fields | |
| Is it deleted? | Same | `slettedato`, `respons_klasse` | Test for `slettedato`. |
| Is it VAT-registered? | Same | `registrertIMvaregisteret`, `registreringsdatoMerverdiavgiftsregisteret` | VAT number is the organisation number. |
| Is it in Foretaksregisteret? | Same | `registrertIForetaksregisteret` | |
| Where is it, and where does it work? | `/enheter/{orgnr}`, `/underenheter/{orgnr}` (open) | `forretningsadresse`, `postadresse` (main unit); `beliggenhetsadresse` (sub-unit) | |
| Search by name or filter | `GET /enhetsregisteret/api/enheter?navn=...` (open) | `_embedded.enheter[]` | Filters include `konkurs`, `underAvvikling`, `underTvangsavviklingEllerTvangsopplosning`, `registrertIMvaregisteret`, `organisasjonsform`. Paged, 20 per page by default, and capped at 10,000 results per query. |
| What changed since a date? | `GET /enhetsregisteret/api/oppdateringer/enheter?dato={ISO timestamp}` (open) | `_embedded.oppdaterteEnheter[].endringstype`, `organisasjonsnummer` | Change types seen on 2026-12-20: `Ny`, `Endring`, `Sletting`. |
| Everything, in bulk | `GET /enhetsregisteret/api/enheter/lastned` and `/enhetsregisteret/api/underenheter/lastned` (open) | Full data set | CSV and spreadsheet variants exist (`/lastned/csv`, `/lastned/regneark`). |

## Headers and formats

The Enhetsregisteret API accepts `Accept: application/json` and also versioned media types such as `application/vnd.brreg.enhetsregisteret.enhet.v2+json`. The signatur and prokura API accepts `application/json` and the explicit `application/vnd.brreg.enhetsregisteret.fullmakt.oppslag.v1+json`. Both return HAL-style JSON with `_links`.

The signatur and prokura API logs every lookup and returns an `oppslagsData.oppslagsIdent`, which you can keep as a reference for the lookup.

## Personal data

Names, dates of birth and roles of board members and others are public. National identity numbers (fødselsnummer and d-nummer) are not: only public bodies, private bodies doing statutory or public tasks, credit reference agencies and financial institutions can get them ([enhetsregisterloven § 9-1](https://lovdata.no/lov/2025-06-20-105/%C2%A79-1), [foretaksregisterloven § 9-1](https://lovdata.no/lov/2025-06-20-106/%C2%A79-1)). Enhetsregisterloven § 9-1 third paragraph also limits compiling information about one person to that person's registered links to business activity.
