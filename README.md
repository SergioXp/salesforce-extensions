# Salesforce Extensions

Public hub for four small Chrome extensions for Salesforce: **AuditLens**, **FastSalesforce**,
**DupeLens** and **AccessLens**. It hosts the landing page and the centralized privacy policies used in
the Chrome Web Store listings.

- **Site:** https://sergioxp.github.io/salesforce-extensions/
- **Source of the site:** [`docs/`](docs/)
- **Contact:** sergiogonzalezhidalgo@gmail.com

> Independent project. Not affiliated with, sponsored or endorsed by Salesforce, Inc. “Salesforce” is a
> trademark of Salesforce, Inc.

## Extensions

| Extension | What it does | Status | Chrome Web Store |
| --- | --- | --- | --- |
| **AuditLens** | Reads the Salesforce Setup Audit Trail: what changed, who did it and when, with filters, diffs, alerts and export. | Published | [Listing](https://chromewebstore.google.com/detail/auditlens-%E2%80%94-salesforce-au/bdeekaoecfeoecolkdbmgdmkjngmghnc) |
| **FastSalesforce** | Setup shortcuts in the Lightning header plus a sharing inspector: who sees a record, why, field permissions, rules and comparison. | Published | [Listing](https://chromewebstore.google.com/detail/fastsalesforce/lhaaiaigdddccindojgiohffdnkakeec) |
| **DupeLens** | Finds duplicates that already exist in any Salesforce object and groupable field, without merging or deleting anything. | Published | [Listing](https://chromewebstore.google.com/detail/dupelens-%E2%80%94-find-duplicate/cidkhaalinpccnhhiaidgljkbomlnppg) |
| **AccessLens** | Compares two Salesforce users' access and exports an equalisation plan as Inspector CSV and anonymous Apex. | Private repo, not published yet | — |

All four are **read-only**, use the Salesforce session already open in the browser, have **no backend,
no accounts, no analytics and no telemetry**, and keep their local data in the browser.

## Privacy policies

The Chrome Web Store requires a public, stable privacy-policy URL for each extension. These are the
centralized pages (Spanish and English on the same page):

- **AuditLens:** https://sergioxp.github.io/salesforce-extensions/privacy/auditlens.html
- **FastSalesforce:** https://sergioxp.github.io/salesforce-extensions/privacy/fastsalesforce.html
- **DupeLens:** https://sergioxp.github.io/salesforce-extensions/privacy/dupelens.html
- **AccessLens:** https://sergioxp.github.io/salesforce-extensions/privacy/accesslens.html

Each extension also has a detail page with a full explanation and screenshot gallery:

- https://sergioxp.github.io/salesforce-extensions/extensions/auditlens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/fastsalesforce.html
- https://sergioxp.github.io/salesforce-extensions/extensions/dupelens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/accesslens.html

Use the matching URL as the **Privacy policy URL** in each Chrome Web Store listing. The pages are
static, public and do not depend on JavaScript.

## Repository layout

```text
salesforce-extensions/
├── README.md
└── docs/                       GitHub Pages root
    ├── index.html              landing: the four extensions
    ├── extensions/
    │   ├── auditlens.html      detail page + screenshot gallery
    │   ├── fastsalesforce.html
    │   ├── dupelens.html
    │   └── accesslens.html
    ├── assets/
    │   ├── site.css
    │   ├── site.js             ES/EN switch on the landing page
    │   ├── auditlens.png
    │   ├── fastsalesforce.png
    │   ├── dupelens.png
    │   ├── accesslens.png
    │   └── screenshots/        one folder per extension
    └── privacy/
        ├── auditlens.html
        ├── fastsalesforce.html
        ├── dupelens.html
        └── accesslens.html
```

## Local preview

There is no build step. Serve `docs/` with any static server and open the root:

```bash
cd salesforce-extensions
python3 -m http.server 8080 --directory docs
# http://127.0.0.1:8080/
```

## Publishing

GitHub Pages is configured to deploy from the `main` branch, `/docs` folder. Every push to `main`
that changes `docs/` republishes the site.

The page has no server-side code, no cookies, no external fonts and no third-party scripts. The only
JavaScript is the optional ES/EN switch; both languages are present in the HTML.