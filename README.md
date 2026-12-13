# Orbe

Thème statique pour PS4 en homebrew : fond bleu nuit, orbe lumineux et icônes sobres.

![Aperçu du thème Orbe](Image0/texture/preview.png)

📖 L'histoire de ce thème (et de l'octet qui l'empêchait de s'installer) : [article en français](https://papageeklab.com/fr/carnet/theme-ps4) · [em português](https://papageeklab.com/pt/carnet/theme-ps4) · [in English](https://papageeklab.com/en/carnet/theme-ps4)

## Ce que contient ce dépôt
- `Image0/` : les sources du thème (fonds, icônes, `theme.xml`, `param.sfo`).
- `orbe-theme.gp4` : le projet de paquet pour LibOrbisPkg (PkgTool).
- Le paquet prêt à installer (`.pkg`) se trouve dans les **Releases**.

Aucun fichier de Sony n'est fourni : ni firmware, ni clé, ni outil officiel.

## Installation
1. Il faut une PS4 modifiée avec GoldHEN.
2. Copiez `Orbe-v01.00.pkg` (onglet Releases) dans `/data/pkg` de la console.
3. Installez-le avec le **Package Installer** de GoldHEN.
4. Choisissez le thème dans **Paramètres → Thèmes**.

Vérifiez d'abord l'empreinte du paquet (fichier `.sha256` dans la Release).

## Fabriquer le paquet soi-même
```
PkgTool.Core.exe pkg_build orbe-theme.gp4 sortie
```
Ensuite, il faut corriger le marqueur « IRO tag » de l'en-tête (voir ci-dessous).

### L'astuce du « IRO tag »
LibOrbisPkg écrit bien `IRO_TAG = 2` dans `param.sfo`, mais il laisse `0` dans l'en-tête du paquet, à l'offset `0x98` (4 octets, gros-boutiste). Avec cette valeur, le thème « s'installe » sans aucun message, mais il n'apparaît jamais dans les Paramètres.

Il ne suffit pas de changer cet octet : l'en-tête est protégé par une empreinte et une signature, qu'il faut recalculer.
1. Écrire `00 00 00 02` aux offsets `0x98` à `0x9B`.
2. Calculer le SHA-256 des octets `0x000` à `0xFDF`, puis l'écrire à `0xFE0`.
3. Calculer le SHA-256 des octets `0x000` à `0xFFF`, le chiffrer en RSA-2048 avec `RSAKeyset.PkgDerivedKey3Keyset` de LibOrbisPkg, puis écrire le résultat à `0x1000`.

```csharp
// using LibOrbisPkg.Util;  b = tout le paquet
b[0x98] = 0; b[0x99] = 0; b[0x9A] = 0; b[0x9B] = 2;
Array.Copy(Crypto.Sha256(b.Take(0xFE0).ToArray()), 0, b, 0xFE0, 32);
var sig = Crypto.RSA2048EncryptKey(RSAKeyset.PkgDerivedKey3Keyset.Modulus, Crypto.Sha256(b.Take(0x1000).ToArray()));
Array.Copy(sig, 0, b, 0x1000, 256);
```

Pour vérifier : `PkgTool.Core.exe pkg_validate paquet.pkg` doit afficher `[OK]` pour « PKG Header Digest » et « PKG Header Signature ».

## Licence
Les images et les fichiers du thème sont sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`), Copyright (C) 2026 PapaGeekLab. Vous pouvez le partager et le modifier en citant PapaGeekLab, sous la même licence. La revente est interdite.

Le texte des images utilise la police Gontserrat (SIL Open Font License 1.1). La police n'est pas incluse.

PS4 et PlayStation sont des marques de Sony Interactive Entertainment. Ce projet n'a aucun lien avec Sony.

---

## English
**Orbe** is a static theme for homebrew-enabled PS4 consoles. The source files are in `Image0/`, and the ready-to-install `.pkg` is in Releases (install it with GoldHEN's Package Installer). Tip: LibOrbisPkg leaves the package header's IRO tag (offset `0x98`) at `0`. A theme package needs `2`, otherwise it installs silently and never shows up. After changing it, recompute the header digest (`0xFE0`) and signature (`0x1000`), as shown above. License: CC BY-NC-SA 4.0, © 2026 PapaGeekLab. Not affiliated with Sony. The story behind it: [papageeklab.com/en/carnet/theme-ps4](https://papageeklab.com/en/carnet/theme-ps4).

Un projet [PapaGeekLab](https://papageeklab.com).
