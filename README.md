# Défi Changement Climatique – Île de La Réunion (en cours)
Analyse de données météorologiques françaises (open data)

---

## 📌 Contexte

Ce projet s’inscrit dans le cadre du **défi national de data.gouv.fr sur le changement climatique**, consacré cette année à l’étude du climat sur l’Île de La Réunion :

➡ https://defis.data.gouv.fr/defis/changement-climatique  
Organisé par l’association **Latitudes**.

Ce repository contient **ma documentation personnelle**, mes notes d’analyse et un aperçu de mon travail sur ce défi.  
Le repository officiel de l’organisation reste la source canonique du code complet.

---

## 🎯 Objectifs du projet

- Comprendre l’évolution des **températures** et des **précipitations** à La Réunion  
- Nettoyer, structurer et valider les données météorologiques (données brutes Météo-France)  
- Construire des modèles dbt reproductibles  
- Préparer des tables analytiques pour la visualisation et les KPI  
- Réaliser des analyses exploratoires (SQL / Python)

---

## 🧩 Ma contribution personnelle

- Nettoyage des données brutes (BigQuery SQL)  
- Création et documentation de modèles **dbt**  
- Mise en place de tests de qualité (unique, not null, valid ranges)  
- Construction de tables d’analyse (températures, précipitations, agrégations mensuelles et annuelles)  
- Analyse exploratoire : variations décennales, trends saisonniers  
- Notes, réflexions et requêtes additionnelles (voir dossiers `notes/`)

---

## 📂 Repo source officiel (Artefact / Latitudes)

Code complet, données et pipeline :  
➡ [Lien du repo](https://github.com/vivadata/projet-cc)

---

## 📁 Contenu de ce repository

- notes/ 
- LICENSE 

---

## 🛠️ Technologies utilisées

- **BigQuery** (exploration SQL, agrégations)
- **dbt** (modélisation, documentation, qualité de données & tests)
- **Python** (Numpy, Pandas, Altair, Plotly - pour analyses ponctuelles et dashboard)
- **Streamlit** (dashboard)
- **Git** (versioning)
- **Open data** Météo-France

---

## 📄 Auteur

Nicolas Merinian  
[Github](https://github.com/nicolasmerinian)

[LinkedIn](https://www.linkedin.com/in/nicolas-merinian-17265b69/)

[StackOverflow](https://stackoverflow.com/users/5172900/barudar)

---

## 📝 Licence

Projet publié sous licence MIT (voir fichier LICENSE).
