---
title: "1.1 SQL pour la Data - Modéliser une base de données (Méthodologie MERISE comme exemple)"
description: "Découvre la méthode MERISE et ses trois modèles (MCD, MLD, MPD) pour modéliser une base de données et la rendre exploitable dans un SGBD."
show_toc: true
---

## Introduction

La méthode **MERISE** est un sujet que tu vas découvrir dans cette ressource, avec tous ses concepts importants.  
C'est une méthode française de conception générale de développement et de réalisation de projets informatiques (Méthode d'Étude et de Réalisation Informatique pour les Systèmes d'Entreprise).

Cette approche est particulièrement utilisée dans la gestion de bases de données et permet une structuration efficace des systèmes d'information.

## Objectifs

- ✅ Comprendre ce qu'est une modélisation et son importance dans la gestion des bases de données.
- ✅ Apprendre les principes fondamentaux de la méthode MERISE et les étapes clés de la modélisation.
- ✅ Créer ta première modélisation et comprendre comment la transformer en un modèle exploitable dans un SGBD (Système de Gestion de Base de Données).

## 1. La méthode MERISE

La méthode MERISE est une approche systématique qui permet de modéliser des bases de données en plusieurs étapes. Elle repose sur une séparation des niveaux d'abstraction pour concevoir un système d'information de manière progressive.

**Exemple métier** :  
Dans un système de gestion des ventes, tu pourrais avoir :
{:.alert-info}

- **Client** (ex. nom, prénom, adresse, téléphone, email)
- **Produit** (ex. nom du produit, description, prix, stock)
- **Commander** (association entre Client et Produit, précisant par exemple la quantité commandée, la date de commande, etc.)
{:.alert-info}

Dans un contexte de gestion des ventes, le paradigme à utiliser est le suivant :

**Entités** : la représentation d'un élément matériel ou immatériel ayant un rôle dans le système que l'on désire décrire. Il ne doit pas être le résultat d'une opération.
{:.alert-info}

Dans notre exemple, seules les entités **Client** et **Produit** sont nécessaires.
{:.alert-info}

**Association** : représente la connexion entre des entités. L'association permet de lier des entités représentant chacune des objets clairement définis mais qui sont liés par un événement qui peut ne pas être très clairement représenté par une autre entité. Une occurrence d'association correspond à une occurrence de chacune des occurrences d'entité utilisées par l'association.
{:.alert-info}

Ici, l'association **Commander** illustre l'action par laquelle un client passe commande pour un produit.
{:.alert-info}

![](images/mcd-complet.svg)

L'intérêt de MERISE réside dans sa rigueur et sa méthodologie structurée, permettant de garantir la cohérence et l'intégrité des bases de données à grande échelle.

## 2. Le Modèle Conceptuel de Données (MCD)

Le Modèle Conceptuel de Données (MCD) est la première étape de la méthode MERISE. Il permet de représenter, de manière abstraite et indépendante des technologies, les objets métier et leurs relations.

### Entité

Une entité représente un objet du monde réel identifié de façon unique.  
Il s'agit généralement d'un concept (personne, objet, lieu, événement) dont on souhaite conserver des informations.  
Dans notre exemple, nous avons deux entités : **Client** et **Produit**.
{:.alert-info}

Une entité est définie par plusieurs attributs qui permettent d'identifier précisément ses caractéristiques. Par exemple :
- **Client** : Numéro, Nom, Prénom, Adresse, Email, Téléphone
- **Produit** : Référence, Nom, Description, Prix, Stock

![](images/mcd-entites.svg)

### Association

Une association représente la relation entre deux ou plusieurs entités.  
Dans notre exemple, l'association **Commander** relie un **Client** à un **Produit**.
{:.alert-info}

![](images/mcd-association.svg)

### Les cardinalités

Les cardinalités sont des couples de valeurs (x,y) qui permettent de préciser le nombre minimum (x) et maximum (y) d'occurrences d'une entité qui peuvent être associées à une autre entité.
{:.alert-warning}

Elles répondent à des questions simples comme :
{:.alert-warning}

- Un produit peut être commandé par combien de clients (au minimum et au maximum) ?
- Un client peut commander combien de produits (au minimum et au maximum) ?
{:.alert-warning}

