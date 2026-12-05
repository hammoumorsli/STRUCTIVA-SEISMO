# 🏗️ STRUCTIVA SEISMO

**Vérifications sismiques selon le RPA 2024** — logiciel de bureau pour Windows, compatible **Robot Structural Analysis** et **ETABS**.

![version](https://img.shields.io/badge/version-1.0-blue)
![platform](https://img.shields.io/badge/platform-Windows-lightgrey)
![python](https://img.shields.io/badge/python-3.8%2B-green)
![license](https://img.shields.io/badge/©-2026%20Morsli%20Hammou-informational)

> 🇩🇿 برنامج للتحقق الزلزالي وفق الكود الجزائري **RPA 2024**، يستقبل نتائج التحليل من Robot أو ETABS ويُنتج مذكرة حساب بصيغة Word.

---

## ✨ Fonctionnalités

| Vérification | Référence |
|---|---|
| Spectre de réponse de calcul (horizontal et vertical) | Chap. 4 |
| Effort tranchant à la base : Vd ≥ 0,8·Vs | 4.3.5 |
| Déplacements inter-étages | 5.10 |
| Limitation des dommages | 5.10 |
| Effet P-Δ (θ) | 5.9 |
| Stabilité au renversement : Ms / Mr ≥ 1,3 | 5.5 |
| Résistance des planchers (Fpk) | 5.6 |
| Rigidité du diaphragme (écart ≤ 10 %) | 2.6.2 |
| Effet de noyau (rx, ry ≤ ls) | 3.5 |

### Autres points forts
- 🔀 **Sélecteur « Logiciel d'analyse »** : Robot (tableaux du bas vers le haut) ou ETABS (du haut vers le bas), dans la même application.
- 📄 **Export de la note de calcul `.docx`** : données, spectres, tableaux par direction, conclusions et synthèse. Les sections diaphragme et effet de noyau sont ajoutées seulement si leurs tableaux sont remplis.
- 💾 Projets enregistrés en **`.rpas`**.
- ↩️ Annuler / Rétablir, et invite *Enregistrer / Ignorer / Annuler* à la fermeture.
- 🧹 Les résultats sont **effacés automatiquement** lorsqu'une donnée est modifiée, pour éviter de lire un résultat périmé.
- 📊 Colonnes des tableaux ajustées au contenu, colonne W calculée automatiquement avec ETABS.

---

## 📥 Installation

### Version installable (recommandée)
1. Téléchargez `STRUCTIVA_SEISMO_Setup.exe` depuis la page [**Releases**](../../releases).
2. Lancez l'installateur et suivez les étapes.

### Depuis les sources
```bash
git clone https://github.com/hammoumorsli/<nom-du-depot>.git
cd <nom-du-depot>
pip install -r requirements.txt
python main.py
```
Prérequis : **Python 3.8+**, PyQt5, Matplotlib, python-docx.

### Générer l'exécutable et l'installateur
```bat
build.bat
```
- `build.bat` utilise **PyInstaller** (`--onedir`).
- `installer.iss` se compile avec **Inno Setup 7**.

---

## 🚀 Utilisation

1. Choisissez le **logiciel d'analyse** (Robot ou ETABS).
2. Renseignez les **paramètres** (zone, site, usage, Qf, R, etc.) et les tableaux d'étages (onglet *Données*).
3. Cliquez sur **RUN** pour afficher les résultats.
4. Le cas échéant, remplissez les tableaux **Diaphragme** et **Effet de noyau**.
5. Menu **Fichier → Exporter la note de calcul** pour obtenir le `.docx`.

---

## 🧱 Architecture

```
STRUCTIVA SEISMO/
├── engine/        # calculs purs, sans interface (modele, verifications, sismique)
├── gui/           # PyQt5 : fenêtre principale, adaptateurs Robot/ETABS, splash, canvases
├── report/        # génération de la note de calcul (.docx)
├── UI/            # fichier Qt Designer
├── tests/         # tests unitaires
├── build.bat      # PyInstaller
└── installer.iss  # Inno Setup
```

Le moteur de calcul est séparé de l'interface : il est testable sans PyQt.
```bash
python -m unittest discover -s tests
```

---

## ⚠️ Hypothèses de calcul

- Le coefficient η n'est volontairement **pas appliqué**.
- Un seul spectre est utilisé pour les deux directions (Qf maximal, R minimal).
- P-Δ : θ ≤ 0,10 vérifié ; 0,10 < θ ≤ 0,20 non vérifié sauf avec le coefficient 1/(1−θ) ; θ > 0,20 redimensionner.
- Renversement : seuil **Ms/Mr ≥ 1,3**.

> Les résultats ont été comparés aux feuilles Excel VRPA 2024 de l'auteur. Ils concordent, sauf un arrondi volontairement non reproduit sur Vs. Ce logiciel est une aide au calcul : **la vérification finale reste sous la responsabilité de l'ingénieur.**

---

## 👤 Auteur

**Morsli Hammou**
- 📧 hammoutota@gmail.com
- ✈️ [Telegram](https://t.me/MorsliHammou)
- 💻 [GitHub](https://github.com/hammoumorsli)

© 2026 Morsli Hammou. Tous droits réservés.
