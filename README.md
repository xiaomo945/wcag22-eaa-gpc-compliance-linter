# WCAG 2.2, EAA & GPC Privacy Linter (Open VSX, VS Code & GitHub Action)

![WCAG 2.2, EAA & GPC Privacy Linter Preview](https://raw.githubusercontent.com/xiaomo945/wcag22-eaa-gpc-compliance-linter/main/media/wcag22-eaa-gpc-readme-1200x627.png)

- **Install on VS Code Marketplace**: [marketplace.visualstudio.com/items?itemName=flyinghippo.wcag22-eaa-gpc-compliance-linter](https://marketplace.visualstudio.com/items?itemName=flyinghippo.wcag22-eaa-gpc-compliance-linter)
- **Install on Open VSX (Cursor / Windsurf / VSCodium)**: [open-vsx.org/extension/flyinghippo/wcag22-eaa-gpc-compliance-linter](https://open-vsx.org/extension/flyinghippo/wcag22-eaa-gpc-compliance-linter)
- **GitHub Marketplace Action**: [github.com/marketplace/actions/wcag-2-2-aa-eu-eaa-us-gpc-compliance-linter](https://github.com/marketplace/actions/wcag-2-2-aa-eu-eaa-us-gpc-compliance-linter)
- **Free Companion Web Tool**: [tryouraitools.com/tools/wcag-overlay-risk-gpc-speed-checker/](https://tryouraitools.com/tools/wcag-overlay-risk-gpc-speed-checker/?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc)

```bash
code --install-extension flyinghippo.wcag22-eaa-gpc-compliance-linter
```


Audit **WCAG 2.2 AA**, **EU European Accessibility Act (EAA)** overlay risks, and **US State Global Privacy Control (`Sec-GPC`)** opt-out gaps directly inside Cursor, Windsurf, VSCodium, and VS Code with **100% local zero-upload static scanning**. Company card friendly: instant Creem PDF/VAT receipt for 60-second expense reimbursement.

| Tier | Capabilities Included | Price | Instant Action (Company Card VAT Receipt) |
| :--- | :--- | :---: | :--- |
| **Free Local + 2/day per IP Live GPC** | Unlimited WCAG 2.2 AA, EAA overlay & `Sec-GPC` code scan + **Free Online Web Checker** | `$0` | [Free Web Checker](https://tryouraitools.com/tools/wcag-overlay-risk-gpc-speed-checker/?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc) |
| **30-Day Solo API Pass** | **1,000 live `Sec-GPC` URL & `gpc.json` checks/30d** (one-time, zero auto-renew) | **`$9` / 30d** | [Get $9 30d Solo Pass via Creem](https://www.creem.io/product/prod_2yrRHr0OZdowtBmDmryynL?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc) |
| **90-Day Team Pass (Up to 5 Devs)** | **15,000 shared live checks/90d** across all Track B compliance gateways (one-time, zero auto-renew, single VAT receipt) | **`$49` / 90d** | [Get $49 Team Pass (5 Devs)](https://www.creem.io/product/prod_1CENIyBiLdpYRZkObnGTce?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc) |
| **2027 ADA/WCAG & GPC Vault** | Full source-code remediation vault (`DP-14`, `40%` off with `EARLY2027`) + 2027 Starter Pack (`$9`) | **`$9 - $39`** | [Get DP-14 Vault ($39)](https://www.creem.io/product/prod_6hElfFz23ep6kLqpktwaxE?discount_code=EARLY2027) · [Starter Pack ($9)](https://www.creem.io/product/prod_4PLpRylHKkJvatLkeJQiUX?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc) |

> **60-Second Expense Approval**: Run `WCAG 2.2 / EAA / GPC: Copy 60s Manager Expense Note (PDF/VAT Receipt)` in Command Palette.

## Why This Linter?

Most accessibility plugins check basic HTML tags only. This extension combines **source-code WCAG 2.2 AA + EU EAA overlay-trap detection** with **US State Privacy Global Privacy Control (`Sec-GPC` / `navigator.globalPrivacyControl`)** auditing in one zero-telemetry workflow:

| Rule Code | Severity | Standard | What It Catches |
| :--- | :---: | :--- | :--- |
| `WCAG_247_OUTLINE_NONE` | CRITICAL | WCAG 2.2 AA SC 2.4.7 / 2.4.11 | `outline: none` / `outline: 0` without a visible `:focus-visible` or `box-shadow` focus ring |
| `EAA_ACCESSIBILITY_OVERLAY_RISK` | CRITICAL | EU EAA & US ADA / FTC | Third-party overlay widgets (`accessiBe`, `UserWay`, `AudioEye`, `EqualWeb`) that fail source-code audits |
| `WCAG_111_IMG_MISSING_ALT` | HIGH | WCAG 2.2 AA SC 1.1.1 / EU EAA | `<img>` tags missing `alt=` (with 1-click Quick Fix) |
| `WCAG_131_INPUT_NO_LABEL` | HIGH | WCAG 2.2 AA SC 1.3.1 & 3.3.2 | Form `<input>` fields missing `<label for>`, `aria-label`, or `aria-labelledby` (with 1-click Quick Fix) |
| `WCAG_412_CLICKABLE_NON_INTERACTIVE` | HIGH | WCAG 2.2 AA SC 2.1.1 & 4.1.2 | Clickable `<div>` / `<span>` elements missing semantic `role` and keyboard `tabIndex` |
| `US_GPC_MISSING_SIGNAL_CHECK` | HIGH | CCPA/CPRA, CO, CT, NJ, DE | Ad/analytics trackers (`gtag`, `fbq`, GTM) initialized without checking `navigator.globalPrivacyControl` / `Sec-GPC` |
| `WCAG_258_SMALL_TAP_TARGET` | WARN | WCAG 2.2 AA SC 2.5.8 | Interactive buttons/links sized below `24px` target minimum |

## Optional Live URL Sec-GPC Verification (Explicit Opt-In)

100% of editor linting runs offline on your machine. When you explicitly run **`WCAG 2.2 / EAA / GPC: Verify Live URL Sec-GPC & gpc.json (2 Free/Day per IP)`**, only the public URL you type is sent to `https://einvoice-api.tryouraitools.com/v1/validate/sec-gpc` to inspect live `Sec-GPC: 1` honoring and `/.well-known/gpc.json`.

- **Free Tier**: 2 free calls/day per IP (no signup required)
- **$9 30-Day Solo Pass**: 1,000 live checks across Sec-GPC & EU E-Invoice APIs (one-time, zero auto-renew). Paste your `ch_...` Creem checkout ID into **`WCAG 2.2 / EAA / GPC: Activate $9 API Pass`** for instant 1-step activation.
- **$49 90-Day Team Pass (Up to 5 Devs)**: 15,000 shared checks across all Track B gateways (one-time, zero auto-renew, single VAT receipt).

## Companion GitHub Action (Free CI Gate)

```yaml
- uses: xiaomo945/wcag22-eaa-gpc-compliance-linter@v1
  with:
    path: '.'
    fail-on: 'critical'
    min-target-px: '24'
```

## Related Compliance Toolkits
- **Full 2027 Developer & Compliance Toolkit Catalog**: [tryouraitools.com/kit/](https://tryouraitools.com/kit/?utm_source=github&utm_medium=readme&utm_campaign=wcag_eaa_gpc)

## Feedback & Reviews

Found a real issue caught before CI/prod? Please [leave a quick review on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=flyinghippo.wcag22-eaa-gpc-compliance-linter&ssr=false#review-details) (or open a GitHub issue) so we can prioritize new checks.
