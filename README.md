# UK Bank and Building Society Email Readiness Index, 2026-12

The public email records (MX, SPF, DMARC, with DKIM, BIMI, MTA-STS and TLS-RPT reported) of every bank and building society on the Prudential Regulation Authority's lists, read from DNS and graded A to F.

- **Canonical page:** https://roimaxi.com/research/uk-bank-email-readiness-index
- **Publisher:** ROI Maximizer (https://roimaxi.com)
- **Edition:** 2026-12 (the first)
- **PRA lists:** as at 1 December 2026, downloaded 9 December 2026
- **Records read:** 9 December 2026
- **Published on the canonical page:** 9 December 2026. This repository copy: 11 December 2026
- **Licence:** CC BY 4.0 (see `LICENSE`)
- **Also on:** Hugging Face, https://huggingface.co/datasets/muhalaa/uk-bank-email-readiness-index ; Kaggle, https://www.kaggle.com/datasets/moealhosni/uk-bank-email-readiness-index-2026-12
- **Sister datasets:** the same checks on US banks (https://github.com/muhalaa/us-bank-email-readiness-index) and US credit unions (https://github.com/muhalaa/us-credit-union-email-readiness-index)

Each firm also has its own page on roimaxi.com with the records as published.

## What is in it

| File | Rows | What it is |
|---|---|---|
| `data/uk-bank-email-readiness-index.csv` | 319 | Every firm on the PRA's list of banks and list of building societies, one row each: FRN, type, domain, how the domain was found, grade and each check's result. 317 graded, 2 listed with the reason they were not. |
| `data/uk-bank-email-readiness-by-type.csv` | 5 | Totals by type: UK-incorporated banks, building societies, UK branches of overseas banks, all UK-incorporated firms, and every firm on the lists. No firm is named. |

The data is about regulated firms and their public DNS records. It contains no personal data: no names of people, no email addresses, no contact details.

## Headline figures (2026-12)

The 186 banks and building societies incorporated in the UK (records read 9 December 2026):

| Reading | UK-incorporated (186) | Banks (144) | Building societies (42) | UK branches of overseas banks (131) |
|---|---|---|---|---|
| Grade A | 70.4% | 74.3% | 57.1% | 64.1% |
| Grade D or F | 8.1% | 9% | 4.8% | 22.1% |
| DMARC p=reject | 62.4% | 64.6% | 54.8% | 58% |
| Enforcing DMARC (quarantine or reject) | 81.7% | 84% | 73.8% | 76.3% |
| No DMARC record | 3.8% | 4.2% | 2.4% | 12.2% |
| SPF over 10 lookups | 4.8% | 3.5% | 9.5% | 0.8% |
| DKIM key on 10 common selectors | 64.5% | 63.9% | 66.7% | 47.3% |

Compared with every FDIC-insured US bank with a website (4,122 graded, read 9 November 2026 by the same code): 60.8% grade A and 72.4% enforcing DMARC.

## Method

**The population.** The Bank of England's lists of firms the PRA regulates (https://www.bankofengland.co.uk/prudential-regulation/authorisations/which-firms-does-the-pra-regulate): the list of banks and the list of building societies, both "as at 1 December 2026", downloaded on 9 December 2026. The bank list has four sections: banks incorporated in the UK; banks incorporated outside the UK with a UK branch; banks incorporated in Gibraltar with a UK branch or service; and EEA banks with a UK branch in supervised run-off. The first is `bank` here; the other three are `overseas_branch`.

**The domain.** The website field on each firm's FCA Financial Services Register page, read on 9 December 2026 by searching the register for the firm reference number (FRN). Where the register gives no website, or a dead one, the domain was found by hand on the firm's or its group's own site, and the source is recorded in `domain_source`. Where the register's address redirects to another domain, the landing domain is graded (7 firms; the register's domain is kept in `register_website_domain`). 19 mappings are medium confidence (named on a group site, or a register host that does not resolve). 20 domains are shared by two or more firms (a ring-fenced bank and its parent, or a UK subsidiary and its parent's branch); each firm is a row and the domain is read once.

**Coverage.** 319 firms on the lists (145 UK banks, 42 building societies, 132 overseas branches); 317 graded. 2 were not, and are listed with `excluded_reason`: VTB Capital plc and Intesa Sanpaolo Wealth Management SA.

**The checks.** The same code as the free email setup checker at https://roimaxi.com/tools/email-setup-checker and the US bank and credit union indexes: MX records; the SPF record with its includes followed and its DNS lookups counted against the limit of 10 in RFC 7208; the DMARC record, parsed for `p=`, `sp=`, `pct=` and `rua=`; DKIM keys looked for on 10 common selectors (google, selector1, selector2, default, k1, s1, s2, resend, mail, dkim). MX, SPF and DMARC are graded. DKIM, BIMI (`default._bimi`), MTA-STS (the `_mta-sts` record, then the mode in the policy file) and TLS-RPT (`_smtp._tls`) are reported only.

**DNS.** Cloudflare DNS-over-HTTPS (`cloudflare-dns.com`), with Google DNS-over-HTTPS (`dns.google`) as the fallback, read on 9 December 2026.

## How grades are computed

MX, SPF and DMARC each end in pass, warn or fail. The grade is capped by the worst findings, never averaged:

| Grade | Rule | Meaning |
|---|---|---|
| A | no fail, no warn | Nothing in the records will stop mail |
| B | one warn | One setting does less than it seems to |
| C | two or more warns | Two settings do less than they seem to |
| D | one fail | One required record is missing or broken |
| F | two or more fails | Two or more essentials are missing or broken |

DMARC at `p=none` is a warning; a missing DMARC record or a missing MX record is a fail.

## Columns

### `uk-bank-email-readiness-index.csv`

| Column | Description |
|---|---|
| `edition` | Edition of the index, `2026-12`. |
| `pra_list_as_at` | Date of the PRA lists used: `01 December 2026`. |
| `type` | `bank` (incorporated in the UK), `building_society`, or `overseas_branch` (a UK branch of a bank incorporated outside the UK, including Gibraltar and EEA run-off). |
| `pra_section` | Section of the PRA list: `uk`, `building_society`, `overseas`, `gibraltar`, `eea_sro`. |
| `firm` | Firm name as on the FCA Register. |
| `pra_name` | Firm name as written on the PRA list. |
| `frn` | FCA firm reference number. |
| `lei` | Legal Entity Identifier, where given. |
| `domain` | The registrable domain that was checked. |
| `register_website_domain` | The FCA Register's website domain, filled only when it redirects to the checked domain. |
| `domain_source` | How the domain was found: the FCA Register website field (with the value as written), or a hand-found source. |
| `domain_confidence` | `high` (the register's website, or a site showing the firm's FRN), `medium` (identified by name on the firm's or group's site, or a register host that does not resolve), or `excluded`. |
| `frn_on_homepage` | `yes` when the firm's FRN appeared in its homepage HTML. |
| `excluded_reason` | Why the firm was not graded. Empty when graded. |
| `grade` | A, B, C, D or F. Empty when not graded. |
| `mx_state`, `spf_state`, `dmarc_state` | Each check's result: pass, warn or fail (MX: pass or fail). |
| `mx_provider` | Inbound mail provider inferred from MX host names only: microsoft, google, proofpoint, mimecast, barracuda, cisco, self (MX hosts under the firm's own domain), other, none (no MX). |
| `spf_lookups` | Estimated DNS lookups needed to evaluate the SPF record. |
| `spf_all` | How the SPF record ends: `-all`, `~all`, `?all`. Empty when there is no `all` or no record. |
| `spf_over_limit` | `yes` when the estimated lookup count is over 10. |
| `dmarc_policy` | DMARC `p=` value: reject, quarantine, none; `missing` when there is no record. |
| `dmarc_sp` | DMARC `sp=` (subdomain policy) when set. |
| `dmarc_pct` | DMARC `pct=` when set. Empty means not set, which DMARC reads as 100. |
| `dmarc_rua` | `yes` when the record asks for aggregate reports (`rua=`). |
| `dkim_selectors_found` | Space-separated list of the 10 common selectors on which a DKIM key was found. Empty is not proof that there is no DKIM. |
| `bimi`, `bimi_vmc` | A BIMI record at the default selector; and whether it points to a mark certificate (VMC). |
| `mta_sts_txt`, `mta_sts_mode` | An `_mta-sts` TXT record; and the mode in the policy file (`enforce`, `testing`) when it could be read. |
| `tls_rpt` | An `_smtp._tls` TXT record. |
| `checked` | Date the records were read (YYYY-MM-DD). |
| `fca_register` | The firm's page on the FCA Register. |

### `uk-bank-email-readiness-by-type.csv`

One row per group. Shares (`_pct`) are percentages of graded firms, to one decimal place.

| Column | Description |
|---|---|
| `edition`, `checked` | Edition; date the records were read. |
| `group` | Banks incorporated in the UK; building societies; UK branches of overseas banks; all UK-incorporated firms; every firm on the PRA lists. |
| `firms_on_pra_list`, `excluded_no_domain_or_low_confidence`, `graded`, `not_graded_with_domain` | Firms on the lists; left out for no domain or a low-confidence domain; graded; mapped but not graded. |
| `grade_a` ... `grade_f`, `grade_a_pct`, `grade_d_or_f_pct` | Count at each grade; share at A; share at D or F. |
| `dmarc_reject`, `dmarc_quarantine`, `dmarc_none`, `dmarc_missing`, `dmarc_invalid` | Count by DMARC policy. |
| `dmarc_reject_pct`, `dmarc_enforcing_pct`, `dmarc_not_enforcing_pct`, `dmarc_missing_pct` | Shares by DMARC policy (enforcing = quarantine or reject). |
| `dmarc_pct_under_100` | DMARC records with `pct` below 100. |
| `spf_missing`, `spf_over_limit`, `spf_soft_or_neutral` | No SPF record; over 10 lookups; ending in `~all` or `?all`. |
| `dkim_found`, `dkim_found_pct` | A DKIM key on at least one of 10 common selectors (a lower bound). |
| `bimi`, `bimi_pct`, `bimi_with_vmc` | BIMI record; share; with a mark certificate. |
| `mta_sts_txt`, `mta_sts_enforce`, `mta_sts_enforce_pct`, `mta_sts_testing` | MTA-STS record; in enforce mode; share; in testing mode. |
| `tls_rpt`, `tls_rpt_pct` | TLS-RPT record; share. |
| `no_mx_but_dmarc_enforcing` | Web-only domains: no MX record, but DMARC enforcing. |
| `mx_microsoft` ... `mx_none` | Count by inferred inbound mail provider. |

## Limitations

- **Web-only domains grade D.** No MX record is a fail, the same rule as the US indexes, so grades stay comparable. Some firms' primary web domains receive no mail but publish SPF and an enforcing DMARC policy. 8 of the 15 UK-incorporated firms graded D or F are such domains; among overseas branches, 13 of 29. Their staff mail runs on other domains, which this index does not read.
- **One domain per firm.** A bank may send from other domains (a brand, a mailing subdomain, a group domain). The grade is of the primary web domain only. The PRA list is of authorised firms, not brands.
- **Overseas branches** are graded on a group domain the UK branch does not control, and are reported apart from the UK headline.
- **DKIM is a lower bound.** A firm that signs with a private selector, as Mimecast and Proofpoint customers usually do, shows as not found. BIMI is read only at the default selector.
- **The register can lag the PRA list.** The register's website field is filled in by firms and can be out of date.
- **Read dates differ** between the UK index (9 December 2026) and the US readings it is compared with (9 and 4 November 2026).
- A grade is a snapshot of public DNS on 9 December 2026. It says nothing about a firm's IT security beyond these records, or about its service.

## Corrections

A firm whose records have changed can ask for a re-check through the canonical page or by opening an issue on this repository.

## How to cite

> ROI Maximizer. *UK Bank and Building Society Email Readiness Index*, edition 2026-12, records read 9 December 2026. https://roimaxi.com/research/uk-bank-email-readiness-index

BibTeX:

```bibtex
@misc{roimaxi_uk_bank_email_readiness_2026_12,
  author       = {{ROI Maximizer}},
  title        = {UK Bank and Building Society Email Readiness Index, 2026-12},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://roimaxi.com/research/uk-bank-email-readiness-index}},
  note         = {Dataset, CC BY 4.0. Mirror: https://github.com/muhalaa/uk-bank-email-readiness-index}
}
```

`CITATION.cff` holds the same citation in machine-readable form.

## Licence

Data released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may share and adapt it for any purpose, including commercial use, as long as you credit ROI Maximizer and link to https://roimaxi.com/research/uk-bank-email-readiness-index. Full text in `LICENSE`.

The firm lists come from the Bank of England (PRA) and the FCA Financial Services Register. The DNS records are public.
