# CampusConnect

> Plateforme pour découvrir les événements universitaires et s'y inscrire.
> Projet fil rouge réalisé en Scrum dans le cadre des TD de gestion de projet Agile (EFREI Bordeaux).

## Présentation et objectifs

Sur le campus, les événements (soirées BDE, conférences, activités d'associations, événements de l'administration) sont annoncés sur des canaux dispersés : les étudiants passent à côté d'activités qui les intéressent et les organisateurs manquent de visibilité.

CampusConnect vise à :

- centraliser les événements du campus en un seul endroit ;
- permettre à un étudiant de trouver rapidement un événement (consultation, recherche, filtres) ;
- simplifier l'inscription à un événement et la réservation d'une place ;
- donner aux organisateurs un outil simple pour créer et modifier leurs événements.

**Acteurs :** Étudiant, Organisateur (BDE, association, administration), Administrateur (BDE, attribue le rôle organisateur).

## État réel du projet

🟡 **Phase de conception.**

Aucune fonctionnalité n'est développée de bout en bout à ce jour : le dépôt contient des premières pages HTML (formulaires sans back) proposées par Pull Request, ainsi que la documentation du projet : notes de sprint (`SPRINT_NOTES.md`) et diagrammes UML de conception (`docs/uml/`). Les statuts « Terminé » visibles dans Jira pendant le Sprint 1 correspondent à un avancement simulé dans le cadre des TD, pas à du code livré.

Les choix techniques (langages, frameworks, hébergement) restent à définir par l'équipe. Il n'y a donc pas encore d'instructions d'installation.

## Sprint en cours

