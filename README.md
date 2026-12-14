# H7 CAD — Bibliotheque officielle de materiaux (v2.0)

Bibliotheque multi-CAO a **masses volumiques fixes** pour les defis et exercices parametres **H7 CAD** (`https://h7cad.be`).

- **FreeCAD 1.0+ / 26.3 :** format natif YAML v2 (aucune option « fichiers historiques » requise).
- **SolidWorks :** fichier XML `.sldmat` pret a l'emploi.
- **Fusion 360 :** table de reference CSV incluse pour generer `H7_CAD.adsklib`.

## Table de reference (10 materiaux)

| Nom | Norme / Reference | Masse vol. (kg/m3) | Module E | Poisson | Couleur HEX |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `H7_Acier_S235_7850` | EN 10025-2 (S235JR) | **7850** | 210000 MPa | 0.30 | `#7A8591` |
| `H7_Inox_304_8000` | AISI 304 / EN 1.4301 | **8000** | 193000 MPa | 0.29 | `#C4CCD4` |
| `H7_Fonte_GJL250_7200` | EN 1561 (EN-GJL-250) | **7200** | 115000 MPa | 0.26 | `#434952` |
| `H7_Alu_6061_2700` | EN AW-6061 (AlMg1SiCu) | **2700** | 69000 MPa | 0.33 | `#D8DFE6` |
| `H7_Titane_TA6V_4430` | ISO 5832-3 (Ti-6Al-4V) | **4430** | 114000 MPa | 0.34 | `#8E8A84` |
| `H7_Laiton_CuZn39_8500` | EN 12164 (CW614N) | **8500** | 97000 MPa | 0.34 | `#D4AF50` |
| `H7_Cuivre_CuETP_8950` | EN 13601 (CW004A) | **8950** | 117000 MPa | 0.34 | `#C8754B` |
| `H7_POM_1410` | ISO 29988 (POM-C) | **1410** | 2800 MPa | 0.35 | `#F1F3F5` |
| `H7_ABS_1050` | ISO 2580 (ABS) | **1050** | 2300 MPa | 0.39 | `#CBD2D9` |
| `H7_PLA_1240` | Polymere FDM (PLA) | **1240** | 3500 MPa | 0.36 | `#EA580C` |

## Installation

### 1. FreeCAD 1.0+ / 26.3 (dossier `FreeCAD/`)
- **Methode recommandee (bibliotheque personnalisee `Custom`) :**
  1. Ouvrez **Edition -> Preferences -> Material -> General**.
  2. Cochez **Utiliser les materiaux du repertoire defini par l'utilisateur** et selectionnez le dossier `FreeCAD/` de cette archive.
  3. Redemarrez FreeCAD : les 10 materiaux apparaissent directement dans **`Custom`** sans activer « Afficher les fichiers historiques ».
- **Alternative (bibliotheque `User`) :**
  Copiez le dossier `FreeCAD/` (renomme en `H7_CAD`) dans :
  - **Linux :** `~/.local/share/FreeCAD/Materials/`
  - **Windows :** `%APPDATA%\FreeCAD\Materials\`

### 2. SolidWorks (dossier `SolidWorks/`)
1. Placez `H7_CAD_Materials.sldmat` dans un dossier stable (ex. `C:\H7\Materials\`).
2. Dans SolidWorks : **Options -> Emplacements des fichiers -> Bases de donnees de materiaux -> Ajouter**.

### 3. Fusion 360 (`H7_CAD.adsklib`)
Creez la bibliotheque depuis **Modifier -> Gerer les materiaux** en reportant les noms et densites de `H7_CAD_Materials_Reference.csv`.

---
*Licence : CC-BY-4.0 — H7 CAD (h7cad.be) — Tous les filetages/taraudages des defis H7 sont cosmetiques uniquement.*
