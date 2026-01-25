# Projet 8 – Analysez des indicateurs de l’égalité femmes-hommes dans le respect du RGPD

## Contexte du projet

Ce projet consiste en un **diagnostic de l’égalité femmes / hommes** réalisé pour un cabinet de consultants spécialisé dans la **transformation digitale des entreprises**.

Ce diagnostic est un levier important pour :
- améliorer la **marque employeur**,
- renforcer l’attractivité de l’entreprise,
- attirer et fidéliser de nouveaux talents.

L’entreprise étudiée compte **256 employés** :
- **49 % de femmes** (125 personnes)
- **51 % d’hommes** (131 personnes)

---

## Objectifs pédagogiques

- Agréger des extractions de données en définissant des règles de nettoyage
- Collecter des données pertinentes dans le respect des normes et bonnes pratiques
- Vérifier la cohérence et la fiabilité des données préparées

---

## Outils utilisés

- **KNIME** (outil no-code de préparation et d’analyse de données)

---

## Résultats du projet

En amont de l’analyse, les données ont été **anonymisées** afin de garantir la confidentialité des employés et le respect du **RGPD**.

Le diagnostic repose sur **6 indicateurs** :

- Répartition des effectifs selon la **durée de travail**
- Répartition des effectifs selon **l’âge**
- Répartition des effectifs par **service**
- Répartition des effectifs par **type de contrat**
- **Top 10 des salaires mensuels** par sexe
- Répartition des effectifs selon **l’ancienneté**

### Méthodologie de scoring

- Un point est attribué lorsqu’il y a égalité, sinon **0**
- Une **marge de tolérance de 5 %** des valeurs absolues est appliquée  
  (les indicateurs portant sur des effectifs réels)

### Résultat global

- **Score obtenu : 3 / 6**

**Indicateurs montrant une égalité :**
- Durée de travail
- Type de contrat
- Âge

**Indicateurs révélant des inégalités persistantes :**
- Rémunération
- Ancienneté
- Service informatique

---

## Recommandations

### Rémunération
À partir de **juin 2026**, les entreprises devront être plus transparentes sur les salaires affichés dans les offres d’emploi.  
Cette transparence permettra :
- une rémunération plus équitable,
- une meilleure objectivité salariale,
- une réduction des écarts femmes / hommes.

### Ancienneté
Une proportion importante de femmes présente une ancienneté inférieure à **5 ans**.  
Il est recommandé de :
- analyser les causes de cette diminution,
- favoriser la **rétention des talents** féminins,
- proposer des leviers comme la **mobilité interne** ou la **flexibilité du travail**.

### Services informatiques
Les filières scientifiques et informatiques restent majoritairement masculines.  
Il est essentiel de :
- renforcer les actions de **féminisation des métiers techniques**,
- s’inspirer des bonnes pratiques déjà mises en place par d’autres entreprises,
- favoriser la diversité des profils et des points de vue.

---

## Compétences acquises

- Utilisation de l’outil **no-code KNIME**
- Mise en œuvre d’un **diagnostic d’égalité professionnelle femmes-hommes**
- Gestion de l’**anonymisation des données personnelles**
- Analyse et interprétation d’indicateurs sociaux

---

## Illustrations

### Workflow KNIME
![Workflow](images/workflow.png)

### Méthodologie
![Méthodologie](images/methodologie.png)

### Répartition par durée de travail
![Durée de travail](images/barplot_duree_travail.png)

### Répartition des effectifs par service
![Effectifs par service](images/radarplot_effectif_services.png)

### Top 10 des salaires mensuels par sexe
![Salaires](images/boxplot_top_10_salaires.png)

### Répartition selon l’ancienneté
![Ancienneté](images/barplot_anciennete.png)
