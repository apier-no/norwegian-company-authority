# Signing authority

Norwegian law gives three different kinds of authority to act for a company. Two of them, signatur and prokura, are registered in Brønnøysund. The third, an ordinary fullmakt, is not.

## Signatur

Signatur (signaturrett, or the right to "tegne firma") is the right to sign for the company in any matter. Brønnøysundregistrene's API documentation defines it as authority to act and sign on behalf of the entity "i alle sammenhenger" (in all contexts).

In a limited company (AS) the board represents the company externally and signs for it ([aksjeloven § 6-30](https://lovdata.no/lov/1997-06-13-44/%C2%A76-30)). The board may give signatur to board members, the daglig leder (general manager) or named employees. The articles of association can set this authority directly, and they can also limit the board's power to grant it ([aksjeloven § 6-31](https://lovdata.no/lov/1997-06-13-44/%C2%A76-31) first paragraph). Signatur can be revoked at any time (§ 6-31 second paragraph). The rules for a public limited company (ASA) are word for word the same ([allmennaksjeloven §§ 6-30](https://lovdata.no/lov/1997-06-13-45/%C2%A76-30) and [6-31](https://lovdata.no/lov/1997-06-13-45/%C2%A76-31)).

The daglig leder has a separate, narrower authority given by law: they represent the company in matters that belong to day-to-day management ([aksjeloven § 6-32](https://lovdata.no/lov/1997-06-13-44/%C2%A76-32), [allmennaksjeloven § 6-32](https://lovdata.no/lov/1997-06-13-45/%C2%A76-32)). That is not signatur. A daglig leder only has signatur if the board or the articles have given it.

In a general partnership (ansvarlig selskap, registered as ANS or DA) each partner represents the partnership and signs for it, unless the partners have agreed that only some of them may sign, or that they must sign jointly. If the partnership has a board, the board represents it instead, and the partners' meeting can decide that only certain board members may sign, alone or jointly. A daglig leder represents the partnership within their own remit ([selskapsloven § 2-21](https://lovdata.no/lov/1985-06-21-83/%C2%A72-21)). A limit on signatur in an ANS or DA binds a third party only if it is registered in Foretaksregisteret or the third party knew or should have known of it ([selskapsloven § 2-22](https://lovdata.no/lov/1985-06-21-83/%C2%A72-22) first paragraph). In a limited partnership (KS) each general partner (komplementar) represents the partnership, or the board does if there is one ([selskapsloven § 3-13](https://lovdata.no/lov/1985-06-21-83/%C2%A73-13)).

## Prokura

Prokura is a commercial authority to act for a business in everything that belongs to running it. Without express authority, a prokurist (the holder) may not transfer or encumber the business's real property or movable assets that can be entered in the ship or aircraft registers, or act for the business in a lawsuit ([prokuraloven § 1](https://lovdata.no/lov/1985-06-21-80/%C2%A71)). The API documentation describes prokura as authority to act and sign "i forbindelse med den daglige driften" (for day-to-day operations).

Prokura can be given to several people who may only use it together, which is called kollektivprokura. No other limit on a prokurist's authority can be registered, and no other limit can be used against a third party acting in good faith ([prokuraloven § 2](https://lovdata.no/lov/1985-06-21-80/%C2%A72)). When a prokurist signs, they must add a note showing the prokura, such as "pr prokura" or "p.p." ([§ 3](https://lovdata.no/lov/1985-06-21-80/%C2%A73)). A prokurist cannot pass the prokura on to someone else ([§ 4](https://lovdata.no/lov/1985-06-21-80/%C2%A74)), and prokura can be revoked at any time ([§ 5](https://lovdata.no/lov/1985-06-21-80/%C2%A75)).

## Ordinary fullmakt

A fullmakt is an ordinary power of attorney under the Contracts Act. If an agent makes an agreement in the principal's name and within the limits of the authority, the agreement binds the principal directly. Someone who, by agreement with another, takes a position that by law or custom carries authority to act for that other person is treated as having authority to make agreements within those limits ([avtaleloven § 10](https://lovdata.no/lov/1918-05-31-4/%C2%A710)). If the agent breaks instructions and the third party understood or should have understood that, the agreement does not bind the principal ([avtaleloven § 11](https://lovdata.no/lov/1918-05-31-4/%C2%A711)).

The registration acts list signatur and prokura as the authorities to register (see below). An ordinary fullmakt is not on that list, so you will not find one in either register. If someone relies on one, you need to see the document or other evidence from the company.

## What the registers record

Both registers record who has been given signatur (signaturberettiget), who has been given prokura (prokurist), and whether either may only be used by several people jointly ([foretaksregisterloven § 3-4](https://lovdata.no/lov/2025-06-20-106/%C2%A73-4), [enhetsregisterloven § 4-3](https://lovdata.no/lov/2025-06-20-105/%C2%A74-3)). They also record board members and who chairs the board, deputy board members (varamedlemmer) and the daglig leder ([foretaksregisterloven § 3-2](https://lovdata.no/lov/2025-06-20-106/%C2%A73-2), [enhetsregisterloven § 4-2](https://lovdata.no/lov/2025-06-20-105/%C2%A74-2)). In Foretaksregisteret a deputy chair (nestleder) is only registered where a law requires the company to have one (foretaksregisterloven § 3-2 second paragraph).

Registration has legal effect. Where a third party's legal position depends on whether they knew something, what is registered in Foretaksregisteret counts as known to them. For dealings that take place before the sixteenth day after the day a registration is announced, the registered information cannot be used against a third party who shows that it was impossible for them to know of it. A fact that should have been reported, was not, and conflicts with the register cannot be used against a third party unless they knew or should have known it ([foretaksregisterloven § 7-1](https://lovdata.no/lov/2025-06-20-106/%C2%A77-1)). [Enhetsregisterloven § 7-1](https://lovdata.no/lov/2025-06-20-105/%C2%A77-1) has the same two main rules without the announcement window.

## Which registered roles can hold signatur or prokura

The signatur and prokura API (`data.brreg.no/fullmakt`) lists these role codes as ones that can carry signatur or prokura:

| Code | Role |
| --- | --- |
| `DAGL` | Daglig leder (general manager) |
| `LEDE` | Styrets leder (chair of the board) |
| `NEST` | Nestleder (deputy chair) |
| `MEDL` | Styremedlem (board member) |
| `DTPR` | Partner with pro rata (shared) liability |
| `DTSO` | Partner with joint and several (full) liability |
| `KOMP` | Komplementar (general partner in a KS) |
| `INNH` | Innehaver (owner of a sole proprietorship) |
| `SIGN` | Signatur |
| `SIFE` | Signatur i fellesskap (signatur, jointly) |
| `SIHV` | Signatur hver for seg (signatur, each alone) |
| `PROK` | Prokura |
| `POFE` | Prokura i fellesskap (prokura, jointly) |
| `POHV` | Prokura hver for seg (prokura, each alone) |

The last six are roles that exist only to carry signatur or prokura. They do not appear in the general roles endpoint (`/enhetsregisteret/api/enheter/{orgnr}/roller`); its list of role types, checked on 2026-12-20, has no `SIGN` or `PROK`. To see who can sign, use the signatur and prokura API.

## Coded rules

Signatur and prokura can be registered on named people, as free text, or both. The lookup service reads the free text and tries to match it to one of a fixed set of rules. The API documentation lists these codes:

| Code | Rule (Norwegian) | Meaning |
| --- | --- | --- |
| `R0001` | Styrets leder alene | Chair alone |
| `R0002` | Daglig leder alene | Daglig leder alone |
| `R0003` | Styret i fellesskap | The board jointly |
| `R0004` | Styrets leder og ett styremedlem i fellesskap | Chair and one board member jointly |
| `R0005` | To styremedlemmer i fellesskap | Two board members jointly |
| `R0006` | Styrets medlemmer hver for seg | Each board member alone |
| `R0007` | Daglig leder eller styrets leder alene | Daglig leder or chair, each alone |
| `R0008` | Daglig leder og styrets leder i fellesskap | Daglig leder and chair jointly |
| `R0009` | Deltakerne i fellesskap | The partners jointly |
| `R0010` | Deltakerne hver for seg | Each partner alone |
| `R0011` | Styrets leder og nestleder hver for seg | Chair or deputy chair, each alone |
| `R0012` | Styrets leder alene eller to styremedlemmer i fellesskap | Chair alone, or two board members jointly |
| `R0013` | Daglig leder alene eller styrets medlemmer hver for seg | Daglig leder alone, or each board member alone |
| `R0014` | Daglig leder og ett styremedlem i fellesskap | Daglig leder and one board member jointly |
| `R0015` | Styrets leder og nestleder i fellesskap | Chair and deputy chair jointly |
| `R0016` | Tre styremedlemmer i fellesskap | Three board members jointly |
| `R0017` | Styrets leder og to styremedlemmer i fellesskap | Chair and two board members jointly |
| `R0018` | Nestleder og ett styremedlem i fellesskap | Deputy chair and one board member jointly |

The response also uses these combination codes: `STYR` (the board jointly), `SIGN`, `SIFE`, `SIHV`, `PROK`, `POFE`, `POHV`, `DELT` (each partner alone) and `INNH` (the owner).

Match on the code, not the text. In live responses on 2026-12-20, rule `R0007` came back with the text "Daglig leder eller styrets leder hver for seg", while the documentation's list says "alene".

The board's own authority under aksjeloven § 6-30 is returned as a `STYR` combination ("Styret i fellesskap") alongside the registered rule. In the sampled responses, a company whose free text read "Daglig leder eller styrets leder hver for seg." returned `STYR` plus `R0007`.

## Free-text rules

When the free text does not match a single coded rule, the service says so in `status.regelStatus.kode`:

| Code | Meaning |
| --- | --- |
| `RF` | Rule found |
| `RT` | Rule cannot be interpreted |
| `RI` | Rule not registered |

With `RT` or `RI`, read `signeringsGrunnlag.signaturProkuraRoller.signaturProkuraFritekst` and the listed roles yourself. For example, a free text that lists several alternatives ("Styrets medlemmer hver for seg. Styrets leder alene. Daglig leder alene.") came back as `RI` in a live response, with only `STYR` and `SIGN` combinations. The documentation says `signeringsGrunnlag.muligeSigneringsRoller` (the roles that could hold signatur for that organisation form) is there to help in exactly these cases.

`status.rutineStatus.kode` is `OK` when the lookup ran, and `NA` when it could not be done by machine. `NA` covers deleted entities, excluded organisation forms, a deceased or resigned person in a role, an organisation instead of a person in a signing role, extra free text on a signatur or prokura role, and some unclear or inconsistent registrations. A large company can return `NA`; that means you have to read the registration manually, not that nobody can sign.

The service does not cover these organisation forms at all: EOFG, FKF, KF, SÆR, NUF, PRE, BEDR, AAFY, ADOS, BO, FYLK, IKJP, KBO, KOMM, KTRF, PERS, VPFO, TVAM, UTLA and OPMV.

## What the register does not tell you

- Who is in front of you. The open lookup returns each person's name and date of birth, not their national identity number. Matching the register to a real person needs a separate identity check. The control service, which takes national identity numbers, requires an enterprise certificate.
- Internal limits. Instructions and limits inside the company, including limits in the articles of association, can exist without appearing in the coded rule. If someone acting for an AS goes beyond their authority, the act does not bind the company if the company proves the other party understood or should have understood that, and it would be against good faith to hold the company to it ([aksjeloven § 6-33](https://lovdata.no/lov/1997-06-13-44/%C2%A76-33); [selskapsloven § 2-22](https://lovdata.no/lov/1985-06-21-83/%C2%A72-22) second paragraph has a similar rule for partnerships).
- Mandates and ordinary fullmakter. The acts do not list them among the things to register.
- Whether a given act is day-to-day management. The daglig leder's statutory authority and prokura both depend on what the act is, which no register field says.
- Whether a board decision exists. Where a rule says "the board jointly", the register does not show whether the board has met or what it decided.
