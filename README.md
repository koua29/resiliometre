# Résiliomètre

<p align="center">🇺🇸 <b>English</b> · 🇫🇷 <a href="README.fr.md">Français</a></p>

**Assess your organization's digital resilience against the aDRI IRN framework, in a single HTML file: no server, no account, no install.**

Résiliomètre is a standalone tool for running *Indice de Résilience Numérique* (IRN, Digital Resilience Index) assessment campaigns:
criterion rating, justifications, overall score, per-pillar scores, radar chart and a printable PDF summary.
All data stays in your browser. **The user interface is in French only.**

👉 **Try it online: https://koua29.github.io/resiliometre/**, or download `index.html` and open it in your browser.

![Summary of a fictitious campaign](docs/synthese.png)

## Features

- **Always up-to-date official framework**: the "Vérifier / Mettre à jour" (check / update) button queries the aDRI public GitLab repository directly, downloads `Référentiel_IRN_vX.Y.xlsx`, then converts and validates it in the browser. Manual import is also possible (drag and drop the `.xlsx`). Version, commit and SHA-256 fingerprint are recorded.
- **Campaigns**: 5-level rating (N.C., NR, Intention, Moyen, Résultat), justification per criterion, Draft / Validated / Archived statuses, duplication. Each campaign keeps the framework version it was rated with.
- **Digital assets** (optional): each asset is rated separately; the information system score is the geometric mean of the assets, weighted by their criticality.
- **Summary**: IRN score, risk level, quick reading, radar, scores by pillar and by scope, answer details, print / PDF.
- **JSON backup**: export one campaign or the whole workspace (framework included), reload by drag and drop, with replace / duplicate / skip on conflict.
- **OpenIRN compatible**: imports JSON exports from the [OpenIRN](https://github.com/archoad/OpenIRN) app and can export in that format.

![Rating criteria](docs/evaluation.png)

## Usage

1. Open the page (online, or `index.html` locally) in a recent browser (Chrome, Edge, Firefox, Safari 16.4+).
2. **Référentiel** tab → "Vérifier la dernière version" → "Mettre à jour".
3. **Campagnes** tab → "Nouvelle campagne", then rate the criteria pillar by pillar.
4. **Synthèse** → "Imprimer / PDF" or "Exporter JSON".

> ⚠️ Data is stored in the browser (localStorage). Clearing site data or switching browsers erases it: **export a JSON backup regularly** (Sauvegarde tab).

## Scoring method

Scale: NR = 10, Intention = 25, Moyen = 50, Résultat = 95. **N.C.** (not applicable) is excluded from the score but counts toward completion.

- **Without assets**: every score (overall, pillar, scope) is the mean of the rated criteria.
- **With assets**: each asset's pre-score *E* = geometric mean of its pillar scores; IS score = `EXP(SUM(D × LN(E)) / SUM(D))`, where *D* is the asset criticality (1 to 4).

Risk levels are: 80–100 low, 60–79 moderate, 40–59 high, 0–39 critical. The calculation matches OpenIRN v1.6.0. It was checked against a test campaign and gave identical per-pillar and overall scores.

## Privacy

- No server, no account, no telemetry, no external dependency: all the code is in `index.html`.
- The only network traffic: checking / downloading the framework from `gitlab.com`, when you ask for it.

## Architecture

A single HTML/CSS/JavaScript file with no library. The `.xlsx` workbook is read with native browser APIs (`DecompressionStream` + `DOMParser`); the conversion is identical to the OpenIRN server's.

## Licenses and disclaimer

- **Code**: GPL-3.0-or-later, see [LICENSE](LICENSE). The scoring method and framework parsing are adapted from [OpenIRN](https://github.com/archoad/OpenIRN) (GPL-3.0-or-later).
- **IRN framework**: © aDRI (Association for Digital Resilience Initiative), licensed **CC BY-NC-ND 4.0**. It is **not** included in this repository: it is downloaded unchanged from the [official source](https://gitlab.com/digitalresilienceinitiative/adri-irn).
- Résiliomètre is an **independent tool**: it is neither published nor endorsed by aDRI or the OpenIRN project, and it does not grant any certification.

## 🔐 Security & resilience tools

*Amazon affiliate links (amazon.com): if you buy through these links, the project earns a small commission at no extra cost to you. Hardware and reading for digital resilience and business continuity.*

<table>
<tr>
<td align="center" width="33%">
  <a href="https://www.amazon.com/dp/B0BVNRXFHT?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl"><img src="assets/amazon-B0BVNRXFHT.jpg" width="200" alt="Yubico Security Key C NFC"></a><br>
  <b><a href="https://www.amazon.com/dp/B0BVNRXFHT?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl">Yubico Security Key C NFC</a></b><br><sub>FIDO2 / passkey hardware key (USB-C + NFC)</sub>
</td>
<td align="center" width="33%">
  <a href="https://www.amazon.com/dp/B007JGB0EI?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl"><img src="assets/amazon-B007JGB0EI.jpg" width="200" alt="Apricorn Aegis Padlock 1 TB"></a><br>
  <b><a href="https://www.amazon.com/dp/B007JGB0EI?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl">Apricorn Aegis Padlock 1 TB</a></b><br><sub>Hardware-encrypted (AES 256) backup drive</sub>
</td>
<td align="center" width="33%">
  <a href="https://www.amazon.com/dp/1118326830?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl"><img src="assets/amazon-1118326830.jpg" width="200" alt="Business Continuity For Dummies"></a><br>
  <b><a href="https://www.amazon.com/dp/1118326830?linkCode=ll2&tag=koua29-20&ref_=as_li_ss_tl">Business Continuity For Dummies</a></b><br><sub>Business continuity planning guide</sub>
</td>
</tr>
</table>

<sub>En tant que Partenaire Amazon, je réalise un bénéfice sur les achats remplissant les conditions requises. · As an Amazon Associate I earn from qualifying purchases.</sub>

## ☕ Buy me a coffee

This project is free and open source. If it helps you, you can say thanks
by buying me a coffee — just scan this PayPal QR code. Thank you very much! 🙏

<p align="center">
  <img src="docs/paypal-qr.png" alt="PayPal QR code to buy me a coffee" width="220" />
</p>
