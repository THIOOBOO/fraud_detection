# 🚢 Détection des cargaisons suspectes pour les douanes

## 📌 Introduction
La lutte contre la fraude douanière représente un enjeu majeur pour les États, car elle engendre d’importantes pertes de recettes fiscales et favorise la contrebande de produits sensibles (tabac, médicaments, carburants, etc.).

Cependant, les données transactionnelles brutes issues des services de la douane sont rarement accessibles pour des raisons de confidentialité. Afin de contourner cette contrainte, j’ai construit un jeu de données simulé mais réaliste, en m’appuyant sur des sources publiques comme **UN Comtrade** et **WITS (World Integrated Trade Solution)**, ainsi que sur les principes de tarification douanière (codes SH, droits ad valorem, valeurs de référence par produit).

Ce projet illustre ma capacité à :  
- Traduire un problème métier concret en problématique data.  
- Structurer un dataset plausible et exploitable pour la détection d’anomalies.  
- Mettre en place une approche de machine learning orientée opérationnel pour cibler les cargaisons à risque.

---

## 🎯 Objectif du projet
L’objectif de ce projet est de développer un modèle prédictif capable de détecter les cargaisons suspectes de fraude douanière à partir des déclarations d’import/export.

Plus précisément, il s’agit de :  
- Analyser les transactions douanières simulées (produits, quantités, valeurs déclarées, droits payés, partenaires commerciaux, modes de transport).  
- Construire des variables de risque pertinentes, telles que :  
  - le ratio valeur/poids,  
  - l’écart entre droits calculés et droits déclarés,  
  - la combinaison produit–pays–route considérée comme sensible,  
  - l’historique du déclarant.  
- Entraîner un modèle de machine learning (**Random Forest, XGBoost**) pour prédire la probabilité de fraude.  
- Restituer les résultats sous forme de **tableau de bord interactif**, permettant aux services de douane de prioriser les inspections.

L’approche proposée vise à montrer comment la **data science** peut contribuer à optimiser les contrôles douaniers, réduire les pertes fiscales et renforcer la sécurité économique.

---

## 🛠️ Méthodologie

### 1. Collecte et simulation des données
Les données brutes de la douane n’étant pas publiques, j’ai utilisé :  
- **UN Comtrade et WITS** comme base de référence pour les flux commerciaux (codes SH, valeurs, quantités, partenaires).  
- Des règles métier inspirées des barèmes tarifaires et des pratiques douanières (droits ad valorem, prix de référence par produit).  

J’ai généré un jeu de données simulé de **6 000 transactions (Sénégal, année 2020)** incluant :  
- Pays partenaire  
- Code SH (produit)  
- Poids et valeur déclarés  
- Mode de transport et bureau de douane  
- Droits calculés et droits déclarés  
- Variables de risque (produit, partenaire, route, entreprise)

### 2. Prétraitement et nettoyage
- Suppression des doublons  
- Gestion des valeurs manquantes (imputation ou suppression)  
- Détection des valeurs aberrantes (boxplots)  
- Transformation et création de variables pertinentes pour le modèle  

### 3. Modélisation
- Entraînement de modèles supervisés (**Random Forest, XGBoost**)  
- Évaluation des performances avec précision, rappel et F1-score  
- Interprétabilité via **SHAP** pour identifier les facteurs de risque clés  

### 4. Visualisation et application interactive
- Création de graphiques interactifs et tableaux de bord pour visualiser les cargaisons à risque  
- Développement d’une **application Streamlit** permettant aux utilisateurs métiers :  
  - de filtrer les transactions,  
  - de consulter le score de risque de chaque cargaison,  
  - de visualiser les variables les plus influentes pour chaque prédiction  

---

## 📊 Résultats et valeur ajoutée
- **Ciblage prioritaire** : les cargaisons à risque sont mises en avant.  
- **Optimisation des ressources** : les inspections sont concentrées sur les cargaisons les plus suspectes.  
- **Réduction des pertes fiscales** : meilleure détection des fraudes.  
- **Sécurité renforcée** : prévention des cargaisons dangereuses.  

---

## 💡 Compétences mobilisées
- **Data Engineering** : collecte, nettoyage et structuration des données  
- **Machine Learning** : modélisation, évaluation, interprétabilité  
- **Développement d’application** : Streamlit pour le tableau de bord interactif  
- **Visualisation** : graphiques et dashboards clairs pour utilisateurs métiers  

---

## 📂 Structure du projet

---

## 🔗 Liens utiles
- **Application interactive** : [lien vers l’app]  
- **Code source complet** : [lien GitHub]  
- **Dataset factice** : inclus dans `data/raw/`  

---

## 🔒 Remarque sur les données
Les données réelles de la douane étant confidentielles, le projet utilise un **jeu de données simulé mais réaliste**, permettant de tester le pipeline complet et l’application sans divulguer d’informations sensibles.
