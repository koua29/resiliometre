# Résiliomètre

<p align="center">🇺🇸 <a href="README.md">English</a> · 🇫🇷 <b>Français</b></p>

**Évaluez la résilience numérique de votre organisation selon le référentiel IRN de l'aDRI, dans un seul fichier HTML : sans serveur, sans compte, sans installation.**

Le Résiliomètre est un outil autonome pour conduire des campagnes d'évaluation de l'*Indice de Résilience Numérique* (IRN) :
notation des critères, justifications, score global, score par pilier, radar et synthèse imprimable en PDF.
Toutes les données restent dans votre navigateur. L'interface est en français.

👉 **Essayer en ligne : https://koua29.github.io/resiliometre/**, ou téléchargez `index.html` et ouvrez-le dans votre navigateur.

![Synthèse d'une campagne fictive](docs/synthese.png)

## Fonctionnalités

- **Référentiel officiel toujours à jour** : le bouton « Vérifier / Mettre à jour » interroge directement le dépôt public de l'aDRI sur GitLab, télécharge `Référentiel_IRN_vX.Y.xlsx`, le convertit et le contrôle dans le navigateur. Import manuel possible (glisser-déposer du `.xlsx`). Version, commit et empreinte SHA-256 conservés.
- **Campagnes** : notation en 5 niveaux (N.C., NR, Intention, Moyen, Résultat), justification par critère, statuts Brouillon / Validé / Archivé, duplication. Chaque campagne garde la version du référentiel avec laquelle elle a été notée.
- **Actifs numériques** (facultatif) : chaque actif est noté séparément ; la note du système d'information est la moyenne géométrique des actifs, pondérée par leur criticité.
- **Synthèse** : score IRN, niveau de risque, lecture rapide, radar, scores par pilier et par portée, détail des réponses, impression / PDF.
- **Sauvegarde JSON** : export d'une campagne ou de tout l'espace (référentiel inclus), rechargement par glisser-déposer, avec choix remplacer / dupliquer / ignorer.
- **Compatible OpenIRN** : importe les exports JSON de l'application [OpenIRN](https://github.com/archoad/OpenIRN) et sait exporter dans ce format.

![Notation des critères](docs/evaluation.png)

## Utilisation

1. Ouvrez la page (en ligne ou `index.html` en local) dans un navigateur récent (Chrome, Edge, Firefox, Safari 16.4+).
2. Onglet **Référentiel** → « Vérifier la dernière version » → « Mettre à jour ».
3. Onglet **Campagnes** → « Nouvelle campagne », puis notez les critères pilier par pilier.
4. **Synthèse** → « Imprimer / PDF » ou « Exporter JSON ».

> ⚠️ Les données sont stockées dans le navigateur (localStorage). Vider les données du site ou changer de navigateur les efface : **exportez régulièrement une sauvegarde JSON** (onglet Sauvegarde).

## Méthode de calcul

Barème : NR = 10, Intention = 25, Moyen = 50, Résultat = 95. **N.C.** est exclu du score mais compte dans la complétude.

- **Sans actif** : chaque score (global, pilier, portée) est la moyenne des critères notés.
- **Avec actifs** : pré-score de chaque actif *E* = moyenne géométrique de ses scores de piliers ; score du SI = `EXP(SOMME(D × LN(E)) ÷ SOMME(D))`, avec *D* la criticité de l'actif (1 à 4).

Les lectures de risque sont : 80–100 faible, 60–79 modéré, 40–59 haut, 0–39 critique. Le calcul reprend celui d'OpenIRN v1.6.0. Il a été vérifié à l'identique sur une campagne de test : mêmes scores par pilier et même score global.

## Confidentialité

- Aucun serveur, aucun compte, aucune télémétrie, aucune dépendance externe : tout le code est dans `index.html`.
- Seul échange réseau : la vérification / le téléchargement du référentiel sur `gitlab.com`, à votre demande.

## Architecture

Un unique fichier HTML/CSS/JavaScript sans bibliothèque. Le classeur `.xlsx` est lu avec les fonctions natives du navigateur (`DecompressionStream` + `DOMParser`) ; la conversion reprend à l'identique celle du serveur OpenIRN.

## Licences et avertissement

- **Code** : GPL-3.0-or-later, voir [LICENSE](LICENSE). La méthode de calcul et la lecture du référentiel sont adaptées d'[OpenIRN](https://github.com/archoad/OpenIRN) (GPL-3.0-or-later).
- **Référentiel IRN** : © aDRI (Association for Digital Resilience Initiative), licence **CC BY-NC-ND 4.0**. Il n'est **pas** inclus dans ce dépôt : il est téléchargé tel quel depuis la [source officielle](https://gitlab.com/digitalresilienceinitiative/adri-irn).
- Le Résiliomètre est un **outil indépendant** : il n'est ni édité ni approuvé par l'aDRI ni par le projet OpenIRN, et ne délivre aucune certification.

## 🔐 Outils de sécurité et de résilience

*Liens partenaires Amazon : si vous achetez via ces liens, le projet touche une petite commission, sans surcoût pour vous.*

<table>
<tr>
<td align="center" width="33%">
  <a href="https://www.amazon.fr/dp/B0BVNRXFHT?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl"><img src="assets/amazon-B0BVNRXFHT.jpg" width="200" alt="Yubico Security Key C NFC"></a><br>
  <b><a href="https://www.amazon.fr/dp/B0BVNRXFHT?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl">Yubico Security Key C NFC</a></b><br><sub>Clé FIDO2 / passkeys (USB-C + NFC)</sub>
</td>
<td align="center" width="33%">
  <a href="https://www.amazon.fr/dp/B007JGB0EI?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl"><img src="assets/amazon-B007JGB0EI.jpg" width="200" alt="Apricorn Aegis Padlock 1 To"></a><br>
  <b><a href="https://www.amazon.fr/dp/B007JGB0EI?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl">Apricorn Aegis Padlock 1 To</a></b><br><sub>Disque chiffré AES 256 bits, code PIN</sub>
</td>
<td align="center" width="33%">
  <a href="https://www.amazon.fr/dp/212465943X?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl"><img src="assets/amazon-212465943X.jpg" width="200" alt="Plan de continuité des activités"></a><br>
  <b><a href="https://www.amazon.fr/dp/212465943X?linkCode=ll2&tag=koua29-21&ref_=as_li_ss_tl">Plan de continuité des activités</a></b><br><sub>Méthode et outils de gestion de crise</sub>
</td>
</tr>
</table>

<sub>En tant que Partenaire Amazon, je réalise un bénéfice sur les achats remplissant les conditions requises. · As an Amazon Associate I earn from qualifying purchases.</sub>

## ☕ Offrez-moi un café

Ce projet est gratuit et open source. S'il vous est utile, vous pouvez me remercier
en m'offrant un café — il suffit de scanner ce QR code PayPal. Merci beaucoup ! 🙏

<p align="center">
  <img src="docs/paypal-qr.png" alt="QR code PayPal pour offrir un café" width="220" />
</p>
