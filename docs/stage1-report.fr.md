# Panelholic — Rapport d'étape 1

*Pour les collectionneurs accros de BD et de comics*

🇬🇧 [English](stage1-report.md) | 🇫🇷 **Français**

> Portfolio Project Holberton School — Stage 1 : formation de l'équipe, brainstorming et MVP
> Auteur : Thomas Corbel

---

## Sommaire

1. [Formation de l'équipe](#1-formation-de-léquipe)
2. [Brainstorming](#2-brainstorming)
3. [Décision et affinage du MVP](#3-décision-et-affinage-du-mvp)
4. [Résumé du MVP](#4-résumé-du-mvp)

---

## 1. Formation de l'équipe

### Présentation

Projet mené **en solo**.

**Parcours** : reconversion après des expériences en restauration et en grande distribution. Formation de développeur full-stack chez Holberton School (Rennes) depuis juin 2026, en partant de zéro. Langages pratiqués : C, Python, SQL, et JavaScript en cours d'apprentissage.

**Points forts** :
- **Créativité** : artiste, j'intègre mon univers visuel dans mes projets.
- **Rigueur** : j'ai besoin d'un cadre clair et je m'y tiens (normes de code Betty et PEP 8, procédures dans mes anciens métiers).
- **Envie d'apprendre** : quatre langages abordés en six mois, avec des projets personnels en parallèle.

**Centres d'intérêt** : dessin, univers de fantasy, jeux vidéo, lecture.

### Chef de projet

**Thomas Corbel.** Projet mené en solo : j'assure la coordination et le suivi de toutes les étapes.

### Règles de travail

- **Organisation** : suivi des tâches sur **GitHub Projects** (tableau Kanban : À faire / En cours / Terminé), relié au dépôt du projet.
- **Rythme** : sur les heures de formation dès que les projets de la semaine sont terminés, et en sessions courtes le soir. Le week-end est consacré au repos, pour tenir sur la durée.
- **Décisions et blocages** : je décide seul, avec une démarche par étapes :
  1. la documentation officielle (y compris en anglais) ;
  2. une IA, pour comprendre une notion ou débloquer une erreur ;
  3. les autres étudiants (entraide) ;
  4. le staff Holberton, pour les blocages persistants ou les choix importants.

### Échanges pendant la phase de développement

| Avec qui | Comment | Fréquence | Objectif |
|---|---|---|---|
| **Pairs** | Discord (appel vocal avec partage d'écran) | **1 fois par semaine** | Présenter l'avancement, faire relire une partie du code, recueillir des retours sur l'interface |
| **Pairs** | Discord (messages) | **Au besoin** | Débloquer un problème après avoir cherché seul (documentation, puis IA) |
| **Staff Holberton** | Google Meet ou Discord (appel) | **Toutes les 2 semaines**, et à chaque fin d'étape (Stage) | Faire valider l'avancement par rapport aux objectifs SMART, signaler les risques |
| **Staff Holberton** | Discord (messages) | **Au besoin** | Blocage persistant ou choix technique important |
| **Entourage** (famille, amis, connaissances) | De vive voix, en leur faisant tester l'application | **À chaque fonctionnalité terminée** | Tester l'application comme de vrais utilisateurs, recueillir des retours sur la facilité d'utilisation et l'interface |

L'avancement est visible en continu sur le tableau GitHub Projects du dépôt, ce qui permet aux pairs et au staff de suivre le projet entre deux points.

### Rôles techniques

J'endosse les trois rôles, avec un niveau équivalent dans chacun, ce qui correspond au profil full-stack que je vise. Je les enchaîne dans cet ordre :

1. **Designer UI** : je maquette d'abord les écrans sur Figma (version ordinateur et mobile). Les maquettes fixent ce que l'application doit afficher, donc les données dont elle a besoin.
2. **Développeur back-end** : je conçois ensuite la base de données et le serveur (API). Le front a besoin de ces données pour fonctionner.
3. **Développeur front-end** : je code enfin les pages et je les relie à l'API pour les rendre dynamiques.

### Parties prenantes

| Partie prenante | Rôle | Impact sur le projet |
|---|---|---|
| Thomas Corbel | Chef de projet et développeur | Total : conçoit, développe et livre |
| Staff Holberton | Encadre et valide les étapes | Fort : fixe le cadre et les échéances, valide le rendu |
| Jury RNCP (titre DWWM) | Évalue le projet pour le titre professionnel | Fort : le projet doit couvrir les compétences du référentiel |
| Collectionneurs de BD et de comics | Utilisateurs cibles de l'application | Fort : leurs besoins définissent les fonctionnalités |

---

## 2. Brainstorming

### Méthode

- **Carte mentale** à partir de mes centres d'intérêt (dessin, fantasy, jeux vidéo, lecture, metal).
- **Problèmes réels** : partir de difficultés vécues, par moi ou mon entourage.
- **SCAMPER** : l'idée 4 vient de la **combinaison** du principe de l'idée 1 (une collection avec des cases manquantes) avec le metal.
- Chaque idée est reformulée en question **« Comment pourrait-on… ? »**.

### Carte mentale

```mermaid
mindmap
  root((Brainstorming))
    Passions
      Dessin et lecture
        BD, comics, manga
          Idée 1 - Gestionnaire de collections
      Fantasy et jeux de rôle
        Maître du jeu
          Idée 2 - Plateforme pour MJ
      Metal
        Goût pour le classement
          SCAMPER - Combiner avec l'idée 1
            Idée 4 - Album Panini du metal
    Problèmes réels
      Entourage
        Accessibilité des lieux
          Idée 3 - Répertoire de lieux accessibles
```

### Idées explorées

**Idée 1 — Gestionnaire de collections BD / comics / manga**
- *Problème* : un collectionneur qui suit beaucoup de séries ne sait plus, devant un rayon, quels tomes il possède et lesquels lui manquent.
- *Comment pourrait-on* aider un collectionneur à savoir en un coup d'œil où il en est dans chacune de ses séries ?
- *Fonctionnalités imaginées* : répertorier ses séries et ses tomes, afficher les tomes manquants en transparence, détails des tomes (auteur, illustrateur, dates), prix moyen des manquants, où les trouver.

**Idée 2 — Plateforme pour maîtres du jeu (jeux de rôle)**
- *Problème* : le maître du jeu jongle entre ses notes, ses cartes, les inventaires des joueurs et son scénario, et doit improviser quand les joueurs sortent du chemin prévu.
- *Comment pourrait-on* aider un maître du jeu à préparer, gérer et partager sa partie depuis un seul outil ?
- *Fonctionnalités imaginées* : partage de cartes et d'inventaires avec les joueurs, interface pour structurer un scénario, IA d'aide à l'improvisation. Outil générique, adaptable à n'importe quel jeu, sans contenu soumis à des droits d'auteur.

**Idée 3 — Répertoire de lieux accessibles**
- *Problème* : une personne en situation de handicap ne sait pas, avant de se déplacer, si un lieu lui est accessible.
- *Comment pourrait-on* aider une personne en situation de handicap à savoir à l'avance si un lieu lui est adapté ?
- *Données* : disponibles via l'API publique Acceslibre.
- *Point ouvert* : ce service public couvre déjà le besoin. La valeur ajoutée reste à définir et demanderait d'interroger des personnes concernées.

**Idée 4 — L'album Panini du metal**
- *Problème* : les sous-genres du metal sont nombreux, liés entre eux, et il est difficile de s'y retrouver.
- *Comment pourrait-on* faire découvrir l'histoire et les liens entre les sous-genres du metal de façon ludique ?
- *Principe* : chaque sous-genre est une vignette à collectionner (histoire, influences, liens), débloquée quand l'utilisateur écoute des groupes de ce sous-genre.
- *Point ouvert* : savoir ce que l'utilisateur a écouté (connexion à un service d'écoute ou déclaration manuelle).

### Critères d'évaluation

Chaque idée est notée de 1 à 5 par critère. Plus la note est haute, mieux c'est (pour les risques, 5 = peu de risques).

| Critère | Question posée |
|---|---|
| Faisabilité | Puis-je la réaliser seul avant mars 2027 ? |
| Couverture RNCP | Demande-t-elle un front, un serveur, une base SQL et du NoSQL ? |
| Impact | Résout-elle un vrai problème pour de vrais utilisateurs ? |
| Motivation | Ai-je envie d'y passer des mois ? |
| Risques | Dépend-elle de choses que je ne maîtrise pas ? |

### Classement

| Rang | Idée | Faisabilité | RNCP | Impact | Motivation | Risques | **Total** |
|---|---|---|---|---|---|---|---|
| 1 | Collections BD / comics / manga | 5 | 4 | 4 | 5 | 3 | **21/25** |
| 2 | Album Panini du metal | 4 | 4 | 3 | 4 | 3 | **18/25** |
| 3 | Plateforme pour maîtres du jeu | 2 | 5 | 2 | 4 | 2 | **15/25** |
| 4 | Répertoire de lieux accessibles | 3 | 4 | 3 | 2 | 2 | **14/25** |

### Raisons du rejet des autres idées

- **Album Panini du metal** : plus proche du jeu que de l'outil, avec un gros travail de contenu à rédiger (histoire de dizaines de sous-genres) et une dépendance à un service d'écoute.
- **Plateforme pour maîtres du jeu** : trop ambitieuse pour un projet solo dans le temps imparti (temps réel, cartes, IA). Sur un marché occupé par des outils établis et très complets, se démarquer demanderait des fonctionnalités encore plus avancées.
- **Répertoire de lieux accessibles** : fait doublon avec un service public gratuit (Acceslibre), sans valeur ajoutée identifiée à ce stade. La trouver demanderait une enquête préalable auprès des personnes concernées, un sujet que je ne connais pas encore assez.

Les idées non retenues pourront être développées plus tard, comme projets personnels.

---

## 3. Décision et affinage du MVP

### Problème

Un collectionneur qui suit de nombreuses séries de BD et de comics, souvent commencées sans être terminées, ne sait plus quels tomes il possède et lesquels lui manquent. Devant un rayon en librairie ou en boutique, il risque d'acheter un doublon ou de passer à côté du tome qui lui manque.

### Solution

Une application web où le collectionneur enregistre ses séries et les tomes qu'il possède. L'application propose deux vues :
- **La bibliothèque** : toutes ses séries rangées sur des étagères virtuelles. Chaque série apparaît comme une rangée de tranches, et les tomes manquants y sont visibles en transparence. Le collectionneur voit en un coup d'œil l'état de toute sa collection.
- **La fiche série** : un clic sur une série ouvre le détail de ses tomes (couvertures, auteur, illustrateur, date de parution), avec les tomes manquants en transparence.

### Public cible

Les lecteurs et collectionneurs de BD et de comics qui suivent plusieurs séries en même temps et ont du mal à garder une vue claire de leur collection. Ce sont des adultes, passionnés, qui achètent régulièrement en librairie, en boutique spécialisée ou d'occasion.

**Utilisateur type** : un collectionneur qui a une vingtaine de séries en cours, souvent incomplètes, et qui veut savoir avant un achat ce qui lui manque.

### Type d'application

Application web **responsive**, conçue en **mobile first** (pensée d'abord pour l'écran du téléphone, puis adaptée à l'ordinateur), pour être consultée aussi bien chez soi que debout devant un rayon. Accessible depuis n'importe quel navigateur, sans installation.

### Pourquoi cette idée

Elle a obtenu la meilleure note de l'évaluation (21/25). C'est l'idée la plus équilibrée sur l'ensemble des critères :
- **Faisabilité (5/5)** : les fonctionnalités sont réalisables seul dans le temps de la formation.
- **Motivation (5/5)** : elle répond à un problème que je vis moi-même en tant que collectionneur.
- **Impact (4/5)** : elle résout un vrai problème pour un public identifié.
- **Couverture RNCP (4/5)** : elle mobilise le front-end, le back-end et une base de données relationnelle.
- **Risques (3/5)** : le principal risque, la disponibilité des données, se contourne grâce à la saisie manuelle.

### Concurrence et positionnement

Des applications de gestion de collections existent déjà, dont certaines dédiées à la BD : **BDGest**, **Bubble**, **BDovore**, ou des gestionnaires de collections généralistes. Elles sont surtout construites autour de **catalogues et de listes** (recherche d'albums, fiches, communauté, achat en ligne). J'ai moi-même utilisé BDGest en tant que collectionneur.

**Ce qui distingue ce projet :**
- **Une expérience visuelle avant tout** : la collection s'affiche comme une vraie étagère, avec les tranches des tomes et les manquants en transparence. On comprend l'état d'une série en un coup d'œil, sans lire de liste.
- **Pensée pour l'usage en boutique** : conception mobile first, pour répondre vite à la question « est-ce que je l'ai déjà ? » devant un rayon.
- **La simplicité** : le MVP se concentre sur l'essentiel (sa collection et ses manquants), sans catalogue communautaire ni vente.
- **Une interface conçue par un artiste**, avec une direction graphique travaillée.

### Fonctionnalités clés et objectifs SMART

1. **Compte utilisateur** : d'ici **fin décembre 2026**, un utilisateur peut créer un compte, se connecter et se déconnecter de façon sécurisée (mot de passe chiffré, vérification de toutes les entrées). Chaque utilisateur n'accède qu'à sa propre collection.
2. **Gestion de la collection** : d'ici **mi-janvier 2027**, un utilisateur connecté peut ajouter, modifier et supprimer ses séries et ses tomes, avec au minimum le titre, le numéro de tome, l'auteur et l'illustrateur.
3. **Vue bibliothèque** : d'ici **fin janvier 2027**, toutes les séries de l'utilisateur s'affichent sur des étagères sous forme de tranches, avec les tomes manquants en transparence, sur téléphone comme sur ordinateur.
4. **Fiche série** : d'ici **mi-février 2027**, un clic sur une série affiche le détail de ses tomes. Les couvertures et les informations sont récupérées automatiquement par API quand elles existent, et saisies à la main sinon.

Fin février – mars 2027 : tests, corrections et rédaction du dossier de projet RNCP.

### Périmètre

**Dans le périmètre (MVP)** :
- une application web responsive (téléphone et ordinateur) ;
- un compte utilisateur sécurisé (inscription, connexion, déconnexion) ;
- la gestion de sa collection de **BD et de comics** : ajout, modification et suppression de séries et de tomes ;
- la vue bibliothèque (étagères et tranches, manquants en transparence) ;
- la fiche série, avec récupération automatique des couvertures et des informations par API, et saisie manuelle en secours.

**Hors périmètre (versions futures)** :
- les mangas ;
- le prix moyen des tomes manquants ;
- où trouver les tomes manquants (boutiques, sites de vente) ;
- une application mobile native (à installer depuis un store) ;
- les fonctions sociales (partager sa collection, échanger avec d'autres collectionneurs).

### Risques et solutions

| Risque | Solution pour le réduire |
|---|---|
| **Données incomplètes** : les API couvrent mal la BD franco-belge. | La saisie manuelle reste toujours possible. Les API ne sont qu'un bonus. |
| **Dépendance aux API externes** : limites d'appels, panne, conditions d'utilisation (usage non commercial pour Comic Vine). | Garder en mémoire les résultats déjà récupérés dans une base NoSQL (cache), pour ne pas rappeler l'API à chaque fois. Respecter les conditions d'utilisation. |
| **Temps limité** : projet solo, en parallèle des autres projets de la formation et de la recherche d'alternance. | Suivi sur GitHub Projects, échéances SMART, périmètre strict. Tout ajout passe dans les versions futures. |
| **Technologies à approfondir** : Docker et l'authentification déjà pratiqués sur le projet HBntory (back-office en Flask avec PostgreSQL), JavaScript étudié. Un projet complet en solo demandera d'aller plus loin (serveur JavaScript si ce choix est retenu, tests automatisés). | S'appuyer sur l'expérience HBntory, et approfondir au fur et à mesure en appliquant la démarche définie dans les règles de travail. |
| **Concurrence** : des applications établies existent déjà (BDGest, Bubble…). | Miser sur la différence visuelle (étagère, tranches, transparence) et l'usage en boutique, plutôt que sur l'exhaustivité du catalogue. |
| **Sécurité** : failles classiques (injection SQL, XSS). | Requêtes paramétrées, validation de toutes les entrées, suivi des recommandations OWASP et ANSSI. |

---

## 4. Résumé du MVP

**Le problème** : les collectionneurs de BD et de comics qui suivent de nombreuses séries perdent le fil de leur collection. Devant un rayon, ils ne savent plus quels tomes ils possèdent, ce qui mène à des doublons ou à des tomes manqués.

**La solution** : une application web responsive qui affiche toute la collection sous forme de bibliothèque virtuelle. Chaque série est une rangée de tranches, et les tomes manquants apparaissent en transparence. Une fiche détaillée par série complète la vue, avec des informations récupérées automatiquement par API ou saisies à la main.

**Pourquoi ce choix** : c'est l'idée la mieux notée du brainstorming (21/25). Face aux applications existantes, centrées sur des catalogues et des listes, elle se démarque par une expérience visuelle de bibliothèque. Elle est faisable seul dans le temps de la formation, elle part d'un problème que je vis moi-même, et elle mobilise l'ensemble des compétences d'un développeur web : maquettage, front-end, back-end, base de données relationnelle et NoSQL, sécurité.

**Impact potentiel** : un outil simple et visuel qui fait gagner du temps aux collectionneurs et leur évite des achats inutiles. Le MVP pose une base solide pour des évolutions futures : prise en charge des mangas, estimation des prix, recherche des tomes manquants, fonctions sociales.
