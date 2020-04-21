# Description du logiciel

**CHRIS** _(Cross Helper and Results Instant Software)_ est un logiciel de gestion de Cross _(notamment employé pour des établissements scolaires)_. Il permet de gérer les coureurs, les dossards et de les imprimer ensuite avec un **code-barre** unique. La saisie des résultats est intuitive et peut-être grandement facilitée par l'utilisation d'une douchette _(Lecteur de code-barres)_. Les résultats sont ensuite présentés par course : Individuels et par groupe / sous-groupe.

> Ce projet est né d'un besoin avec un ami enseignant (Christophe) de gérer un Cross rassemblant plusieurs collèges. Il fallait pouvoir identifier les coureurs (par des dossards) afin de décerner des récompenses par classe/collège et ce... simplement et rapidement. L'idée d'un logiciel permettant de créer des dossards comportant un code-barre, afin de les scanner très rapidement à l'aide d'un lecteur approprié, a rapidement germé. La v.1.0.0 est fonctionnelle pour un utilisateur averti et formé. La v.1.1.0 ajoute un export PDF rudimentaire. La v.2.0.0 est une refonte totale sur le fond comme sur la forme, basée sur 3 années d'expérience au plus près du terrain afin de définir au mieux les besoins rencontrés.


# DOCUMENTATION

## 1. Ajout / Import de coureurs

Il existe 2 façons d'ajouter des coureurs :

- [Ajouter / Modifier un coureur (manuellement)](https://github.com/rrigaud/chris/wiki/Ajouter-(ou-modifier)-un-coureur)

- Importer une liste de coureurs à l'aide d'un fichier CSV

## 2. Gestion des coureurs

En filtrant les coureurs, puis en les sélectionnant, il est possible de : 

- Les supprimer
- Leur attribuer de nouvelles données (Genre, Groupe, Sous-groupe,...)
- Leur distribuer des dossards
- Leur imprimer un dossard à chacun (export PDF)
- Leur exporter un dossard à chacun (export CSV) pour utilisation dans un logiciel tiers

## 3. Gestion des courses

Les courses sont très faciles à créer, modifier et supprimer : 

- Ajouter une course

## 4. Saisir les arrivées des coureurs

Pour saisir l'arrivée d'un coureur, il faut tout d'abord sélectionner : 

- La course
- Le tableau de résultats : Arrivées / Abandons / Absents

Puis, il suffit de : 

- Saisir un numéro de dossard

## 5. Exploitation des résultats / classements

Les résultats sont disponibles soit : 
- Toutes courses confondues (on cumule les résultats de chaque course)
- Course par course

Les résultats font apparaître : 

- Le classement individuel
- Le classement par sous-groupe (exemple : une classe)
- Le classement par groupe (exemple : un collège)

Il est possible de les exporter de 2 manières : 

- Un PDF à diffuser / imprimer
- Un CSV à retravailler sur un logiciel tiers

