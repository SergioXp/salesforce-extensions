# Salesforce Extensions

Public hub for seven Salesforce extensions: **Lens Suite**, **AuditLens**, **FastSalesforce**, **ShareLens**,
**DupeLens**, **AccessLens** and **ContainerLens**. It hosts the landing page and the centralized privacy
policies used in the Chrome Web Store and AMO listings. All of them ship Chromium and Gecko builds;
ContainerLens adds Firefox/Zen containers on top of the account launcher.

- **Site:** https://sergioxp.github.io/salesforce-extensions/
- **Source of the site:** [`docs/`](docs/)
- **Contact:** sergiogonzalezhidalgo@gmail.com

> Independent project. Not affiliated with, sponsored or endorsed by Salesforce, Inc. “Salesforce” is a
> trademark of Salesforce, Inc.

## Extensions

| Extension | What it does | Status | Chrome Web Store | Firefox (AMO) |
| --- | --- | --- | --- | --- |
| **AuditLens** | Reads the Salesforce Setup Audit Trail: what changed, who did it and when, with filters, diffs, alerts and export. | Published | — (no public listing) | [1.3.7 published](https://addons.mozilla.org/es-ES/firefox/addon/auditlens/) |
| **FastSalesforce** | Setup shortcuts in the Lightning header plus a sharing inspector: who sees a record, why, field permissions, rules and comparison. | Published | [Listing](https://chromewebstore.google.com/detail/fastsalesforce-%E2%80%94-setup-sh/lhaaiaigdddccindojgiohffdnkakeec) | [5.2.8 published](https://addons.mozilla.org/es-ES/firefox/addon/fastsalesforce/) |
| **Lens Suite** | Five admin tools in one hub: sharing, Setup shortcuts, access comparison, Setup Audit Trail and duplicates. | 1.1.0 published · 1.1.2 packaged | [Listing](https://chromewebstore.google.com/detail/lens-suite-%E2%80%94-salesforce-a/jjcbaobegbfnjdbmallpmhdgbmhodecd) | [1.1.2 published](https://addons.mozilla.org/es-ES/firefox/addon/lens-suite/) |
| **ShareLens** | The Sharing module of Lens Suite as a standalone extension: effective access, rules, field permissions and comparison. | 1.1.2 published | Draft 1.0.0 | [1.1.2 published](https://addons.mozilla.org/es-ES/firefox/addon/sharelens-salesforce-sharing/) |
| **DupeLens** | Finds duplicates that already exist in any Salesforce object and groupable field, without merging or deleting anything. | Published | — (no public listing) | [1.0.6 published](https://addons.mozilla.org/es-ES/firefox/addon/dupelens/) |
| **AccessLens** | Compares two Salesforce users' access and exports an equalisation plan as Inspector CSV and anonymous Apex. | Temporarily on AMO only (1.3.2, migration notice) · archived Chrome draft, never published | — (archived draft 1.0.0) | [1.3.2 (temporary)](https://addons.mozilla.org/es-ES/firefox/addon/accesslens-salesforce/) |
| **ContainerLens** | Salesforce accounts by project with one-click login; on Firefox/Zen it also asks which container each tab opens in and signs in inside it. | 1.5.2 published · 1.5.3 packaged | [Listing](https://chromewebstore.google.com/detail/containerlens-%E2%80%94-salesforc/ifanibjbfianmojbchdeabaogbfanglf) | [1.5.3 published](https://addons.mozilla.org/es-ES/firefox/addon/containerlens/) |

The six that query Salesforce are **read-only**, use the session already open in the browser, have **no
backend, no accounts, no analytics and no telemetry**, and keep their local data in the browser.
ContainerLens does not call the Salesforce API at all: it opens the account you pick, posts the login form
you saved (inside its container on Firefox/Zen) and keeps everything local. The Chromium build has no
containers and therefore asks for `storage`, `scripting` and the Salesforce hosts only.

## Privacy policies

The Chrome Web Store requires a public, stable privacy-policy URL for each extension. These are the
centralized pages (Spanish and English on the same page):

- **AuditLens:** https://sergioxp.github.io/salesforce-extensions/privacy/auditlens.html
- **FastSalesforce:** https://sergioxp.github.io/salesforce-extensions/privacy/fastsalesforce.html
- **DupeLens:** https://sergioxp.github.io/salesforce-extensions/privacy/dupelens.html
- **AccessLens:** https://sergioxp.github.io/salesforce-extensions/privacy/accesslens.html
- **ContainerLens:** https://sergioxp.github.io/salesforce-extensions/privacy/containerlens.html
- **Lens Suite (incluye la mención histórica de ShareLens):** https://sergioxp.github.io/salesforce-extensions/privacy/lens.html

Each extension also has a detail page with a full explanation and screenshot gallery:

- https://sergioxp.github.io/salesforce-extensions/extensions/auditlens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/fastsalesforce.html
- https://sergioxp.github.io/salesforce-extensions/extensions/dupelens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/accesslens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/containerlens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/lens.html
- https://sergioxp.github.io/salesforce-extensions/extensions/sharelens.html

Use the matching URL as the **Privacy policy URL** in each Chrome Web Store listing. The pages are
static, public and do not depend on JavaScript.

## Repository layout

```text
salesforce-extensions/
├── README.md
└── docs/                       GitHub Pages root
    ├── index.html              landing: the seven extensions
    ├── extensions/
    │   ├── auditlens.html      detail page + screenshot gallery
    │   ├── fastsalesforce.html
    │   ├── lens.html
    │   ├── sharelens.html
    │   ├── dupelens.html
    │   ├── accesslens.html
    │   └── containerlens.html
    ├── assets/
    │   ├── site.css
    │   ├── site.js             ES/EN switch on the landing page
    │   ├── auditlens.png
    │   ├── fastsalesforce.png
    │   ├── lens.png
    │   ├── sharelens.png
    │   ├── dupelens.png
    │   ├── accesslens.png
    │   ├── containerlens.png
    │   └── screenshots/        one folder per extension
    └── privacy/
        ├── auditlens.html
        ├── fastsalesforce.html
        ├── lens.html
        ├── sharelens.html
        ├── dupelens.html
        ├── accesslens.html
        └── containerlens.html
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