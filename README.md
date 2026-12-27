# bellabeat-etude-de-cas
Étude de cas Bellabeat (Google Data Analytics) — Analyse d'activité avec Excel et Power Query.
# Étude de cas Bellabeat — Analyse des habitudes d'activité

Projet final réalisé dans le cadre du **Certificat Professionnel Google Data Analytics**.

## Objectif
Analyser les habitudes d'utilisation des objets connectés (activité quotidienne et horaire) afin de formuler des recommandations marketing concrètes pour **Bellabeat**.

## Données et outils
- **Source** : Jeu de données public *Fitabase Data* (Kaggle / Mobius, domaine public CC0), période du **12 mars au 12 avril 2016**.
- **Fichiers analysés** : `dailyActivity_merged` et les 3 tables horaires (`hourlyCalories`, `hourlyIntensities`, `hourlySteps`) fusionnées en `hourly_final`.
- **Outils** : **Excel** & **Power Query** (nettoyage, typage, fusion, Tableaux Croisés Dynamiques), **PowerPoint** (présentation).

## Préparation des données (Power Query)
- Import CSV en `UTF-8` (séparateur `,`) sans modifier les fichiers bruts.
- Conversion des dates américaines (`M/J/AAAA`) en format français (`jj/mm/aaaa` et `Date/Heure` 24 h) et des décimales (`.` → `,`).
- Suppression des doublons et exclusion de **4 journées** avec `Calories = 0` et `SedentaryMinutes = 1440` (+ 1 ligne retirée) → **452 journées propres**.
- Fusion des 3 tables horaires sur la double clé `Id` + `ActivityHour` et ajout des colonnes `Heure` (`0–23`) et `Nom du jour`.

## Principaux résultats
- **Journée majoritairement sédentaire** : **83 %** du temps suivi (`990` min/jour, soit `16,5` h), **15 %** légèrement actif (`172` min), **~1 %** très actif (`17` min), **~1 %** modéré (`13` min) et **`6 619` pas/jour** en moyenne (sous le repère des `10 000`).
- **Deux pics d'activité** : à **12 h** (`521` pas/h, `114` kcal/h) et **18 h – 19 h** (`506–529` pas/h, `115–116` kcal/h), avec un creux à **15 h** (`390` pas/h).
- **Semaine régulière** : entre **`277`** (dimanche) et **`298` pas/h** (mercredi), **`93–96` kcal/h**.
- **Limites (ROCCC)** : données anciennes (2016), période courte (`74` journées en mars vs `378` en avril), petit échantillon sans données démographiques.

## Recommandations clés pour Bellabeat
1. Envoyer des rappels ciblés vers **11 h** et **15 h**, et proposer des défis / séances courtes avant **18 h – 19 h**.
2. Mettre en place des objectifs progressifs (`6 600 → 8 000 → 10 000` pas/jour) avec des alertes « pause mouvement ».
3. Encourager un port régulier (confort, design, autonomie, rappels de synchronisation).
4. Valoriser la constance via des séries actives hebdomadaires incluant le **dimanche**.

## Fichiers du dépôt
- `Étude de cas Bellabeat.pdf` — Présentation complète (9 diapositives)
- `bellabeat_analyse.xlsx` — Classeur d'analyse Excel & Power Query

## Prochaines étapes
- Refaire cette même étude de cas en **SQL** et en **Python (`pandas`)**, notamment pour exploiter les fichiers volumineux (données à la minute et fréquence cardiaque à la seconde).

---
*Auteur : Zine Eddine Bahri — Décembre 2026*
