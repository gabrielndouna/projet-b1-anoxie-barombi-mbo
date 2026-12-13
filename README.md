# Détection du risque d'anoxie au lac Barombi Mbo (Cameroun) par régression logistique avec interaction (1990–2024)

**Cours :** Data Science 3 – Introduction au Machine Learning  
**Établissement :** École Nationale Supérieure Polytechnique de Yaoundé (ENSPY) – Département du Génie Informatique  
**Projet :** Projet B1 – Limnométéorologie prédictive appliquée au lac de cratère Barombi Mbo  
**Encadrement académique :** Dr-Ing. Austin WAFFO (Enseignant-Chercheur, ENSPY)  
**Année académique :** 2026/2027  

---

## Équipe de réalisation (Groupe B1)

| Matricule | Nom | Prénom(s) |
| :--- | :--- | :--- |
| `24P1005` | ASHLEY | BINNEH |
| `24P1024` | KENFACK | PERNELLE |
| `24P1004` | ANYOUZOA | GABRIEL |
| `24P1015` | NZEDOM | ARTHUR |

---

## Contexte et objectif scientifique

Sanctuaire écologique abritant 17 espèces de poissons dont 12 endémiques (notamment 11 espèces de cichlidés issues d'une spéciation sympatrique), le lac de cratère **Barombi Mbo** (`4,66° N, 9,40° E`, altitude `379 m`) est vulnérable aux épisodes d'anoxie superficielle causés par la conjonction de forçages atmosphériques défavorables.

Ce dépôt contient la chaîne complète et reproductible de modélisation permettant de tester l'hypothèse d'un **effet multiplicatif entre un déficit de rayonnement solaire et une saturation en humidité relative** (`ALLSKY_SFC_SW_DWN × RH2M`) sur le déclenchement des journées critiques d'anoxie à partir de **12 784 observations journalières NASA/POWER** (réanalyses MERRA-2 et flux radiatifs CERES, 1990–2024).

---

## Structure du dépôt

* **`Projet_B1_Lac_Barombi_mbo.ipynb`** : Notebook Jupyter / Google Colab exécutable d'une seule traite (chargement des données, assainissement des valeurs sentinelles `-999`, *feature engineering*, discrétisation par quantiles locaux calibrés sur 1990–2014, régression logistique pondérée et régularisée $L_2$, analyse des *Odds Ratios*, évaluation sur 2015–2024 et reconstitution rétrospective).
* **`BAROMBI MBO-POWER_Point_Daily_19900101_20241231_004d66N_009d40E_LST.csv`** : Série chronologique journalière NASA/POWER pour le lac Barombi Mbo (1er janvier 1990 – 31 décembre 2024).
* **`requirements.txt`** : Liste des dépendances Python nécessaires à l'exécution du notebook.
* **`README.md`** : Documentation générale du projet.

---

## Protocole méthodologique et résultats clés

1. **Définition de la cible composite ($Y = 1$)** : Coïncidence d'un faible rayonnement solaire ($\le q_{0,15} = 11,72\text{ MJ}\cdot\text{m}^{-2}\cdot\text{j}^{-1}$), d'un vent quasi nul ($\le 1,20\text{ m}\cdot\text{s}^{-1}$) et d'une forte humidité relative ($\ge q_{0,85} = 93,58\%$), isolant **84 journées critiques** ($0,66\%$).
2. **Étanchéité temporelle stricte** : Apprentissage calibré exclusivement sur **1990–2014** ($9\,129$ jours, $58$ événements) et évaluation sans fuite temporelle (*data leakage*) sur **2015–2024** ($3\,653$ jours, $26$ événements).
3. **Performances sur la décennie de test (2015–2024)** :
   * **ROC-AUC** : `0,9923`
   * **PR-AUC** : `0,5513` (contre `0,0071` pour la référence naïve)
   * **Score de Brier** : `0,0269`
   * **Sensibilité (seuil 0,50)** : `92,3 %` (24 / 26 journées critiques détectées)
   * **Inférence statistique** : Effet protecteur majeur du vent ($\text{OR} = 0,024$, $p < 0,0001$), effet aggravant de la température ($\text{OR} = 2,32$, $p = 0,015$) et absence de significativité statistique pour l'interaction centrée Soleil × Humidité ($\text{OR} = 0,38$, $\text{IC } 95\%\ [0,058\ ;\ 2,54]$, $p = 0,32$).

---

## Installation et exécution locale

```bash
# 1. Cloner le dépôt
git clone [https://github.com/gabrielndouna/projet-b1-anoxie-barombi-mbo.git](https://github.com/gabrielndouna/projet-b1-anoxie-barombi-mbo.git)
cd projet-b1-anoxie-barombi-mbo

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer Jupyter Notebook
jupyter notebook Projet_B1_Lac_Barombi_mbo.ipynb
