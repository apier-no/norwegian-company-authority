# Glossary

| Norwegian | English | Meaning |
| --- | --- | --- |
| Brønnøysundregistrene | Brønnøysund Register Centre | The government agency that runs Enhetsregisteret, Foretaksregisteret and other registers. |
| Enhetsregisteret | Central Coordinating Register for Legal Entities | The register that assigns organisation numbers and holds basic data on legal entities and other units. |
| Foretaksregisteret | Register of Business Enterprises | The register of businesses that must or may register, with legal effects for third parties. |
| Merverdiavgiftsregisteret (Mva-registeret) | VAT register | A register linked to Enhetsregisteret; the VAT number is the organisation number. |
| organisasjonsnummer | organisation number | The 9-digit identifier for a main unit or sub-unit, ending in a MOD-11 check digit. |
| hovedenhet | main unit | The legal entity itself, served from `/enheter` in the API. |
| underenhet | sub-unit | A registered activity or location of a main unit, with its own number, at `/underenheter`. |
| overordnet enhet | parent unit | On a sub-unit, its main unit; on a public-sector main unit, the body above it. |
| organisasjonsledd (ORGL) | organisational unit | A unit in the public sector, such as an agency; served from `/enheter` in the API. |
| organisasjonsform | organisation form | The legal form code, such as `AS`, `ASA`, `ANS`, `DA`, `KS`, `ENK`, `ORGL`. |
| aksjeselskap (AS) | private limited company | Governed by aksjeloven. |
| allmennaksjeselskap (ASA) | public limited company | Governed by allmennaksjeloven. |
| ansvarlig selskap (ANS) | general partnership, joint and several liability | Partners carry joint and several (full) liability, role code `DTSO`; governed by selskapsloven. |
| selskap med delt ansvar (DA) | general partnership, shared liability | Partners carry pro rata (shared) liability, role code `DTPR`; governed by selskapsloven. |
| kommandittselskap (KS) | limited partnership | Has one or more general partners (komplementar); governed by selskapsloven chapter 3. |
| enkeltpersonforetak (ENK) | sole proprietorship | A business owned by one natural person. |
| norskregistrert utenlandsk foretak (NUF) | Norwegian-registered foreign enterprise | A foreign enterprise registered in Norway. |
| styre | board of directors | Represents an AS or ASA externally and signs for it. |
| styrets leder | chair of the board | Role code `LEDE`. |
| nestleder | deputy chair | Role code `NEST`; registered only where a law requires one. |
| styremedlem | board member | Role code `MEDL`. |
| varamedlem | deputy board member | Role code `VARA`. |
| daglig leder | general manager, CEO | Role code `DAGL`; represents the company in day-to-day matters. |
| deltaker | partner | A member of an ANS, DA or KS. |
| komplementar | general partner | The partner with unlimited liability in a KS; role code `KOMP`. |
| innehaver | owner | The natural person who owns an ENK; role code `INNH`. |
| revisor | auditor | Role group `REVI`. |
| regnskapsfører | accountant (bookkeeper) | Role group `REGN`. |
| signatur, signaturrett | signing authority | Authority to sign for the entity in all matters. |
| tegne firma | sign for the company | The act of binding the company by signature; the legal phrase for signatur. |
| signaturberettiget | authorised signatory | A person registered with signatur. |
| prokura | procuration | Commercial authority covering everything that belongs to running the business, with statutory exceptions. |
| prokurist | procuration holder | A person registered with prokura. |
| kollektivprokura | joint procuration | Prokura that several holders may only use together. |
| fullmakt | power of attorney, authority | Any authority to act for another; an ordinary fullmakt is not registered. |
| i fellesskap | jointly | Two or more people must act together. |
| hver for seg, alene | each alone, alone | One person may act without the others. |
| generalforsamling | general meeting | The shareholders' meeting of an AS or ASA. |
| vedtekter | articles of association | The company's statutes; can set or limit signatur in an AS or ASA. |
| selskapsavtale | partnership agreement | The founding agreement of an ANS, DA or KS. |
| selskapsmøte | partners' meeting | The highest body of an ANS, DA or KS. |
| konkurs | bankruptcy | Court-opened insolvency proceedings; API field `konkurs`. |
| konkursbo (KBO) | bankruptcy estate | The estate managed during a bankruptcy. |
| bostyrer | trustee in bankruptcy | Appointed by the court when bankruptcy opens; role group `BOBE`. |
| avvikling, under avvikling | winding up, in liquidation | The process after a decision to dissolve; API field `underAvvikling`. |
| oppløsning | dissolution | The decision or court order that starts the winding up. |
| tvangsoppløsning | compulsory dissolution | Dissolution ordered by the district court, for example for missing accounts. |
| tvangsavvikling | compulsory winding up | Appears in the API flag `underTvangsavviklingEllerTvangsopplosning`. |
| slettet | deleted | Removed from the register; API field `slettedato`. |
| tingretten | district court | The first-instance court; it orders compulsory dissolution of an AS. |
| kjennelse | ruling | A type of court decision; `konkursdato` is the date of the bankruptcy ruling. |
| påtegning | registrar's note | A note the registrar adds to an entry; API field `paategninger`. |
| kunngjøring | announcement | Official publication of a registration by Brønnøysundregistrene. |
| fødselsnummer | national identity number | The personal identity number; not public in the registers. |
| d-nummer | D number | Another kind of personal identity number; also not public in the registers. |
| virksomhetssertifikat | enterprise certificate | A certificate that identifies an organisation, needed for some Brønnøysund services. |