![](images/mcd-cardinalites.svg)

**Comment définir les cardinalités ?**
{:.alert-info}

Pour chaque association entre deux entités A et B, on pose deux questions :
{:.alert-info}

1. Une occurrence de A est liée à combien d'occurrences de B (au minimum et au maximum) ?
2. Une occurrence de B est liée à combien d'occurrences de A (au minimum et au maximum) ?
{:.alert-info}

Les réponses à ces questions donnent les cardinalités.
{:.alert-info}

**Exemples de cardinalités** :
{:.alert-info}

- **Un client peut commander plusieurs produits** → Cardinalité (0,n)
  - 0 : un client peut n'avoir commandé aucun produit (nouveau client)
  - n : un client peut commander un nombre illimité de produits

- **Un produit peut être commandé par plusieurs clients** → Cardinalité (0,n)
  - 0 : un produit peut n'avoir été commandé par aucun client (nouveau produit)
  - n : un produit peut être commandé par un nombre illimité de clients

- **Un étudiant appartient à une seule classe** → Cardinalité (1,1)
  - 1 : un étudiant doit appartenir à au moins une classe
  - 1 : un étudiant ne peut pas appartenir à plus d'une classe

- **Une classe peut contenir plusieurs étudiants** → Cardinalité (0,n)
  - 0 : une classe peut être vide (aucun étudiant)
  - n : une classe peut contenir un nombre illimité d'étudiants

- **Un livre est écrit par au moins un auteur** → Cardinalité (1,n)
  - 1 : un livre a au moins un auteur
  - n : un livre peut avoir plusieurs auteurs (co-auteurs)
{:.alert-info}

### Les types d'associations

Selon les cardinalités définies, on peut identifier différents types d'associations :

**Types d'associations** :
{:.alert-info}

- **1:1** (Un à Un / One-to-One) : Chaque occurrence de l'entité A est associée à exactement une occurrence de l'entité B, et vice versa.  
  Exemple : Un client possède un seul compte utilisateur, et un compte utilisateur appartient à un seul client.

- **N:1** (Plusieurs à Un / Many-to-one) : Chaque occurrence de l'entité A peut être associée à plusieurs occurrences de l'entité B, mais chaque occurrence de B n'est associée qu'à une seule occurrence de A.  
  Exemple : Un fournisseur peut fournir plusieurs produits, mais un produit n'est fourni que par un seul fournisseur.

- **N:M** (Plusieurs à Plusieurs / Many-to-Many) : Chaque occurrence de l'entité A peut être associée à plusieurs occurrences de l'entité B, et vice versa.  
  Exemple : Un client peut commander plusieurs produits et un produit peut être commandé par plusieurs clients.
{:.alert-info}

### Conventions de nommage

**Règles de nommage des entités et associations** :
{:.alert-info}

1. **Entités** :
   - Toujours nommer les entités au **singulier**
   - Utiliser un nom précis et descriptif
   - Exemples corrects :
     - `Client` (pas `Clients`)
     - `Produit` (pas `Produits`)
     - `Fournisseur` (pas `Fournisseurs`)

2. **Associations** :
   - Utiliser un **verbe à l'infinitif** pour nommer l'association
   - Le verbe doit décrire précisément la relation entre les entités
   - Exemples :
     - `Commander` (plutôt que `Commande`)
     - `Fournir` (plutôt que `Fourniture`)
     - `Appartenir` (plutôt que `Appartenance`)
{:.alert-info}

## 3. Le Modèle Logique de Données (MLD)

Le modèle logique de données est une étape intermédiaire entre le MCD et le MPD. Il sert à structurer la base de données en définissant les tables et les relations entre elles.

Le MLD traduit les concepts abstraits du MCD (entités, associations, cardinalités) en éléments concrets qui pourront être implémentés dans un SGBD (tables, attributs, clés primaires, clés étrangères).
{:.alert-info}

### Règles de transformation MCD → MLD

La transformation d'un MCD en MLD suit des règles précises, notamment pour le traitement des associations selon leurs cardinalités :

**Règle 1 : Transformation des entités**  
Chaque entité du MCD devient une table dans le MLD.  
Les attributs de l'entité deviennent les colonnes de la table.  
L'identifiant de l'entité devient la clé primaire de la table.
{:.alert-warning}