**CC Sprint 1** (du 25 novembre au 23 décembre 2026) — tableau Jira : [projet CCG1](https://efrei-team-matheo.atlassian.net/jira/software/projects/CCG1/).

**Sprint Goal :** l'étudiant peut créer son compte, se connecter, découvrir les événements publiés par les organisateurs et y réserver sa place : une première version réellement utilisable de CampusConnect.

| User Story | Responsable | Branche |
| --- | --- | --- |
| [CCG1-17](https://efrei-team-matheo.atlassian.net/browse/CCG1-17) Se créer un compte | Julio (Jules) | `feature/CCG1-17-register` |
| [CCG1-18](https://efrei-team-matheo.atlassian.net/browse/CCG1-18) Se connecter | Julio (Jules) | `feature/CCG1-18-login` |
| [CCG1-19](https://efrei-team-matheo.atlassian.net/browse/CCG1-19) Création d'événement | Mathéo | à créer |
| [CCG1-20](https://efrei-team-matheo.atlassian.net/browse/CCG1-20) S'inscrire à un événement | Theo | à créer |
| [CCG1-14](https://efrei-team-matheo.atlassian.net/browse/CCG1-14) Consulter les événements | Adrian | à créer |

Dépendances : la connexion (CCG1-18) suppose un compte existant (CCG1-17) ; l'inscription à un événement (CCG1-20) suppose d'être connecté et que des événements aient été créés (CCG1-19) et soient consultables (CCG1-14).

Le suivi technique (PR, revues) est dans l'onglet **Projects** du dépôt ; Jira reste la référence du Sprint Backlog.

## Fonctionnalités envisagées

Toutes les fonctionnalités ci-dessous sont **prévues** et non implémentées.

| Fonctionnalité | Acteur | User Story Jira |
| --- | --- | --- |
| Consulter la liste des événements à venir | Étudiant | [CCG1-14](https://efrei-team-matheo.atlassian.net/browse/CCG1-14) |
| Rechercher un événement par mot-clé | Étudiant | [CCG1-15](https://efrei-team-matheo.atlassian.net/browse/CCG1-15) |
| Filtrer les événements par catégorie | Étudiant | [CCG1-16](https://efrei-team-matheo.atlassian.net/browse/CCG1-16) |
| S'inscrire à un événement | Étudiant | [CCG1-20](https://efrei-team-matheo.atlassian.net/browse/CCG1-20) |
| Créer un événement | Organisateur | [CCG1-19](https://efrei-team-matheo.atlassian.net/browse/CCG1-19) |
| Modifier ses événements | Organisateur | [CCG1-21](https://efrei-team-matheo.atlassian.net/browse/CCG1-21) |
| Créer un compte / se connecter | Tous | [CCG1-17](https://efrei-team-matheo.atlassian.net/browse/CCG1-17), [CCG1-18](https://efrei-team-matheo.atlassian.net/browse/CCG1-18) |

## Outils

| Outil | Usage |
| --- | --- |
| **Jira** | Product Backlog, User Stories, Sprints : [projet CCG1](https://efrei-team-matheo.atlassian.net/jira/software/projects/CCG1/) |
| **Confluence** | Documentation fonctionnelle, technique et Agile |
| **GitHub** | Ce dépôt : code, sources UML, Pull Requests et revues de code, tableau Kanban (GitHub Projects) |
| **PlantUML** | Diagrammes UML versionnés sous forme de texte (`docs/uml/*.puml`) |

## Documentation

### Confluence

- [01 — Présentation du projet](https://efrei-team-matheo.atlassian.net/wiki/spaces/~CCG1/pages/15073347)
- [02 — Documentation fonctionnelle](https://efrei-team-matheo.atlassian.net/wiki/spaces/~CCG1/pages/15106076) (dont la spécification de CCG1-20)
- [03 — Documentation technique](https://efrei-team-matheo.atlassian.net/wiki/spaces/~CCG1/pages/15073378)
- [04 — Gestion Agile](https://efrei-team-matheo.atlassian.net/wiki/spaces/~CCG1/pages/15269914)
- [05 — Guide utilisateur](https://efrei-team-matheo.atlassian.net/wiki/spaces/~CCG1/pages/15007815)

### Diagrammes UML

Les sources modifiables sont dans [`docs/uml/`](docs/uml/). Les images ci-dessous sont générées à partir de ces sources par le serveur PlantUML ; après modification d'un `.puml`, régénérer le lien de l'image (extension PlantUML de VS Code ou plantuml.com).

| Diagramme | Source |
| --- | --- |
| Cas d'utilisation | [`docs/uml/cas-utilisation.puml`](docs/uml/cas-utilisation.puml) |
| Classes | [`docs/uml/classes.puml`](docs/uml/classes.puml) |
| Séquence : inscription à un événement | [`docs/uml/sequence-inscription.puml`](docs/uml/sequence-inscription.puml) |

<details>
<summary>Diagramme de cas d'utilisation</summary>

![Diagramme de cas d'utilisation](https://www.plantuml.com/plantuml/svg/XLJBRjD05DtFLrnbarGY5QbugufQt1GXWK2DoWe93VQDCtGyOysCWGeXiUsU3s3hFN_WF-5Bk6F7aub9ooAlUywvZtElSs8TDwug9AJSJYidfB3S2QtO619Ub9LDj5AOElZpuoUS2PuRNXG86Ne1PEDToRbMgV-gk1IkgIsylMXktbqkbZ0fZVw43b11kUQsoq1iB3t_7XX1Y1gZTP0rzMUKkYoR-e19N3bmcl1yJP0ms1PWzageabCpKFBqYkUuTDSImSDSvH8ZWbtpJ7yHAeSLbnOPuwdJ1aRDZQiomPKR0OsosFpeqJScvyfFXfLf2N6W9vrcXQ2OCsqK9i_F5WSjkGKO2-t0QCVD4NnZ09N5r5inIanJeu5AaIL5wV2zcYJ9YzbqzhZBTfbyI5eW5YrR0tqsD47m90XUwPmwY8jePIj9P91eWJnkQeK5AcU3-a5KRaEECrnWkaRZNxxLA4D8y30as7BZ3ET2EaDoMWpT3rr8hcdnGVueo3V4dNd7GjdKq0L0y-kM1exkXmmlD-JzFkzh_kbsUeExjL_hJAm4IUqjrXtDWhZdnlfJvupuMBNUWsb-qxiUtfStJTFXVcUilqMOJkVHyeVXRiN_allL3P5e9qEeztiO3owo-Fnt6zY7T0xkGu8zh7r6Gcz-T1PLXCF3RGru1iV7GgMood0-Pts1_t32rkwcHMUz8MuV5K_6hmvLrd7x0xwRU48Vz9_A_W80)

</details>

<details>
<summary>Diagramme de classes</summary>

![Diagramme de classes](https://www.plantuml.com/plantuml/svg/ZPHHRXen48RVVOeHBoIjGEqhQgCWG0rI2H610pYx0rXTsnjxJ5gbaNg87g2FvHnxavwauzsmcAQg-cRF_9xvF3FsfIVfAEW2ia9wZrvqOIHr6Vp86eCPmQzlts6ivCP9hH5oJ8GpcrS_YyPeJOObAMjW04wX0TD5Ju0cimv1wRAezXeDLNlXFobJIeu7VYjp-w3C1jQoy2YsYaEXBkaBQAIjpRqGQ8A6XUKqZm9WiboDfyFh9I_dYm_3w-djS3bPBNWx7C-cl5qk6iEJ43Keh4WLoal2uEe8FL0vCof3zSPOpRjRSanH6r1BLRGcU0n6tGTygdtQqXXlulMlPBR5quCkCWvgr6Fs2OLSISxLRETk8yqpJIlPeS5Ocl_2oz5dJXqgdJeuw1M7ZGnZNY-LnjfHA0odqaoMCbE4C_cvJVKQoa9cw1VSDUP5VtQU-DWuijn3fDfyP_cIqXolEJL7gh_S8hAbaeIGGwGTUlUrrpiMxONdf7wfjzUxWCxRJbDzaSfgCn_jlEdtNtMIQW_0DZA42t58-OVw51hNQtuHeTQtOVvre7uLpiG3mbX2BXmHTzIkKo6NQ6MWsXyGM5zY890xgnpSXsumiPCg2StFXm_igdq3mTwpp0RkJrixRjgHiPdXypu_fXmYo3EEKvijHPfMof5Upi7xT69OeIsp02VZwRpZWSkx2Plli-AZyXJjaeY3nf6iViHgh9NJw5WWTvZ523VEve5_cVc3GPVmNVAAVoNn6m00)

</details>

<details>
<summary>Diagramme de séquence — inscription</summary>

![Diagramme de séquence](https://www.plantuml.com/plantuml/svg/TLIxRjj04EplAnPgA05MaAGKaC0MPGG27DYmOLTkJiUbV0vvnzn3JfdMVJuWPPXyGZhVd-HBiaVAob6A6nRaxEpCx2wFhUF6-Re2YvyzAe5JgQmmid5IAvP1pkl6srmhXSB1dw_VO27vsl2wHYWGR6ZxCfX1KWZXEtXwjflGAgnHEHZd-OStqxUl9qHw9UWrDr972g6flA-Q0VV2AmHPDrLeOntlFgWClqZh4AYLDlYAsKzIDPnaWBtZXNwGQWqbhomoxfrMlbwXOOmBfmsCmgFpXUHHXEYDX7Oo0cxXb169aq8syUjegHoQafER1rnrWElb475oiHn6qg7eBIkuuojk4KRp-2HZ1I52YxQ3BEQCdSBqFJ6IpNE_CGWLXuQl2PWDisA48MJiDOC5rbmHMqMuq3ekgyXTPIa-8gbWCIVycJHxdm4TJTUcyx6CiDDTZ_2u0nz1Kr405WpIQb0UjcT_LhvuISDr3pebp4bPId7NILxfE0vu-WLNMT-Vr3tzJhF8Aqah1DQRGzZ_WYYoTD76fASVxb4QuMIGoKreZImbci6ETYiLBSQ03bmF0heChVKLBMFdcyEc9nJTTjAULGx-BHcDwPxsls_b6C0Wm4iilTsxbct5JX3L975IAZUQQi9FqhN77WzDaFnqt9GRqYMaKwKZeuiYt7ZV9xm3EiaNDAQiMuO3QVbUToBUTICb04fJmaQkxnpeikS_wswvoBXp6FEVtQheGwjIcfgcn3SeulPSdFTEbabMZRPMhYfyrhmTSMxer0pjPFhx0XXCCQL1PN1DCcBPllqKjnNLenBd7z7QxdRZvWeHVjYZMtKGRYtZuP6tU-qDGrMmOthGxvRz1G00)

</details>

## Contribuer

1. **Partir d'un ticket Jira.** Tout changement est rattaché à une User Story ou une sous-tâche du projet CCG1.
2. **Créer une branche** préfixée par le type de changement et la clé du ticket : `docs/CCG1-20-…` pour la documentation, `feature/CCG1-18-login` pour une fonctionnalité. Ne jamais pousser directement sur `main`.
3. **Commits clairs** préfixés par la clé : `CCG1-20 : ajoute le diagramme de séquence`.
4. **Ouvrir une Pull Request** vers `main`, avec le lien du ticket Jira, et la faire relire par au moins un autre membre de l'équipe.
5. **Mettre à jour la documentation** : si un diagramme change, modifier le fichier `.puml` (pas l'image) et vérifier la cohérence avec la page Confluence concernée.
6. **Rester honnête sur l'état du projet** : ne pas annoncer comme terminée une fonctionnalité qui n'est pas développée.

## Équipe

| Membre | User Stories du Sprint 1 |
| --- | --- |
| Julio (Jules Lofficial, @PandaGuerrier) | CCG1-17, CCG1-18 |
| Mathéo Noguès | CCG1-19 |
| Theo | CCG1-20 |
| Adrian Chesneau | CCG1-14 |
