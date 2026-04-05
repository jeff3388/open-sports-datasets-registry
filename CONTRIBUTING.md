# Contributing

This registry indexes openly accessible sports datasets. Contributions should point to real, verifiable datasets that are genuinely available at the listed URL.

## What to Add

- New datasets with direct access URLs (not paywalled without a free tier)
- Updates to existing entries with changed URLs, licenses, or coverage
- Corrections where a listed dataset is no longer available
- Tools or libraries that help access listed datasets

## Entry Format

```markdown
**Dataset Name**
- **URL:** https://...
- **Format:** CSV / JSON / API / XLSX / etc.
- **License:** License name and link
- **Coverage:** What sport, competition, years, and approximate size
- **Features:** Key columns or data points included
- **Notes:** Access requirements, known quality issues, related libraries
```

## Acceptance Criteria

- The URL must resolve and the data must be genuinely accessible
- License must permit at least non-commercial research use
- Coverage and format must be accurately stated
- If access requires registration or application, this must be noted

## What Not to Add

- Paywalled datasets with no free tier or sample
- Datasets requiring NDA without any open sample
- Personal athlete data shared without clear consent
- Links to pirated or unauthorised scrapes of commercial data

## Review Schedule

PRs reviewed quarterly (January, April, July, October). Dead links are fixed on a rolling basis — flag these directly in the PR or as an issue.

---

By contributing, you agree your submission will be licensed [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
