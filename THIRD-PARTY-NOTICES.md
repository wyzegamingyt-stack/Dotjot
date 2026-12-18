# Mentions des composants tiers / Third-party notices

DotJot. inclut les composants libres ci-dessous, chacun sous sa propre licence.
Le texte complet de chaque licence doit figurer ici (copier le fichier LICENSE de
chaque paquet, dossier `node_modules/<paquet>/`).

| Composant | Licence | Copyright |
|---|---|---|
| Electron + Chromium | MIT (voir LICENSE.electron) et licences Chromium (LICENSES.chromium.html, livré avec l'installateur) | Electron contributors, GitHub Inc. |
| 7z-wasm | à vérifier (7-Zip : LGPL + unRAR restriction) | voir node_modules/7z-wasm |
| jszip | MIT OU GPL-3.0 (double licence, choisir MIT) | Stuart Knightley |
| mammoth | BSD-2-Clause | Michael Williamson |
| pdfjs-dist | Apache-2.0 | Mozilla |
| xlsx (SheetJS) | Apache-2.0 | SheetJS LLC |

Commande pour générer les textes exacts, sur le PC du projet :
    npx license-checker --production --start . --out licences.json
    npx license-checker --production --customPath <modele> --files licences-textes
