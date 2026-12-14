# Panelholic — Planification du projet (Stage 2)

🇬🇧 [English](stage2-planning.md) | 🇫🇷 **Français**

> Portfolio Project Holberton School — Auteur : Thomas Corbel

---

## Rappel du projet

**Panelholic** est une application web responsive pour les collectionneurs de BD et de comics. Elle affiche la collection sous forme de bibliothèque virtuelle : chaque série est une rangée de tranches, et les tomes manquants apparaissent en transparence.

Le projet est mené en solo, avec une échéance finale en mars 2027 : le passage du titre professionnel Développeur Web et Web Mobile (RNCP niveau 5).

Le détail de l'idée, du périmètre et des risques se trouve dans le [Rapport d'étape 1](stage1-report.fr.md).

---

## Plan de haut niveau

### Calendrier

| Étape | Période | Jalons / livrables |
|---|---|---|
| **Stage 1** — Développement de l'idée | 30 nov. – 11 déc. 2026 | ✅ Rapport d'étape 1 validé, nom de l'application choisi (Panelholic) |
| **Stage 2** — Planification | Décembre 2026 | Plan du projet (ce document) |
| **Stage 3** — Documentation technique | 14 déc. 2026 – 15 janv. 2027 | Documentation technique : maquettes, base de données, architecture |
| ↳ *Développement anticipé* | *En parallèle du Stage 3* | 🏁 **Fin décembre** : compte utilisateur · 🏁 **Mi-janvier** : gestion de la collection |
| **Stage 4** — Développement du MVP | 18 janv. – 26 févr. 2027 | 🏁 **Fin janvier** : vue bibliothèque · 🏁 **Mi-février** : fiche série · Fin février : tests et corrections |
| **Stage 5** — Clôture du projet | 1er – 18 mars 2027 | Vidéo de présentation, dossier de projet RNCP, passage du titre |

### Diagramme de Gantt

```mermaid
gantt
    title Panelholic — Plan du projet
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Stage 1
    Développement de l’idée        :done, s1, 2026-11-30, 2026-12-11

    section Stage 2
    Planification                  :active, s2, 2026-12-14, 3d

    section Stage 3
    Documentation technique        :s3, 2026-12-14, 2027-01-15
    Développement anticipé         :dev, 2026-12-16, 2027-01-15
    Compte utilisateur             :milestone, m1, 2026-12-31, 0d
    Gestion de la collection       :milestone, m2, 2027-01-15, 0d

    section Stage 4
    Développement du MVP           :s4, 2027-01-18, 2027-02-26
    Vue bibliothèque               :milestone, m3, 2027-01-31, 0d
    Fiche série                    :milestone, m4, 2027-02-15, 0d

    section Stage 5
    Clôture du projet              :s5, 2027-03-01, 2027-03-18
```

### Pourquoi commencer le développement pendant le Stage 3

Le passage du titre RNCP en mars demande un projet terminé et un dossier de projet de 30 à 50 pages. Commencer le développement dès la fin décembre, en parallèle de la documentation technique, laisse du temps pour les tests, les corrections et la rédaction du dossier.

Les deux premières fonctionnalités (compte utilisateur et gestion de la collection) sont aussi celles qui demandent le moins de choix d'interface. Elles peuvent donc avancer pendant que les maquettes et la documentation se finalisent.

### Suivi de l'avancement

- **Au quotidien** : tableau Kanban GitHub Projects relié au dépôt (À faire / En cours / Terminé).
- **Points réguliers** : une fois par semaine avec les pairs, toutes les deux semaines avec le staff, et à chaque fin d'étape (voir les échanges détaillés dans le [Rapport d'étape 1](stage1-report.fr.md)).
- **Tests utilisateurs** : l'entourage teste l'application à chaque fonctionnalité terminée.