**Règle 2 : Transformation des associations selon les cardinalités**
{:.alert-warning}

1. Association de type (1,1) ↔ (0,1) ou (1,1) ↔ (1,1) :
   - Fusion des tables avec migration de la clé primaire d'une table vers l'autre

2. Association de type (0,1) ou (1,1) ↔ (0,n) ou (1,n) :
   - Migration de la clé primaire du côté (0,n) ou (1,n) vers la table du côté (0,1) ou (1,1)

3. Association de type (0,n) ↔ (0,m) ou (1,n) ↔ (0,m) ou (1,n) ↔ (1,m) :
   - Création d'une table intermédiaire contenant les clés primaires des deux tables liées
{:.alert-warning}

### Application à notre exemple Client-Produit-Commande

Reprenons notre exemple avec le client qui commande des produits :

**Dans notre MCD** :
{:.alert-info}

- Entité Client (numéro, nom, prénom, email, téléphone)
- Entité Produit (référence, nom, description, prix_unitaire, stock)
- Association Commander avec cardinalités (0,n) côté Client et (0,n) côté Produit
{:.alert-info}

**Transformation en MLD** :
{:.alert-info}

1. L'entité Client devient une table Client avec ses attributs
   - Table Client (numéro, nom, prénom, email, téléphone)
   - Clé primaire : numéro

2. L'entité Produit devient une table Produit avec ses attributs
   - Table Produit (référence, nom, description, prix_unitaire, stock)
   - Clé primaire : référence

3. L'association Commander (0,n) ↔ (0,n) devient une table intermédiaire
   - Table Commande (numéro, date_commande, numéro_client, référence_produit, quantité)
   - Clé primaire : numéro
   - Clés étrangères : numéro_client vers Client.numéro et référence_produit vers Produit.référence
{:.alert-info}

Voici le schéma MLD correspondant à notre exemple :

![](images/mld-client-produit-commande.png)

**Avantages de cette transformation** :
{:.alert-info}

- Préservation de la relation plusieurs-à-plusieurs entre Client et Produit
- Possibilité d'ajouter des attributs spécifiques à la relation (date, quantité)
- Structure adaptée aux opérations de base de données (jointures, requêtes)
{:.alert-info}

**Attention** :  
Dans le cas d'une relation plusieurs-à-plusieurs (n:m), la table intermédiaire est indispensable pour représenter correctement la relation. Sans elle, on ne pourrait pas associer un client à plusieurs produits et vice-versa.
{:.alert-warning}

## 4. Le Modèle Physique de Données (MPD)

Le modèle physique de données est la version finale du modèle qui sera implémentée dans un SGBD (Système de Gestion de Base de Données). Il inclut les contraintes spécifiques à la technologie utilisée.

Le MPD traduit le MLD en un schéma directement exploitable par un SGBD spécifique (MySQL, PostgreSQL, Oracle, etc.). C'est à cette étape que l'on choisit précisément les types de données, les contraintes d'intégrité et les optimisations.
{:.alert-info}

### Règles de transformation MLD → MPD

**Transformation du MLD vers le MPD** :
{:.alert-warning}

1. Chaque table du MLD devient une table physique dans le SGBD
2. Les attributs sont précisés avec leurs types de données spécifiques au SGBD
3. Les contraintes d'intégrité sont exprimées selon la syntaxe du SGBD
4. Des éléments d'optimisation peuvent être ajoutés (index, partitions, etc.)
{:.alert-warning}

### Application à notre exemple Client-Produit-Commande

En reprenant notre exemple du MLD avec les tables Client, Produit et Commande, voici comment cela se traduit en MPD :

**Table Client**
{:.alert-info}

- numéro : Nombre entier, auto-incrémenté, clé primaire
- nom : Chaîne de 50 caractères maximum, obligatoire
- prénom : Chaîne de 50 caractères maximum, obligatoire
- email : Chaîne de 100 caractères maximum, obligatoire, unique
- téléphone : Chaîne de 15 caractères maximum, facultatif
{:.alert-info}

**Table Produit**
{:.alert-info}

