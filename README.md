# SCHOOL OS

**La gestion d’une école préscolaire et primaire, réunie dans un seul outil.** Projet conçu pour la Côte d’Ivoire.

> **Un élève, un dossier permanent, un historique complet et une information fiable à chaque étape de sa scolarité.**

Ce dépôt présente le projet. Le code source et la documentation de travail sont privés.

## Le problème

Dans beaucoup d’écoles, les informations sont dispersées entre cahiers, fichiers Excel, reçus papier et applications séparées. Le dossier d’un élève est difficile à retrouver, les recopies créent des erreurs et les paiements se suivent mal.

## Ce que le projet apporte

| Pour | Bénéfice attendu |
| --- | --- |
| La direction | Une vue d’ensemble des effectifs, de la pédagogie et des finances |
| Le secrétariat | Des inscriptions et réinscriptions sans ressaisie |
| Les enseignants | L’appel et les notes de leurs classes, même avec une connexion instable |
| La comptabilité | Des factures, paiements et reçus traçables |
| Les familles | Un suivi clair de leurs enfants |

## Fonctionnalités prévues

- **Vie de l’école :** années scolaires, classes, effectifs, personnel
- **Élèves et familles :** dossier permanent, inscriptions, réinscriptions, responsables
- **Pédagogie :** matières, emplois du temps, évaluations, notes, bulletins, suivi des compétences au préscolaire
- **Quotidien :** présences, absences et retards
- **Finances :** frais de scolarité et annexes, facturation, encaissements
- **Relations :** portail parents, annonces et notifications
- **Pilotage :** documents, tableaux de bord et rapports

Certaines fonctions, comme le ramassage scolaire, sont des modules que chaque école active selon ses besoins.

## Trois principes

1. **La sécurité d’abord.** L’application traite des données d’enfants et de familles : la sécurité passe avant le confort et les délais. Chacun ne voit que ce dont il a besoin.
2. **Utilisable avec peu de réseau.** Certaines tâches, comme l’appel, continuent sans Internet et sont envoyées au retour de la connexion.
3. **Simple.** L’interface s’adresse à des personnes sans formation technique.

## Choix techniques

| Partie | Technologie |
| --- | --- |
| Serveur | Rust |
| Base de données | PostgreSQL |
| Interface | Next.js et TypeScript |
| Accès | Application web installable sur ordinateur, tablette et téléphone |

## Où en est le projet

| Étape | État |
| --- | --- |
| Conception | Terminée dans sa première version, affinée avec chaque module |
| Socle technique du serveur | Réalisé |
| Comptes et accès | En cours |
| Autres modules | À venir |

L’application n’est pas encore utilisable dans une école.

## Droits

© 2026 Julien Loukou. Tous droits réservés. Ce contenu peut être lu, mais pas réutilisé sans autorisation.
