# Data dictionary

## Route table

File: `egyptian-passport-entry-rules-2026-v13.csv`

| Field | Meaning |
|---|---|
| `record_id` | Stable record identifier for the Egypt-to-destination route in this release. |
| `destination_ar` | Destination name in Arabic. |
| `destination_en` | Destination name in English. |
| `iso2` | ISO 3166-1 alpha-2 destination code. |
| `entry_method_ar` | Editorial classification of the entry method in Arabic. |
| `entry_method_en` | Editorial classification of the entry method in English. |
| `stay_or_validity_ar` | Reported stay, authorisation validity or scope in Arabic. |
| `stay_or_validity_en` | Reported stay, authorisation validity or scope in English. |
| `fees_ar` | Fee information in Arabic as supported by the recorded source. |
| `fees_en` | Fee information in English as supported by the recorded source. |
| `passport_validity_ar` | Passport-validity guidance in Arabic. |
| `passport_validity_en` | Passport-validity guidance in English. |
| `core_requirements_ar` | Core supporting requirements in Arabic; not necessarily exhaustive. |
| `egypt_named_explicitly` | `نعم` when the cited rule or list explicitly names Egypt; otherwise the record requires the stated rule-basis explanation. |
| `rule_basis_ar` | Short Arabic explanation of how the entry classification was derived. |
| `official_source_url` | Primary government, immigration, embassy or other official source URL used for the core rule. |
| `secondary_source_url` | Supporting secondary or operational source URL when one was retained; blank where none was used. |
| `last_verified` | Date the record was checked, in ISO `YYYY-MM-DD` format. |
| `dataset_version` | Release version shared by the files in this deposit. |
| `editorial_note_ar` | Arabic caveat that helps prevent overstatement or category confusion. |

## Source table

File: `egyptian-passport-sources-2026-v13.csv`

| Field | Meaning |
|---|---|
| `source_id` | Stable source-log identifier within this release. |
| `destination_ar` | Destination associated with the evidence record, in Arabic. |
| `source_title` | Human-readable title of the cited page or document. |
| `source_url` | URL checked for the stated evidence. |
| `evidence_scope_ar` | Arabic description of the particular claim or requirement supported. |
| `source_role_ar` | Arabic classification of the source's evidentiary role. |
| `last_verified` | Date the source was checked, in ISO `YYYY-MM-DD` format. |
| `dataset_version` | Release version shared by the files in this deposit. |

## Interpretation rules

- Empty cells mean the release does not provide a value; they do not imply that no rule or fee exists.
- `last_verified` is an evidence date, not a guarantee that the rule remains unchanged.
- Entry classifications are not interchangeable. Visa exemption, visa on arrival, eVisa and electronic travel authorisation create different traveller actions.
- Admission and boarding remain subject to current official rules and the decisions of carriers and border authorities.
- This release covers eight selected routes and must not be represented as a worldwide passport ranking or a complete list of destinations.