- référence : Nombre entier, auto-incrémenté, clé primaire
- nom : Chaîne de 100 caractères maximum, obligatoire
- description : Texte de longueur variable, facultatif
- prix_unitaire : Nombre décimal (10 chiffres dont 2 décimales), obligatoire
- stock : Nombre entier, obligatoire, valeur par défaut = 0
{:.alert-info}

**Table Commande**
{:.alert-info}

- numéro : Nombre entier, auto-incrémenté, clé primaire
- date_commande : Date et heure, obligatoire, valeur par défaut = date actuelle
- quantité : Nombre entier, obligatoire
- numéro_client : Nombre entier, obligatoire, clé étrangère référençant Client.numéro
- référence_produit : Nombre entier, obligatoire, clé étrangère référençant Produit.référence
{:.alert-info}

![](images/mpd-client-produit-commande.svg)

**Attention aux spécificités du SGBD** :
{:.alert-warning}

- Chaque système de gestion de base de données a ses propres règles et syntaxes
- Les types de données peuvent avoir des noms et des limitations différentes
- Les contraintes d'intégrité sont implémentées différemment selon le système
{:.alert-warning}

**Optimisations possibles pour le MPD** :
{:.alert-info}

- Ajout d'index sur les colonnes fréquemment recherchées (comme l'email des clients)
- Définition de contraintes pour valider les données (par exemple, prix ≥ 0)
- Création de vues pour simplifier les requêtes complexes
- Définition de procédures pour les opérations récurrentes
{:.alert-info}

**Éléments clés du MPD** :
{:.alert-info}

- Définition des **types de données précis** avec leurs tailles et contraintes
- Ajout des **index** pour améliorer les performances des recherches
- Implémentation des **contraintes d'intégrité** (clés primaires, clés étrangères, etc.)
- Paramétrage spécifique au SGBD choisi
- Optimisation pour la gestion des données et des requêtes
{:.alert-info}

## Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce que MERISE ?", "options": ["Une méthode française de conception de systèmes d'information", "Un logiciel de modélisation de bases de données", "Un langage de programmation pour les bases de données"], "correct": 0}, {"question": "Quelle est la première étape de la méthode MERISE ?", "options": ["Le Modèle Conceptuel de Données (MCD)", "Le Modèle Logique de Données (MLD)", "Le Modèle Physique de Données (MPD)"], "correct": 0}, {"question": "Dans le MCD, que représente une entité ?", "options": ["Un objet du monde réel identifié de façon unique", "Une table dans la base de données", "Une contrainte d'intégrité"], "correct": 0}, {"question": "Qu'est-ce qu'une cardinalité dans le contexte de MERISE ?", "options": ["Le nombre minimum et maximum d'occurrences d'une entité par rapport à une autre", "Le nombre total d'attributs dans une entité", "Le nombre de tables dans un modèle de données"], "correct": 0}, {"question": "Dans une relation N:M (plusieurs à plusieurs) :", "options": ["Une entité peut être associée à plusieurs instances de l'autre entité, et vice versa", "Une entité ne peut être associée qu'à une seule instance de l'autre entité", "Une entité doit toujours être associée à au moins une instance de l'autre entité"], "correct": 0}, {"question": "Le MPD (Modèle Physique de Données) :", "options": ["Inclut les contraintes spécifiques à la technologie utilisée", "Est indépendant de toute technologie", "Est identique au MCD dans tous les cas"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 5. Challenge : Mise en pratique

Tu vas maintenant mettre en pratique tout ce que tu as appris sur la méthode MERISE en implémentant un système de gestion des commandes selon un MCD préétabli.

**Contexte** : Notre entreprise a conçu un nouveau système de gestion des commandes qui distingue clairement les commandes des lignes de commande pour corriger les limitations du système actuel.
{:.alert-info}

**Système proposé** :
{:.alert-info}

* Nous avons modélisé les entités **Client**, **Commande**, **Ligne_commande**, **Produit** et **Fournisseur**
* Les associations entre ces entités sont définies comme suit :
  * Un Client peut passer plusieurs Commandes (association "Passer")
  * Une Commande est composée de plusieurs Lignes_commande (association "Composer")
  * Une Ligne_commande concerne un seul Produit, et un Produit peut être concerné par plusieurs Lignes_commande (association "Concerner")
  * Un Produit est fourni par un seul Fournisseur, et un Fournisseur peut fournir plusieurs Produits (association "Fournir")
