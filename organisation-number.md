# Organisation number

Every unit in Enhetsregisteret, main unit or sub-unit, gets an organisation number when it is first registered ([enhetsregisterloven § 6-2](https://lovdata.no/lov/2025-06-20-105/%C2%A76-2), and § 4-7 second paragraph for sub-units). A unit registered in the VAT register uses the same number as its VAT number ([Brønnøysundregistrene](https://www.brreg.no/en/about-us-2/our-registers/about-the-central-coordinating-register-for-legal-entities-ccr/about-the-organisation-number/)).

## Format

The number has 9 digits. The last digit is a check digit calculated with modulus 11 and the weights 3, 2, 7, 6, 5, 4, 3, 2, applied to the first eight digits starting from the left. Brønnøysundregistrene's page gives this rule and the worked example below.

1. Multiply each of the first eight digits by its weight.
2. Add the products.
3. Divide the sum by 11 and take the remainder.
4. If the remainder is 0, the check digit is 0.
5. If the remainder is 1, the check digit would be 10. No valid number has those first eight digits.
6. Otherwise the check digit is 11 minus the remainder.

Brønnøysundregistrene's worked example uses the digits 1 2 3 4 5 6 7 8:

```text
digits:   1  2  3  4  5  6  7  8
weights:  3  2  7  6  5  4  3  2
products: 3 + 4 + 21 + 24 + 25 + 24 + 21 + 16 = 138
138 mod 11 = 6
check digit = 11 - 6 = 5   ->   123456785
```

That example shows the arithmetic only; it is not a registered unit.

A valid check digit only means the number is well formed. Whether a unit with that number exists, and whether it is a main unit or a sub-unit, needs a lookup (see [main-units-and-subunits.md](main-units-and-subunits.md)).

People often write the number in groups of three, as in 974 760 673. Both snippets below ignore whitespace.

## TypeScript

```ts
const WEIGHTS = [3, 2, 7, 6, 5, 4, 3, 2];

// True if `input` is a 9-digit Norwegian organisation number
// with a valid MOD-11 check digit. Whitespace is ignored.
export function isValidOrgNumber(input: string): boolean {
  const digits = input.replace(/\s/g, "");
  if (!/^[0-9]{9}$/.test(digits)) return false;
  let sum = 0;
  for (let i = 0; i < 8; i++) sum += Number(digits[i]) * WEIGHTS[i];
  const remainder = sum % 11;
  if (remainder === 1) return false; // check digit would be 10
  const check = remainder === 0 ? 0 : 11 - remainder;
  return check === Number(digits[8]);
}
```

## Python

```python
WEIGHTS = (3, 2, 7, 6, 5, 4, 3, 2)


def is_valid_org_number(value: str) -> bool:
    """True if value is a 9-digit Norwegian organisation number
    with a valid MOD-11 check digit. Whitespace is ignored."""
    digits = "".join(value.split())
    if len(digits) != 9 or not (digits.isascii() and digits.isdigit()):
        return False
    total = sum(int(d) * w for d, w in zip(digits[:8], WEIGHTS))
    remainder = total % 11
    if remainder == 1:  # check digit would be 10
        return False
    check = 0 if remainder == 0 else 11 - remainder
    return check == int(digits[8])
```

## Test vectors

The valid numbers belong to public bodies. Each was looked up at `https://data.brreg.no/enhetsregisteret/api/enheter/<orgnr>` on 2026-12-20; the name is what the API returned.

| Number | Expected | Weighted sum mod 11 | Notes |
| --- | --- | --- | --- |
| 974760673 | valid | 8, check digit 3 | REGISTERENHETEN I BRØNNØYSUND (`ORGL`), HTTP 200 |
| 974761076 | valid | 5, check digit 6 | SKATTEETATEN (`ORGL`), HTTP 200 |
| 991825827 | valid | 4, check digit 7 | DIGITALISERINGSDIREKTORATET (`ORGL`), HTTP 200 |
| 982391490 | valid | 0, check digit 0 | LOTTERI- OG STIFTELSESTILSYNET (`ORGL`), HTTP 200 |
| 974760674 | invalid | 8, check digit should be 3 | Wrong check digit; HTTP 404 |
| 974760690 | invalid | 1, no check digit possible | Remainder 1; HTTP 404 |

## Output

Running both snippets, copied unchanged from this file, against the vectors above on 2026-12-20 (Node.js 24.11.1, which runs TypeScript by stripping types, and Python 3.14.0):

```text
ts      974760673  expected valid    got valid    PASS
ts      974761076  expected valid    got valid    PASS
ts      991825827  expected valid    got valid    PASS
ts      982391490  expected valid    got valid    PASS
ts      974760674  expected invalid  got invalid  PASS
ts      974760690  expected invalid  got invalid  PASS
ts      6/6 passed
python  974760673  expected valid    got valid    PASS
python  974761076  expected valid    got valid    PASS
python  991825827  expected valid    got valid    PASS
python  982391490  expected valid    got valid    PASS
python  974760674  expected invalid  got invalid  PASS
python  974760690  expected invalid  got invalid  PASS
python  6/6 passed
```
