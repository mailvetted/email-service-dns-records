# SPF and DKIM records of email services

[![Update data](https://github.com/mailvetted/email-service-dns-records/actions/workflows/update-data.yml/badge.svg)](https://github.com/mailvetted/email-service-dns-records/actions/workflows/update-data.yml)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-blue)](LICENSE-DATA)

What to put in DNS for Google Workspace, Microsoft 365, Mailchimp, SendGrid, Amazon SES, HubSpot and dozens more,
as machine-readable data.

- **SPF:** the `include:` each service needs, and **how many of your 10 SPF DNS lookups it costs**, measured live
  every day (includes nest, and providers change them without notice).
- **DKIM:** the exact records (names, types, targets), selectors and where to find them in each service's panel,
  each with a link to the service's own documentation and the date we checked it.

## Files

| File | What's inside |
| --- | --- |
| [`data/spf-services.json`](data/spf-services.json) | Service, category, SPF include, DNS lookups, IPv4/IPv6 ranges, regional variants, return-path behaviour |
| [`data/spf-services.csv`](data/spf-services.csv) | Same, flat, for spreadsheets |
| [`data/dkim-services.json`](data/dkim-services.json) | DKIM records, selectors, CNAME target suffix, key size, alignment, docs links, check date |

`return_path` tells you whether the include actually helps DMARC:
`you` = mail leaves from your domain, SPF aligns · `own` = the service uses its own bounce domain, DMARC passes via
DKIM · `none` = no include needed.

Placeholders in DKIM values look like `<your-domain-with-dashes>` or `<selector>`; the service shows you the real
value.

## Ideas

- Warn users before their SPF record goes over the 10-lookup limit when they add a service.
- Build a "which services send as my domain?" checker from the include list.
- Pre-fill DNS instructions in your onboarding.

## Human-readable version

Per-service pages with step-by-step setup and a live checker:
[SPF records](https://mailvetted.com/spf-records) · [DKIM setup](https://mailvetted.com/dkim-setup).
Check your own domain's SPF, DKIM and DMARC with the free
[email domain grader](https://mailvetted.com/tools/email-domain-grader).

## Updates and corrections

A GitHub Action pulls the data from [mailvetted.com/open-data](https://mailvetted.com/open-data) daily. Services
change their setup; if something is out of date, [open an issue](../../issues) with a link to the service's docs.

## License

Data: [CC BY 4.0](LICENSE-DATA). Please credit "Mailvetted (mailvetted.com)".
