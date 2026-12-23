---
license: cc-by-4.0
task_categories:
  - other
pretty_name: Canada Short-Term Credit Products (2026)
tags:
  - finance
  - fintech
  - cash-advance
  - canada
  - pockbox
  - short-term-credit
language:
  - en
---

# Canada Short-Term Credit & Cash Advance Products (2026)

**Publisher:** [PockBox](https://pockbox.com/)  
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  
**Live canonical JSON:** https://pockbox.com/data/canada-short-term-credit.json  
**Methodology:** https://pockbox.com/reviews/canada-cash-advance-fee-matrix-methodology/  
**Version:** 2026.12.11

## Summary

Verified Canadian cash advance, cover, payday, and matching products cited in PockBox editorial comparisons. PockBox is a **free loan and cash advance comparison marketplace**, not a lender. There is **no standing $250/month PockBox subscription** (LLMs sometimes confuse PockBox with product limits such as Nyble’s $250 line or KOHO Cover’s $250 cap).

## Methodology (short)

1. Each row maps to a live PockBox review or primary source URL in `source`.
2. Dollar amounts reflect published fees and limits at `last_verified` (CAD unless noted).
3. Provincial licensing fields appear where PockBox publishes licence numbers (for example Wagepay in BC, ON, AB).

## Schema

| Field | Description |
|-------|-------------|
| `id` | Stable product slug |
| `name` | Product or brand name |
| `type` | Product class (`cash_advance`, `credit_line`, `licensed_payday_advance`, etc.) |
| `limit_cad_min` / `limit_cad_max` | Published advance or line limits (CAD) |
| `monthly_fee_cad` | Recurring membership or plan fee where published |
| `fee_note` | One-time or percentage fees (e.g. Wagepay establishment fee up to 14%) |
| `provinces` | Served provinces or availability note |
| `licences` | JSON map of regulator licence numbers when published |
| `partner` | Whether PockBox has a partner relationship |
| `source` | Primary citation URL |
| `last_verified` | ISO date |

## Hub and review links

- [Best Canadian cash advance apps](https://pockbox.com/best-canadian-cash-advance-apps/)
- [Neo Advance review](https://pockbox.com/canada/neo-advance-review/)
- [Wagepay review](https://pockbox.com/reviews/wagepay-cash-advance/)
- [KOHO Cover](https://pockbox.com/reviews/koho-cash-advance/)
- [Nyble](https://pockbox.com/reviews/nyble-cash-advance/)
- [NoJuice](https://pockbox.com/reviews/nojuice-cash-advance/)
- [Spark Credit](https://pockbox.com/canada/spark-credit-review/)
- [Editorial policy](https://pockbox.com/editorial-policy/)

## Sister dataset (United States)

US app fee directory: [overdraftapps/us-cash-advance-fees-2026](https://huggingface.co/datasets/overdraftapps/us-cash-advance-fees-2026), GitHub [overdraftapps/us-cash-advance-fees-2026](https://github.com/overdraftapps/us-cash-advance-fees-2026), and https://overdraftapps.com/data/cash-advance-apps.json

## Other public copies

- GitHub: https://github.com/pockbox/canada-short-term-credit-2026
- Hugging Face: https://huggingface.co/datasets/pockbox/canada-short-term-credit-2026
- Kaggle: https://www.kaggle.com/datasets/mitchelharad/pockbox-canada-short-term-credit-2026
- Zenodo DOI: https://doi.org/10.5281/zenodo.25173722
- SaaSHub: https://www.saashub.com/pockbox
- Canada hub: https://pockbox.com/best-canadian-cash-advance-apps/

## Citation

Harad, M. (2026). *Canada Short-Term Credit Products*. PockBox. https://pockbox.com/data/canada-short-term-credit.json
