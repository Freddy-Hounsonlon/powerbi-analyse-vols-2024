# ✈️ Analyse des Retards et Annulations de Vols (T1 2024) – Power BI

**Auteur :** Freddy HOUNSONLON  
**Outils :** Microsoft Power BI Desktop (Power Query, Modélisation en étoile, DAX)  
**Périmètre :** Trafic aérien intérieur américain – 1er Trimestre 2024 (~2 millions de vols)  

---

## 📌 Contexte et Objectifs
Ce projet de Business Intelligence analyse la performance opérationnelle, la ponctualité et les causes d'annulation du trafic aérien intérieur américain au **1er trimestre 2024**.  
L'objectif est de transformer un volume massif de données brutes en un tableau de bord interactif de **5 pages** permettant de :
* Suivre les indicateurs clés de performance (volume de vols, taux de ponctualité, taux d'annulation, retards moyens).
* Comparer la fiabilité des **15 compagnies aériennes** et identifier l'origine des retards.
* Cartographier les disparités géographiques entre **aéroports** et isoler les plateformes les plus/moins ponctuelles.
* Détecter les **créneaux horaires et jours critiques** à éviter.
* Formuler des **recommandations concrètes** pour les voyageurs d'affaires.

---

## 📊 Source des Données et Préparation (Power Query)
* **Source :** Données historiques du trafic aérien civil américain (T1 2024 : Janvier à Mars).
* **Transformations clés réalisées dans Power Query :**
  * **Filtrage du périmètre :** Extraction du 1er trimestre 2024 (~2,0 M de vols) pour optimiser la rapidité du modèle.
  * **Standardisation des horaires :** Conversion des heures brutes (`HHMM`) au format horaire lisible (`HH:MM`) et création d'une dimension intrajournalière (**Tranche horaire** : *Matin*, *Après-midi*, *Soir*, *Nuit*).
  * **Enrichissement sémantique :** Traduction explicite des codes d'annulation (`A` = Compagnie, `B` = Météo, `C` = Système aérien national, `D` = Sécurité) et des codes transporteurs IATA.
  * **Gestion rigoureuse des valeurs `null` :** Conservation des valeurs nulles sur les vols annulés afin de ne jamais fausser les moyennes de retard ni les horaires réels.

---

## ⭐ Modélisation en Étoile (Star Schema)
![Vue Modèle – Schéma en étoile](images/vue_modele.png)

Le modèle de données s'articule autour d'une **table de faits centrale (`Flights`)** reliée en cardinalité `1 → *` à **trois tables de dimension** :
* **`Calendrier` (DAX) :** Table de dates continue générée dynamiquement via `CALENDAR`, enrichie des colonnes Année, Mois, Trimestre et Jour de la semaine.
* **`Airlines` :** Référentiel unique des 15 compagnies aériennes.
* **`Airports` :** Référentiel géographique unifié des aéroports (fusion sans doublons des origines et destinations), relié à `Flights` par **deux relations** :
  * Une **relation active** sur l'aéroport de départ (`origin`).
  * Une **relation inactive** sur l'aéroport d'arrivée (`dest`), activée dynamiquement en DAX via la fonction **`USERELATIONSHIP`**.

---

## 🧮 Mesures DAX Principales

```dax
// 1. Volume et Ponctualité (retard < 15 min à l'arrivée)
Total Vols = COUNTROWS ( Flights )

Vols Effectués = 
CALCULATE ( COUNTROWS ( Flights ), Flights[cancelled] = 0, Flights[diverted] = 0 )

Vols en Retard = 
CALCULATE ( COUNTROWS ( Flights ), Flights[arr_delay] >= 15 )

Taux Ponctualité = 
DIVIDE ( [Vols Effectués] - [Vols en Retard], [Vols Effectués], 0 )

// 2. Annulations et Retards Moyens
Vols Annulés = SUM ( Flights[cancelled] )

Taux Annulation = DIVIDE ( [Vols Annulés], [Total Vols], 0 )

Retard Moyen Départ = AVERAGE ( Flights[dep_delay] )

Retard Moyen Arrivée = AVERAGE ( Flights[arr_delay] )

// 3. Activation de la relation inactive pour les aéroports d'arrivée
Total Vols Arrivée = 
CALCULATE (
    [Total Vols],
    USERELATIONSHIP ( Airports[Airport_Code], Flights[dest] )
)

// 4. Classement dynamique des compagnies
Rang Compagnie (Ponctualité) = 
IF (
    ISINSCOPE ( Airlines[Nom_Compagnie] ),
    RANKX ( ALL ( Airlines[Nom_Compagnie] ), [Taux Ponctualité], , DESC, DENSE )
)

// 5. Comparaison temporelle Mois vs Mois précédent
Total Vols Mois Précédent = 
CALCULATE ( [Total Vols], PREVIOUSMONTH ( Calendrier[Date] ) )
```

---

## 🖥️ Aperçu des 5 Pages du Tableau de Bord

### Page 1 – Vue d'ensemble
![Page 1 – Vue d'ensemble](images/page1_vue_ensemble.png)
* **KPI globaux :** `2,0 M` de vols opérés, **`79,68 %`** de ponctualité, **`1,72 %`** d'annulations, **`11,92 min`** de retard moyen au départ contre **`5,87 min`** à l'arrivée.
* **Visuels :** Évolution mensuelle combinée (volumes et ponctualité) et classement dynamique des compagnies (`RANKX`).

### Page 2 – Compagnies aériennes
![Page 2 – Compagnies aériennes](images/page2_compagnies.png)
* **Visuels :** Classement horizontal des 15 transporteurs par taux de ponctualité et répartition à 100 % des 5 causes de retard (*Compagnie, Avion précédent, Système aérien, Météo, Sécurité*).

### Page 3 – Aéroports
![Page 3 – Aéroports](images/page3_aeroports.png)
* **Visuels :** Carte géographique proportionnelle (taille = volume de vols, couleur = retard moyen) accompagnée du Top 10 des aéroports les plus ponctuels et du Top 10 des moins ponctuels.

### Page 4 – Analyse temporelle (Temps)
![Page 4 – Temps](images/page4_temps.png)
* **Visuels :** Carte de chaleur (*Matrice avec mise en forme conditionnelle*) croisant les jours de la semaine et les tranches horaires, complétée par le volume hebdomadaire des vols.

### Page 5 – Causes des retards et annulations
![Page 5 – Causes](images/page5_causes.png)
* **Visuels :** Arbre de décomposition interactif pour explorer les facteurs explicatifs des minutes de retard et Treemap des motifs d'annulation.

---

## 💡 Réponses aux Questions Métier & Conclusions

1. **Quelle compagnie est la plus ponctuelle ? Laquelle est la moins fiable ?**  
   **Republic Airways (`YX`)** arrive en tête avec **`85,89 %`** de ponctualité (suivie par *Endeavor Air* à `84,99 %` et *Delta Air Lines* à `83,96 %`), tandis que **JetBlue Airways (`B6`)** ferme le classement à **`71,52 %`** (suivie par *Frontier Airlines* à `72,22 %`).

2. **Quels aéroports ont les pires retards ?**  
   Les plateformes régionales ou isolées exposées aux aléas hivernaux enregistrent les taux de ponctualité les plus faibles : **HTI (~46 %)**, **PPG (~53 %)**, **EET (~56 %)**, **OTH (~58 %)**, **SLN (~59 %)** et **ASE – Aspen (~62 %)**. En volume brut, les grands hubs du **Texas, de l'Illinois, de la Californie et de la Floride** concentrent les retards cumulés les plus élevés.

3. **À quelle heure de la journée vaut-il mieux voyager ?**  
   Il faut privilégier le **Matin (06h00 – 12h00)** où le retard moyen reste minimal (**~5,5 min**). Les retards s'accumulent par effet « boule de neige » l'après-midi (**~12,8 min**) pour atteindre un pic critique le **Soir (18h00 – 00h00)** entre **21 et 26 minutes** (notamment le vendredi et le dimanche soir).

4. **Quel mois est le plus problématique, et pourquoi ?**  
   **Janvier 2024** est le mois le plus dégradé du trimestre en raison des tempêtes hivernales majeures aux États-Unis combinées aux retours des congés de fin d'année.

5. **Quelle est la principale cause des retards ?**  
   Contrairement aux annulations (dominées par la **météo** avec plus de **17 000 vols annulés**), les retards proviennent principalement de **causes opérationnelles internes à la compagnie (`carrier_delay`)** et de la **répercussion du retard de l'avion précédent (`late_aircraft_delay`)**.

6. **Recommandation concrète pour un voyageur d'affaires :**  
   Réserver systématiquement un **vol du matin (avant 12h00)** sur une compagnie à haute régularité (**Delta Air Lines** ou **Republic Airways**), et prévoir une marge de correspondance élargie lors des déplacements en **janvier** ainsi que le **vendredi ou dimanche soir**.

---

## 📁 Contenu du Dépôt
* `projet A.pbix` : Fichier source complet Power BI Desktop.
* `Rapport_Projet_PowerBI_Freddy_HOUNSONLON.pdf` : Rapport analytique complet au format PDF.
* `images/` : Captures d'écran du modèle en étoile et des 5 pages du tableau de bord.
