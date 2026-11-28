<p align="center">
  <img src="https://raw.githubusercontent.com/youssbehh/mobyra-releases/main/assets/mobyra-logo.svg" alt="MOBYRA" width="96" />
</p>

<h1 align="center">MOBYRA</h1>
<p align="center"><b>Mobile. Managed. Mastered.</b></p>

<p align="center">
  <a href="https://github.com/youssbehh/mobyra-releases/releases/latest"><b>⬇ Télécharger la dernière version / Download the latest version</b></a>
</p>

---

## 🇫🇷 Français

MOBYRA est un logiciel pour PC qui gère, diagnostique, sauvegarde et répare les smartphones **Android** et **iPhone / iPad**, par câble. Ce dépôt contient uniquement les **fichiers d'installation** ; le code source n'est pas public.

### Ce que fait MOBYRA

- **Diagnostic** : batterie (santé, cycles, historique), stockage, sécurité du téléphone.
- **Fichiers** : transfert PC ↔ téléphone, carte SD, conversion des photos HEIC en JPG.
- **Sauvegarde et restauration** : complète ou sélective, incrémentale, chiffrée, automatique, d'un téléphone à un autre.
- **Récupération** : corbeilles du téléphone, miniatures, et photos/vidéos effacées d'une carte SD ou d'une clé USB.
- **Sécurité** : détection des logiciels espions (stalkerware), publicitaires et applis suspectes ; audit de sécurité.
- **Effacement sécurisé** avant revente, et **certificat de revente**.
- **Applications** : retirer les applis préinstallées inutiles (de façon réversible).
- **Recopie d'écran** Android, outils avancés, préparation de plusieurs téléphones à la fois.

MOBYRA ne contourne jamais les protections antivol (compte Google, Localiser mon iPhone, verrouillages de fabricant). Vos données restent sur votre ordinateur.

### Télécharger

Sur la page [Dernière version](https://github.com/youssbehh/mobyra-releases/releases/latest) :

| Fichier | Pour |
|---|---|
| `MOBYRA_<version>_x64-setup.exe` | Windows 10 / 11 (installateur recommandé) |
| `MOBYRA_<version>_x64_fr-FR.msi` / `…en-US.msi` | Windows, déploiement en entreprise |
| `MOBYRA-companion-<version>.apk` | Appli compagnon Android (transfert sans fil, tests matériels) |
| `SHA256SUMS.txt` | Empreintes pour vérifier les fichiers |

**Vérifier un fichier (Windows PowerShell)** :

```powershell
Get-FileHash .\MOBYRA_<version>_x64-setup.exe -Algorithm SHA256
```

Comparez le résultat avec la ligne correspondante de `SHA256SUMS.txt`.

### Configuration requise

- Windows 10 (64 bits) ou plus récent. Les versions macOS et Linux arriveront plus tard.
- Android : activer le **débogage USB** (MOBYRA explique comment). Les outils Android officiels s'installent depuis MOBYRA.
- iPhone / iPad : l'app **Appareils Apple** (Microsoft Store) doit être installée sur Windows.

---

## 🇬🇧 English

MOBYRA is a desktop app to manage, diagnose, back up and repair **Android** phones and **iPhone / iPad** over a cable. This repository only holds the **installers**; the source code is not public.

### Download

Get the files from the [latest release](https://github.com/youssbehh/mobyra-releases/releases/latest): the Windows installer (`…x64-setup.exe`), MSI packages, the Android companion app (`…apk`) and `SHA256SUMS.txt` to verify them (`Get-FileHash <file> -Algorithm SHA256` in PowerShell).

Requirements: Windows 10/11 64-bit (macOS and Linux later); USB debugging on Android; the Apple Devices app on Windows for iPhone / iPad.

MOBYRA never bypasses anti-theft protections and keeps your data on your computer.

---

© MOBYRA. Tous droits réservés / All rights reserved. Les binaires sont fournis sous les conditions d'utilisation affichées à l'installation.
Liste des logiciels espions : indicateurs publics d'[Échap](https://github.com/AssoEchap/stalkerware-indicators) (CC BY 4.0).