* Le système permet également de gérer directement l'association entre Client et Ligne_commande via l'association "Concerner"
{:.alert-info}

**Structure des entités** :
{:.alert-info}

* Client : Numéro (PK), Nom, Prénom, Email, Téléphone
* Commande : Numéro commande (PK), Date de commande
* Ligne_commande : Ref ligne commande (PK), Quantité
* Produit : Ref produit (PK), Nom, Description, Stock, Prix unitaire
* Fournisseur : SIRET (PK), Nom, Adresse
{:.alert-info}

**Le MCD fourni** :

![](images/challenge-mcd.png)

**Ta mission comprend plusieurs étapes** :
{:.alert-warning}

1. Analyser le MCD fourni :
   * Comprendre la structure des entités (Client, Commande, Ligne_commande, Produit, Fournisseur)
   * Identifier les associations (Passer, Composer, Concerner, Fournir) et leurs cardinalités
   * Vérifier la cohérence générale du modèle

2. Transformer le MCD en MLD (Modèle Logique de Données) :
   * Créer les tables correspondant à chaque entité
   * Gérer correctement les clés primaires et étrangères
   * Transformer les associations selon leurs cardinalités

3. Concevoir un MPD (Modèle Physique de Données) complet :
   * Définir les types de données pour tous les attributs
   * Établir les contraintes d'intégrité appropriées (ex : quantité positive obligatoire, prix positif)
   * Implémenter toutes les tables et leurs relations en SQL
{:.alert-warning}

````stepper
# Étape 1 : Analyser le MCD fourni
Étudie attentivement le MCD et identifie :
- Les cinq entités principales : Client, Commande, Ligne_commande, Produit, Fournisseur
- Les quatre associations : Passer, Composer, Concerner (double) et Fournir
- Les cardinalités de chaque association

# Étape 2 : Comprendre les associations spécifiques

- Identifie les entités, associations et cardinalités

# Étape 3 : Transformer en MLD
Transforme le MCD en MLD en suivant les règles de passage :

- Assure-toi si besoin de créer une table intermédiaire
- Pense bien à vérifier les clés primaires et les clés étrangères
- Assure-toi qu'on peut retrouver toutes les informations grâce aux clés étrangères

# Étape 4 : Élaborer le MPD détaillé
Précise tous les aspects techniques :
- Types de données (INT, VARCHAR, DECIMAL, DATE, etc.)
- Contraintes (NOT NULL, CHECK quantité > 0, etc.)
- Définition des clés primaires et étrangères
- Instructions SQL pour créer les tables et leurs relations
````

**Conseils pour réussir** :
{:.alert-info}

* Comprends bien le rôle de l'association "Concerner" qui relie le Client directement à la Ligne_commande
* Assure-toi de bien implémenter toutes les cardinalités telles qu'elles apparaissent dans le MCD
* Réfléchis bien à la structure de la table Ligne_commande qui devra contenir plusieurs clés étrangères
* Prends en compte la double association "Concerner" dans ton MLD
* N'oublie pas d'ajouter des contraintes d'intégrité pour garantir la cohérence des données
{:.alert-info}

## Critères de réussite

* Le MLD traduit fidèlement les entités et associations du MCD fourni
* La table Ligne_commande contient bien toutes les clés étrangères nécessaires
* Les cardinalités sont correctement respectées dans la transformation
* Le MPD inclut tous les éléments nécessaires (types, contraintes)
* Les instructions SQL sont syntaxiquement correctes et complètes
* La modélisation finale permet de répondre à tous les besoins exprimés dans le MCD
{:.alert-info}

**Pourquoi cette correction est importante ?**  
En séparant clairement l'entité Commande de ses lignes détaillées (Ligne_commande), tu appliques un principe fondamental de la modélisation relationnelle : gérer correctement les relations plusieurs-à-plusieurs. Cette structure permettra au système d'évoluer facilement pour intégrer de nouvelles fonctionnalités comme le calcul de totaux, le suivi des statuts de commande, ou même l'ajout de remises par ligne.
{:.alert-info}

---

[Voir la solution](solution){:.alert-info}
