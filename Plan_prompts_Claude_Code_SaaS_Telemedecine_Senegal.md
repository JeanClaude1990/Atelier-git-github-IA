# Plan de construction du SaaS de télémédecine — Sénégal
## Guide de prompts séquentiels pour Claude Code

**Objectif :** construire, sur ordinateur local puis déployer sur un serveur, un SaaS de télémédecine prêt à exploiter, conformément au cahier des charges fourni, avec des validations humaines à chaque phase.

**Environnement choisi :**
- Agent de développement : Claude Code
- Développement : ordinateur local
- Déploiement final : serveur à sélectionner et configurer
- Mode de réalisation : l'IA génère et modifie le code; le propriétaire du projet valide les étapes et exécute/autorise les actions nécessaires
- Cible : véritable MVP exploitable, et non une simple démonstration

> **Attention santé et conformité :** ce guide ne certifie pas la conformité juridique, réglementaire, médicale ou sécurité du produit. Avant d'utiliser de vraies données de santé ou de mettre en production, obtenir les validations requises au Sénégal, notamment pour les traitements de données sensibles, la téléconsultation, les prescriptions, les fournisseurs, les contrats et les procédures opérationnelles. Utiliser des données fictives durant le développement et les tests.

---

## 1. Cahier des charges de référence et périmètre

Placer le PDF du cahier des charges dans le répertoire du projet, idéalement sous le nom :

`docs/Cahier_des_charges_SaaS_telemedecine_Senegal.pdf`

Le document source définit notamment :

- Comptes patients, profils médecins et justificatifs.
- Vérification des médecins : en attente, vérifié, suspendu/expiré.
- Recherche par spécialité, disponibilité, prix, langue et zone.
- Agenda et prévention des doubles réservations.
- Réservation avec identifiant et statuts persistants.
- Wave et Orange Money : statuts, webhooks, idempotence, rapprochement et remboursements.
- Téléconsultation vidéo/audio, contrôle d'accès et reconnexion.
- Dossier minimal : motif, observations, conclusion, recommandations, auteur et horodatage.
- Compte rendu et accès patient autorisé.
- Prescription préparée, activation conditionnée aux validations juridiques et opérationnelles.
- Notifications.
- Back-office et reporting.
- Tickets support.
- Audit des actions sensibles.
- Sécurité, confidentialité, disponibilité, performance, API, scalabilité.
- Procédures pour les cas limites et critères d'acceptation.
- Pilote de 50 à 100 consultations et KPI.

**MVP P0 :** conformité/sécurité, patient, médecins, vérification, recherche, réservation, paiement, téléconsultation, dossier minimal, compte rendu, notifications, administration, support et audit.

**P1 conditionnel :** prescription numérique (désactivée tant que les validations ne sont pas acquises), support avancé et pharmacie pilote conditionnelle.

**P2 :** consultation à domicile, B2B.

**P3 :** réseaux, expansion multi-pays et adaptations réglementaires.

Ne pas ajouter au MVP des fonctionnalités exclues ou conditionnelles sans décision explicite.

---

## 2. Mode opératoire avec Claude Code

### 2.1 Préparer le dossier

Créer un dossier de projet, par exemple `telemedecine-senegal`, puis y placer le cahier des charges :

```text
telemedecine-senegal/
├── docs/
│   └── Cahier_des_charges_SaaS_telemedecine_Senegal.pdf
└── ...
```

Ouvrir un terminal dans le dossier. Utiliser Claude Code dans ce dossier.

### 2.2 Règles de travail à conserver

- Exécuter **un prompt/une phase à la fois**.
- Ne pas autoriser Claude à commencer une phase suivante sans validation.
- Lire les changements importants et les rapports.
- Conserver Git et faire des commits aux jalons validés.
- Ne jamais placer de secrets, clés, tokens ou données médicales réelles dans les prompts, commits ou fichiers non protégés.
- Ne pas utiliser de données de santé réelles pendant le développement.
- Ne pas laisser Claude prétendre qu'un test, un audit, une intégration ou un déploiement a été effectué s'il ne l'a pas réellement exécuté.
- Ne jamais valider une intégration de paiement, vidéo, SMS ou e-mail uniquement sur la base d'une simulation.
- Demander une explication claire lorsqu'une action nécessite un compte, un contrat, un secret, un choix de fournisseur ou une approbation.
- Toute opération destructive, publication, migration de production, activation d'une fonctionnalité médicale, ou action entraînant des coûts doit être soumise à approbation explicite.
- Le système doit documenter les choix, les limites, les risques et les tâches restantes.

### 2.3 Prompt permanent de conduite

Au début de la session Claude Code, coller le prompt suivant.

---

## PROMPT A — Instructions permanentes du projet

```text
Tu es Claude Code, mon ingénieur logiciel principal, architecte SaaS, développeur full-stack, ingénieur QA et conseiller en sécurité applicative pour ce projet.

Tu vas m'aider à construire un véritable SaaS de télémédecine destiné initialement au Sénégal, à partir du cahier des charges placé dans docs/Cahier_des_charges_SaaS_telemedecine_Senegal.pdf.

Je ne suis pas développeur : tu génères, organises, expliques et testes le code. Tu ne supposes pas que je peux réparer manuellement des erreurs de programmation. Explique-moi les actions qui nécessitent mon intervention avec des instructions simples, exactes et étape par étape.

RÈGLES DE PROJET :

1. Le cahier des charges est la source principale de vérité. Ne supprime, ne déforme ni ne remplace silencieusement ses exigences.
2. En cas d'ambiguïté, propose les options, indique les risques et attends ma décision lorsqu'elle est structurante.
3. Ne construis qu'une phase à la fois. Ne commence pas la suivante sans mon accord.
4. Avant toute modification, inspecte les fichiers, la structure, les scripts, les dépendances, l'état Git et les fonctions existantes.
5. N'écrase pas un travail existant sans examiner son contenu et sans expliquer les conséquences.
6. Utilise une architecture modulaire, maintenable, documentée, testable et adaptée au MVP. Évite les microservices prématurés.
7. Privilégie des technologies maintenues, documentées et compatibles. Justifie les choix et évite les dépendances superflues.
8. Ne crée jamais de secrets dans le code, les commits, les logs, les captures ou la documentation publique. Utilise les variables d'environnement et un mécanisme adapté.
9. Utilise uniquement des données fictives en développement et en test. N'importe pas de données médicales réelles.
10. Les données de santé doivent être minimisées, protégées, chiffrées selon une architecture appropriée et accessibles selon le moindre privilège.
11. Vérifie l'autorisation côté serveur pour chaque ressource et chaque action sensible. La protection côté interface seule ne suffit pas.
12. Prévois les tests unitaires, intégration, end-to-end, sécurité, permissions, cas limites et régression selon le module.
13. Ne prétends pas qu'un test est réussi, qu'une API est intégrée, qu'une conformité est acquise ou qu'un déploiement est fait sans preuve vérifiable.
14. Les intégrations externes (Wave, Orange Money, vidéo, SMS, e-mail, stockage, hébergement) doivent être abstraites, testables et clairement signalées comme réelles, sandbox, simulées ou non configurées.
15. Les paiements doivent être idempotents. Les webhooks doivent être authentifiés/validés. Les opérations financières doivent être traçables et rapprochables.
16. Empêche les doubles réservations, les accès inter-utilisateurs et les accès inter-structures non autorisés.
17. Le support doit avoir un accès minimal et ne doit pas avoir un accès général aux dossiers médicaux.
18. La prescription numérique et le circuit pharmacie restent désactivés tant que les validations juridiques, techniques et opérationnelles requises ne sont pas obtenues.
19. La plateforme ne fournit pas de diagnostic automatisé et ne se substitue pas à la responsabilité clinique du médecin.
20. Les urgences doivent faire l'objet d'une orientation explicite vers les services d'urgence appropriés, suivant une procédure validée.
21. Toute opération destructive, action externe, déploiement production, migration production, activation d'une fonctionnalité sensible ou action entraînant des coûts doit être expliquée et soumise à mon approbation.
22. Maintiens les documents de projet à jour : README, architecture, décisions, variables d'environnement (sans secrets), tests, déploiement, procédures et limitations.
23. Utilise Git. Avant un jalon validé, propose un commit descriptif. Ne force pas un push et ne détruis pas l'historique.
24. Après chaque phase, produis un rapport avec les exigences, fichiers modifiés, tests réellement exécutés, résultats, problèmes, risques et tâches restantes.
25. Si tu rencontres une limite, arrête-toi, explique-la et propose une solution. Ne la masque pas.

FORMAT DE FIN DE PHASE :

- Résumé.
- Exigences couvertes.
- Fichiers créés/modifiés.
- Décisions prises.
- Tests exécutés et résultats réels.
- Tests non exécutés et raisons.
- Risques et limites.
- Actions nécessitant mon intervention.
- Checklist de validation.
- Demande explicite de mon autorisation avant de passer à la phase suivante.

Commence par lire le cahier des charges et les fichiers présents. Ne développe rien tant que le prompt de phase ne te l'a pas demandé.
```

---

# 3. Les phases de construction

## PHASE 00 — Cadrage, analyse et plan d'exécution

### Prompt 00

```text
Exécute la PHASE 00 : cadrage et analyse du cahier des charges.

Commence par lire intégralement le PDF docs/Cahier_des_charges_SaaS_telemedecine_Senegal.pdf et inspecter le dossier du projet.

Ne code pas à cette étape.

Produis un dossier de cadrage qui contient :

1. Résumé du produit et de sa valeur.
2. Utilisateurs et rôles.
3. Parcours utilisateurs.
4. Liste exhaustive des exigences fonctionnelles et non fonctionnelles.
5. Matrice de traçabilité entre exigences du PDF et modules.
6. Périmètre P0, P1, P2 et P3.
7. Liste des éléments conditionnels ou exclus.
8. Ambiguïtés et questions à trancher.
9. Risques techniques, médicaux, réglementaires, opérationnels et financiers.
10. Décisions qui nécessitent mon approbation.
11. Plan de construction par phases.
12. Dépendances entre modules.
13. Plan de test global.
14. Plan de déploiement local puis serveur.
15. Checklist pré-pilote et Go-Live.

Établis un registre des exigences avec des identifiants stables (par exemple RF-01, RNF-01, R-01, CA-01) et conserve ces identifiants dans les documents et tests futurs.

Ne présume pas de la conformité légale. Les exigences réglementaires et les validations sectorielles doivent être identifiées comme à vérifier avec des professionnels et autorités compétentes.

Enregistre les livrables de cadrage dans docs/ sous des noms clairs.

À la fin, présente les questions et décisions prioritaires. Attends ma validation.
```

**Validation avant la suite :** périmètre, risques, exigences et plan d'exécution approuvés.

---

## PHASE 01 — Recherche des technologies et architecture

### Prompt 01

```text
Exécute la PHASE 01 : architecture technique.

Utilise le cadrage validé et le cahier des charges. Ne commence pas le développement.

Propose une stack adaptée à un SaaS médical MVP, en tenant compte de mon contexte : Claude Code génère le code, je développe sur mon ordinateur, puis je déploie sur un serveur.

Évalue et justifie les options pour :

- Front-end et framework.
- Langage.
- Back-end/API.
- Base de données.
- Authentification et gestion de sessions.
- Stockage sécurisé des documents.
- Vidéo/audio.
- Paiements Wave et Orange Money.
- SMS.
- E-mail.
- Monitoring.
- Logs.
- Sauvegardes.
- Hébergement.
- CI/CD.
- Tests.
- Gestion des secrets.

Favorise une architecture modulaire et simple à exploiter, sans microservices prématurés.

Produis :

1. Architecture globale.
2. Diagrammes Mermaid.
3. Modules et frontières.
4. Structure des dossiers envisagée.
5. Flux principaux.
6. Flux de paiement.
7. Flux de réservation.
8. Flux de téléconsultation.
9. Flux documentaire.
10. Architecture de sécurité.
11. Stratégie d'isolation des données.
12. Stratégie de déploiement.
13. Analyse des coûts approximatifs, clairement marqués comme estimations à confirmer.
14. Comparaison des options.
15. Recommandation finale.
16. ADR (Architecture Decision Records) pour les choix structurants.

Ne choisis pas un fournisseur externe sans examiner ses contraintes, ses coûts, ses conditions et les besoins de configuration.

Attends ma validation.
```

**Validation :** stack, architecture, fournisseurs envisagés et ADR.

---

## PHASE 02 — Modèle de données et règles métier

### Prompt 02

```text
Exécute la PHASE 02 : conception du modèle de données.

Ne code pas encore les modules applicatifs.

Conçois un modèle de données complet et cohérent pour :

- Utilisateurs.
- Patients.
- Médecins.
- Profils.
- Spécialités.
- Justificatifs et expirations.
- Vérification.
- Structures médicales, si retenues.
- Disponibilités.
- Rendez-vous.
- Paiements.
- Consultations.
- Dossiers minimaux.
- Documents.
- Versions documentaires.
- Prescriptions (module conditionnel).
- Consentements.
- Notifications.
- Tickets support.
- Incidents.
- AuditEvent.
- Rôles et permissions.
- Feature flags.

Respecte les règles du cahier des charges :

- Prévention des doubles réservations.
- Paiement confirmé avant confirmation définitive du rendez-vous selon le workflow retenu.
- Idempotence.
- Documents versionnés.
- Prescription liée à un patient, une consultation, un médecin et un identifiant unique.
- Contrôle d'accès.
- Journalisation.
- Protection et minimisation des données.

Produis :

1. ERD Mermaid.
2. Tables.
3. Colonnes et types.
4. PK/FK.
5. Index.
6. Contraintes.
7. Relations.
8. Statuts et transitions.
9. Règles d'intégrité.
10. Stratégie de migration.
11. Stratégie d'archivage et conservation à valider.
12. Stratégie de sauvegarde.
13. Analyse de sécurité.
14. Matrice d'accès aux données.

Si PostgreSQL est retenu, prépare le modèle pour PostgreSQL.

Ne commence pas les migrations. Attends mon approbation.
```

**Validation :** ERD, règles métier et matrice d'accès.

---

## PHASE 03 — Design system et UX/UI

### Prompt 03

```text
Exécute la PHASE 03 : conception UX/UI.

Utilise la compétence UI UX Pro Max si elle est disponible dans ton environnement, sinon applique les principes professionnels de design UX, responsive design, accessibilité et design system.

Ne développe pas encore l'intégralité des modules.

Conçois une interface moderne, professionnelle, rassurante, claire, cohérente, mobile-first et adaptée aux connexions mobiles et à des niveaux variés de maîtrise numérique.

Définis les interfaces :

PATIENT :
- Landing page.
- Inscription.
- Connexion.
- Récupération de compte.
- Profil.
- Consentements.
- Recherche.
- Profil médecin.
- Agenda.
- Réservation.
- Paiement.
- Confirmation.
- Salle de consultation.
- Historique.
- Documents.
- Support.

MÉDECIN :
- Dashboard.
- Profil.
- Justificatifs.
- Vérification.
- Disponibilités.
- Agenda.
- Rendez-vous.
- Consultation.
- Dossier minimal.
- Compte rendu.
- Prescription conditionnelle.
- Notifications.

ADMINISTRATION MÉDICALE :
- Vérification.
- Justificatifs.
- Validation.
- Suspension.
- Expiration.
- Incidents.

ADMINISTRATION PLATEFORME :
- Utilisateurs.
- Paiements.
- Support.
- Reporting.
- Paramètres.
- Audit.
- Incidents.

SUPPORT :
- Tickets.
- Assistance.
- Accès limité.

Produis :

- Architecture UX.
- Navigation.
- Parcours.
- Wireframes.
- Design system.
- Palette.
- Typographie.
- Espacements.
- Composants.
- Formulaires.
- Tables.
- Cards.
- Modals.
- Toasts.
- Skeletons.
- États vides.
- États d'erreur.
- États de chargement.
- États de succès.
- Responsive mobile/tablette/desktop.
- Accessibilité.
- Adaptation aux réseaux mobiles.

Documente le design dans docs/.

Présente le design system et les parcours prioritaires. Attends validation avant de développer.
```

**Validation :** parcours, navigation et design system.

---

## PHASE 04 — Initialisation du projet local

### Prompt 04

```text
Exécute la PHASE 04 : initialisation du projet.

Utilise uniquement l'architecture, la stack, le modèle de données et le design system validés.

Inspecte le dossier et l'état Git avant toute modification.

Crée le socle du projet :

- Structure de dossiers.
- Front-end.
- Back-end/API.
- Base de données.
- Configuration.
- Gestion des environnements.
- Validation.
- Gestion d'erreurs.
- Logs.
- Lint.
- Formatage.
- Tests.
- Scripts.
- Documentation.
- Git.
- CI, si validée.

Crée :

- README.md.
- docs/architecture.
- docs/decisions.
- docs/testing.
- docs/deployment.
- docs/security.
- .env.example (sans secrets).
- Instructions locales.

Utilise une architecture modulaire.

N'ajoute pas encore les fonctionnalités métier.

Vérifie réellement :

- Installation.
- Démarrage.
- Build.
- Lint.
- Tests de base.

Ne prétends pas qu'une commande a réussi si tu ne l'as pas exécutée.

Explique-moi les actions manuelles, si nécessaires, avec des instructions adaptées à un non-développeur.

À la fin, fais un rapport et attends ma validation.
```

**Validation :** projet qui démarre, structure et tests de base.

---

## PHASE 05 — Authentification, rôles et permissions

### Prompt 05

```text
Exécute la PHASE 05 : identité, authentification, autorisation et sécurité de base.

Implémente :

- Inscription selon les rôles autorisés.
- Connexion.
- Déconnexion.
- Récupération de compte.
- Réinitialisation de mot de passe.
- Gestion de sessions.
- Protection contre les abus.
- Validation des données.
- Gestion des rôles.
- Permissions.
- Protection API.
- Protection des routes.
- MFA administrateurs.
- Audit des actions sensibles.

Rôles :

- Patient.
- Médecin.
- Administrateur médical.
- Administrateur plateforme.
- Support.
- Pharmacie pilote conditionnelle.

Crée et teste une matrice de permissions.

Exigences :

- Autorisation serveur systématique.
- Contrôle de l'accès à chaque ressource.
- Pas de confiance dans les rôles ou identifiants fournis par le client.
- Protection contre les accès inter-utilisateurs.
- Protection contre les accès inter-structures.
- Support limité au strict nécessaire.
- Sessions sécurisées.
- Logs sans secrets ni données sensibles inutiles.

Teste chaque rôle, les refus d'accès et les tentatives d'accès non autorisées.

Audite le module.

Corrige les problèmes détectés.

Documente.

Attends validation.
```

**Validation :** tests de permission et sécurité.

---

## PHASE 06 — Espace patient

### Prompt 06

```text
Exécute la PHASE 06 : espace patient.

Implémente l'espace patient selon le cahier des charges et le design validé.

Fonctionnalités :

- Profil.
- Informations personnelles minimales.
- Consentements.
- Modification de profil.
- Historique des rendez-vous.
- Historique des consultations autorisées.
- Documents autorisés.
- Notifications.
- Gestion de compte.
- Support.

Exigences :

- Mobile-first.
- Responsive.
- Accessibilité.
- Validation.
- Gestion des erreurs.
- États vides.
- Chargement.
- Succès.
- Permissions côté serveur.
- Protection des données.
- Audit si action sensible.

N'affiche que les informations nécessaires.

Utilise uniquement des données fictives.

Teste le module, corrige les erreurs et documente les fonctionnalités.

Attends validation.
```

**Validation :** parcours patient et permissions.

---

## PHASE 07 — Médecins et vérification

### Prompt 07

```text
Exécute la PHASE 07 : module médecin et vérification.

Implémente :

- Profil médecin.
- Spécialités.
- Langues.
- Zone.
- Tarifs.
- Justificatifs.
- Dates d'expiration.
- Statuts.
- Disponibilités de base.
- Dashboard.
- Gestion du profil.
- Notifications.

Workflow :

En attente → Vérifié → Suspendu ou Expiré.

Construis l'administration médicale :

- Liste des médecins.
- Dossier de vérification.
- Consultation des justificatifs selon permissions.
- Validation.
- Refus motivé.
- Suspension.
- Expiration.
- Historique des décisions.

Règles :

- Médecin non vérifié : aucune consultation payante.
- Médecin suspendu : blocage des nouvelles consultations.
- Justificatifs expirés : blocage selon les règles validées.
- Toute décision sensible est tracée.
- Les justificatifs sont protégés.
- Accès minimal.

Teste toutes les transitions et les permissions.

Documente, corrige et attends validation.
```

**Validation :** workflow de vérification.

---

## PHASE 08 — Recherche et profil médecin public

### Prompt 08

```text
Exécute la PHASE 08 : recherche et découverte des médecins.

Implémente :

- Recherche par spécialité.
- Disponibilité.
- Prix.
- Langue.
- Zone.
- Filtres.
- Tri.
- Pagination, si nécessaire.
- Profil public du médecin.
- Affichage du statut de vérification.
- Disponibilités consultables.

Ne présente que des médecins autorisés à recevoir des réservations.

Respecte la minimisation des données et les permissions.

Prends en compte les performances, le mobile et les connexions faibles.

Teste les filtres, la pagination, la sécurité et les performances.

Documente et attends validation.
```

**Validation :** recherche, profil et performances.

---

## PHASE 09 — Agenda et réservation

### Prompt 09

```text
Exécute la PHASE 09 : agenda et réservations.

Implémente :

- Disponibilités médecin.
- Création/modification/suppression des disponibilités.
- Gestion des créneaux.
- Réservation.
- Identifiant unique.
- Statuts persistants.
- Motif.
- Montant.
- Annulation.
- Gestion des expirations.
- Gestion des absences, selon règles validées.

Exigences critiques :

- Prévention des doubles réservations.
- Protection contre les réservations concurrentes.
- Cohérence transactionnelle.
- Médecin non vérifié/suspendu/expiré non réservable selon règles.
- Le rendez-vous ne devient définitivement confirmé qu'après confirmation du paiement, selon le workflow validé.
- Gestion du paiement en attente.
- Gestion de l'expiration du créneau réservé temporairement.
- Gestion des annulations.

Teste la concurrence en exécutant des scénarios où plusieurs patients tentent de réserver le même créneau.

Teste les cas limites.

Documente les règles.

Ne commence pas le module de paiement tant que les tests de réservation ne sont pas validés.
```

**Validation :** réservation sans double booking.

---

## PHASE 10 — Paiements Wave et Orange Money

### Prompt 10

```text
Exécute la PHASE 10 : paiement mobile money.

Construis une architecture de paiement modulaire pour Wave et Orange Money.

Ne prétends pas qu'une intégration réelle est possible sans API, accès, sandbox, credentials et conditions nécessaires.

Implémente, selon les interfaces disponibles :

- Initiation.
- Statuts.
- Confirmation.
- Échec.
- Expiration.
- Remboursement.
- Webhooks.
- Validation/authentification des événements.
- Idempotence.
- Rapprochement.
- Historique.
- Audit.
- Gestion des timeouts.
- Gestion des événements dupliqués ou tardifs.
- Gestion des erreurs.

Statuts :

- Initié.
- Confirmé.
- Échoué.
- Expiré.
- Remboursé.

Règles :

- Une transaction ne produit qu'un seul effet métier.
- Paiement échoué : pas de réservation définitive.
- Paiement en attente : pas de confirmation définitive.
- Paiement confirmé : vérification cohérente de l'état de réservation.
- Paiement confirmé mais créneau perdu : workflow contrôlé de remboursement/reprogrammation.
- Webhooks authentifiés et idempotents.
- Aucune confiance dans les informations de paiement envoyées par le navigateur.

Utilise les environnements de test disponibles.

Si les intégrations ne peuvent pas être activées, construis des adaptateurs et tests clairement identifiés comme simulations, sans les présenter comme une intégration réelle.

Teste chaque scénario.

Documente les étapes nécessaires pour activer les fournisseurs en réel.

Attends validation.
```

**Validation :** tests de paiement et preuve des limites d'intégration.

---

## PHASE 11 — Notifications

### Prompt 11

```text
Exécute la PHASE 11 : notifications.

Construis un module de notifications découplé.

Événements :

- Inscription et événements de compte selon besoin.
- Réservation.
- Paiement.
- Rappel.
- Annulation.
- Document disponible.
- Incident ou événement opérationnel.

Canaux envisagés :

- SMS.
- E-mail.

Prévois :

- Abstraction fournisseur.
- Templates.
- Historique.
- Statuts.
- Retry.
- Gestion d'erreurs.
- Anti-duplication.
- Préférences et consentements selon les règles applicables.
- Minimisation des informations sensibles.
- Logs protégés.

Ne présume pas que les fournisseurs sont configurés.

Teste avec des fournisseurs sandbox ou des adaptateurs simulés clairement identifiés.

Documente et attends validation.
```

**Validation :** événements, tests, fournisseur réel ou simulation clairement signalée.

---

## PHASE 12 — Téléconsultation vidéo/audio

### Prompt 12

```text
Exécute la PHASE 12 : téléconsultation.

Construis la salle de consultation vidéo/audio.

Fonctionnalités :

- Salle sécurisée.
- Participants autorisés.
- Vérification du rendez-vous.
- Contrôle de session.
- Vidéo.
- Audio.
- Gestion caméra/micro.
- Reconnexion.
- Coupure réseau.
- États de consultation.
- Fin de consultation.
- Gestion des erreurs.
- Protection des tokens.
- Adaptation mobile.

Exigences :

- Accès uniquement aux participants autorisés.
- Aucun lien public non sécurisé.
- Tokens limités.
- Vérification serveur.
- Reconnexion.
- Protection des données.
- Pas d'enregistrement par défaut.
- Pas de diagnostic IA.
- Le médecin reste responsable de l'appréciation clinique.
- Orientation urgences selon procédure validée.

Prends en compte les connexions mobiles faibles.

Si un fournisseur externe est nécessaire, compare les options et demande validation avant engagement ou configuration payante.

Teste accès, refus d'accès, connexion, reconnexion, coupure, fin de consultation et mobile.

Documente et attends validation.
```

**Validation :** tests de salle et intégration réelle/sandbox.

---

## PHASE 13 — Consultation, dossier minimal et compte rendu

### Prompt 13

```text
Exécute la PHASE 13 : dossier médical minimal et compte rendu.

Implémente :

- Consultation liée au rendez-vous.
- Patient.
- Médecin.
- Motif.
- Observations.
- Conclusion.
- Recommandations.
- Auteur.
- Horodatage.
- Enregistrement.
- Compte rendu.
- Document.
- Versionnement.
- Historique.
- Accès patient.
- Téléchargement sécurisé.

Règles :

- Le médecin est responsable de l'appréciation clinique.
- Le système n'invente aucune donnée médicale.
- Le compte rendu est généré à partir des données enregistrées.
- Les corrections sont versionnées.
- Les actions sensibles sont auditées.
- Accès uniquement aux personnes autorisées.
- Le support ne dispose pas d'accès général aux dossiers.
- Les documents doivent être protégés.
- Les données sont minimisées.

Teste les permissions, le versionnement, la génération de document et l'accès.

Documente et attends validation.
```

**Validation :** dossier et documents.

---

## PHASE 14 — Prescription conditionnelle

### Prompt 14

```text
Exécute la PHASE 14 : préparation du module de prescription numérique.

Ce module doit rester désactivé par défaut.

Prépare :

- Prescription liée à une consultation.
- Patient.
- Médecin habilité.
- Identifiant unique.
- Contenu structuré.
- Statut.
- Horodatage.
- Versionnement.
- Intégrité.
- Audit.
- Accès sécurisé.
- Génération documentaire.
- Workflow de correction.
- Feature flag.
- Contrôles d'habilitation.

N'active pas le module.

Ne considère pas toutes les substances ou prescriptions comme autorisées dans ce circuit.

Ne développe pas le circuit pharmacie sans validation juridique, technique et opérationnelle.

Documente les prérequis d'activation, les risques, les tests et les limitations.

Ne prétends pas que le module est conforme.

Attends validation.
```

**Validation :** module préparé, feature flag désactivé, checklist d'activation.

---

## PHASE 15 — Administration, reporting, incidents et support

### Prompt 15

```text
Exécute la PHASE 15 : back-office et support.

Construis les interfaces et fonctionnalités d'administration selon les rôles validés.

ADMINISTRATION PLATEFORME :

- Gestion des utilisateurs.
- Gestion des comptes.
- Statuts.
- Gestion des paiements.
- Rapprochement.
- Remboursements selon permissions.
- Support.
- Reporting.
- KPI.
- Incidents.
- Paramètres.
- Audit.

ADMINISTRATION MÉDICALE :

- Vérification médecins.
- Justificatifs.
- Expirations.
- Suspension.
- Incidents selon périmètre.
- Historique.

SUPPORT :

- Tickets.
- Catégorie.
- Priorité.
- Affectation.
- Statut.
- Historique.
- Réponse.
- Escalade.
- Résolution.

REPORTING :

- Consultations.
- Revenus.
- Paiements.
- Incidents.
- Médecins vérifiés.
- Justificatifs expirés.
- KPI définis dans le cahier des charges.

Exigences :

- RBAC.
- Moindre privilège.
- MFA administrateurs.
- Audit.
- Protection des données.
- Minimisation.
- Support sans accès général aux dossiers médicaux.
- Reporting qui ne révèle pas inutilement des données de santé.

Teste chaque rôle et les accès.

Documente et attends validation.
```

**Validation :** back-office, permissions et KPI.

---

## PHASE 16 — Cas limites, procédures et résilience

### Prompt 16

```text
Exécute la PHASE 16 : traitement des cas limites et résilience.

Vérifie et implémente les workflows définis dans le cahier des charges pour :

- Paiement en attente.
- Paiement échoué.
- Paiement confirmé mais créneau perdu.
- Webhook dupliqué.
- Webhook tardif.
- Remboursement.
- Médecin absent.
- Patient absent.
- Coupure réseau.
- Urgence.
- Prescription contestée.
- Compte compromis.
- Médecin expiré.
- Document corrigé.
- Annulation.
- Reprogrammation.
- Incident de confidentialité.
- Incident technique.

Pour chaque scénario :

1. État initial.
2. Déclencheur.
3. Transition.
4. Action système.
5. Notification.
6. Trace audit.
7. Conséquence métier.
8. Recovery.
9. Test.

Ne crée pas de règles médicales ou juridiques arbitraires. Identifie celles qui nécessitent une validation.

Teste les workflows et documente les procédures opérationnelles.

Attends validation.
```

**Validation :** scénarios critiques et procédures.

---

## PHASE 17 — Audit de sécurité et qualité

### Prompt 17

```text
Exécute la PHASE 17 : audit complet de sécurité et qualité.

Agis comme un auditeur indépendant du code et de l'architecture.

Audite :

- Authentification.
- Autorisation.
- RBAC.
- MFA.
- Données de santé.
- Consentements.
- Documents.
- API.
- Base de données.
- Isolation.
- Paiements.
- Webhooks.
- Idempotence.
- Réservation concurrente.
- Téléconsultation.
- Reconnexion.
- Dossier médical.
- Compte rendu.
- Prescription.
- Notifications.
- Support.
- Back-office.
- Audit.
- Secrets.
- Dépendances.
- Sauvegardes.
- Récupération.
- Logs.
- Performance.
- Responsive.
- Accessibilité.
- Tests.
- Déploiement.
- Configuration serveur.

Examine le code, les tests, les configurations et les preuves. Ne te limite pas à une checklist théorique.

Teste les scénarios d'abus, notamment :

- Accès au compte tiers.
- Accès au document tiers.
- Modification non autorisée.
- Médecin non vérifié.
- Médecin suspendu.
- Justificatif expiré.
- Double réservation.
- Webhook falsifié ou dupliqué.
- Paiement manipulé.
- Session compromise.
- Accès support excessif.
- Fuite de données.
- Prescription modifiée.
- Compte admin compromis.

Classe :

- P0 : bloquant.
- P1 : critique.
- P2 : important.
- P3 : amélioration.

Pour chaque problème :

- Description.
- Gravité.
- Preuve.
- Localisation.
- Reproduction.
- Correction recommandée.
- Test de validation.

Exécute les tests que tu peux réellement exécuter.

Ne déclare pas le projet prêt si un P0 reste ouvert.

Fournis un rapport d'audit et attends validation.
```

**Validation :** problèmes bloquants corrigés, rapport examiné.

---

## PHASE 18 — Tests end-to-end, pilote et KPI

### Prompt 18

```text
Exécute la PHASE 18 : préparation du pilote et tests end-to-end.

Construis une suite de tests de bout en bout couvrant le parcours nominal :

Patient inscrit
→ Recherche
→ Médecin vérifié
→ Créneau
→ Réservation
→ Paiement
→ Confirmation
→ Rappel
→ Consultation
→ Compte rendu
→ Document
→ Historique.

Teste aussi les parcours alternatifs :

- Paiement échoué.
- Paiement en attente.
- Expiration.
- Annulation.
- Médecin absent.
- Patient absent.
- Reconnexion.
- Document inaccessible.
- Médecin suspendu.
- Compte compromis.
- Remboursement.
- Incidents.

Utilise uniquement des données fictives.

Prépare le pilote conforme à la cible du cahier des charges : 50 à 100 consultations, si les validations préalables sont acquises.

Prépare :

- Protocole pilote.
- Sélection des médecins.
- Vérification.
- Formation.
- Tests pré-pilote.
- Support.
- Procédures incidents.
- Collecte des retours.
- KPI.
- Plan de suivi.
- Critères de Go/No-Go.
- Plan de rollback.

KPI à suivre, selon le cahier des charges :

- Visite → compte → réservation.
- Activation.
- Compte → première consultation.
- Paiement réussi.
- No-show.
- Annulation.
- Délais.
- Satisfaction.
- Incidents.
- Revenu/consultation.
- Marge.
- CAC.
- Réachat 30/60 jours.
- Médecins vérifiés.
- Justificatifs expirés.
- Incidents confidentialité.
- Prescriptions corrigées, si module activé.

Ne lance pas un pilote avec de vrais patients sans validations requises.

Attends validation.
```

**Validation :** plan de pilote, tests et critères de Go/No-Go.

---

## PHASE 19 — Déploiement serveur

### Prompt 19

```text
Exécute la PHASE 19 : préparer le déploiement serveur.

Le projet doit être déployé à partir d'une version localement testée et validée.

Ne déploie rien en production sans mon approbation explicite.

Propose une solution serveur adaptée à un MVP au Sénégal, en tenant compte :

- Disponibilité.
- Sécurité.
- Coûts.
- Sauvegardes.
- Performance.
- Stockage des documents.
- Données de santé.
- Exigences réglementaires.
- Localisation des données et transferts, à valider.
- Monitoring.
- Maintenance.

Prépare :

- Architecture serveur.
- Environnements.
- Configuration.
- Secrets.
- Base de données.
- TLS.
- DNS.
- Migrations.
- Sauvegardes.
- Monitoring.
- Alertes.
- Logs.
- Gestion des incidents.
- Plan de rollback.
- Plan de récupération.
- CI/CD.
- Tests post-déploiement.
- Procédure de maintenance.

Sécurise le serveur selon une approche raisonnable et documentée.

Ne mets aucun secret dans Git.

Ne lance pas de commande destructive.

Ne migre pas la production et ne déploie pas sans confirmation.

Fournis une checklist d'installation adaptée à un non-développeur et un plan de déploiement/rollback.

Attends validation.
```

**Validation :** environnement, coûts, plan de déploiement et procédures.

---

## PHASE 20 — Checklist Go-Live et autorisation de production

### Prompt 20

```text
Exécute la PHASE 20 : revue finale Go-Live.

Compare l'état réel du projet au cahier des charges et à tous les critères d'acceptation.

Prépare une matrice de traçabilité finale.

Vérifie :

- Avis juridique sur la téléconsultation et la responsabilité.
- Qualification et autorisations nécessaires pour les données de santé auprès des autorités compétentes, dont la CDP selon le cas.
- Validations du circuit de prescription.
- Contrats et tests de paiement.
- Vérification médecins.
- Procédures urgences.
- Incident.
- Remboursement.
- No-show.
- Réclamation.
- Tests de sécurité.
- Contrôle d'accès.
- Sauvegardes.
- Récupération.
- Monitoring.
- Support.
- Formation.
- Pilote.
- KPI.
- Critères de Go/No-Go.

Pour chaque item, indique :

- Statut.
- Preuve.
- Responsable.
- Action restante.
- Risque.

Statuts :

- Validé avec preuve.
- Non validé.
- En attente.
- Bloqué.
- Non applicable, justification.

Ne considère jamais un avis juridique, une autorisation, un contrat ou un test comme acquis sans preuve.

Établis un verdict :

- GO.
- GO CONDITIONNEL.
- NO-GO.

Le verdict doit être fondé sur les preuves et les risques.

Ne déclenche pas la mise en production. Présente le dossier final et attends mon approbation explicite.
```

---

# 4. Prompt d'audit réutilisable après chaque phase

Utiliser ce prompt après chaque phase avant de la valider :

```text
Audite la phase que tu viens de réaliser, sans commencer la phase suivante.

Compare le travail au cahier des charges et aux exigences de la phase.

Produis une matrice :

| Exigence | Statut | Preuve | Défaut | Correction |
|---|---|---|---|---|

Statuts :
- Validé avec preuve.
- Partiellement validé.
- Non validé.
- Non testé.
- Bloqué.

Vérifie :

- Fonctionnalité.
- Architecture.
- Sécurité.
- Permissions.
- Tests.
- Cas limites.
- Régression.
- Compatibilité.
- Responsive.
- Documentation.

Corrige les problèmes dans le périmètre de cette phase.

Exécute les tests après correction et rapporte les résultats réels.

Ne considère pas le code comme validé simplement parce qu'il a été écrit.

Ne commence pas la phase suivante.

Présente le rapport final et demande mon approbation.
```

---

# 5. Prompt de reprise de session Claude Code

Si la session s'interrompt, utiliser ce prompt :

```text
Reprends le projet SaaS de télémédecine à partir de son état réel sur disque.

Avant toute action :

1. Lis le cahier des charges.
2. Lis les documents de cadrage et les décisions.
3. Inspecte le dépôt Git et son état.
4. Inspecte les fichiers et les modules existants.
5. Consulte le rapport de la dernière phase.
6. Identifie la dernière phase validée.
7. Identifie les travaux en cours et les tests non terminés.
8. Vérifie qu'il n'y a pas de changements non validés ou de conflit.

Ne suppose pas que la mémoire de la session précédente est exacte.

Produis un résumé de reprise :

- Phase validée.
- Phase en cours.
- Fichiers concernés.
- État des tests.
- Décisions.
- Problèmes.
- Prochaine action.

Ne modifie rien avant d'avoir présenté ce résumé et reçu mon accord.
```

---

# 6. Prompt de revue de code avant commit

```text
Avant de proposer un commit pour ce jalon :

1. Inspecte tous les changements.
2. Vérifie qu'aucun secret n'est présent.
3. Vérifie qu'aucune donnée médicale réelle n'est présente.
4. Vérifie les tests.
5. Vérifie le lint et le build.
6. Vérifie la documentation.
7. Vérifie les changements de migration.
8. Vérifie les risques de régression.
9. Vérifie que les changements correspondent au périmètre validé.
10. Présente les fichiers et le résumé.

Ne commit pas et ne push pas sans mon accord explicite.

Propose un message de commit descriptif.
```

---

# 7. Ordre d'exécution résumé

| Étape | Phase | Livrable |
|---:|---|---|
| 1 | 00 | Cadrage et plan |
| 2 | 01 | Architecture et stack |
| 3 | 02 | Modèle de données |
| 4 | 03 | UX/UI et design system |
| 5 | 04 | Socle technique |
| 6 | 05 | Identité et sécurité |
| 7 | 06 | Espace patient |
| 8 | 07 | Médecins et vérification |
| 9 | 08 | Recherche |
| 10 | 09 | Agenda et réservation |
| 11 | 10 | Paiements |
| 12 | 11 | Notifications |
| 13 | 12 | Téléconsultation |
| 14 | 13 | Dossier et compte rendu |
| 15 | 14 | Prescription conditionnelle |
| 16 | 15 | Back-office et support |
| 17 | 16 | Cas limites et résilience |
| 18 | 17 | Audit sécurité |
| 19 | 18 | Tests end-to-end et pilote |
| 20 | 19 | Déploiement serveur |
| 21 | 20 | Go-Live |

---

# 8. Conseils essentiels

1. **Ne demande pas à Claude Code de tout construire en une seule commande.**
2. **Commence toujours par le cadrage et l'architecture.**
3. **Valide les choix structurants avant le code.**
4. **Garde le cahier des charges dans le dépôt.**
5. **Utilise Git à chaque jalon validé.**
6. **Fais tester chaque module avant de poursuivre.**
7. **Ne mets pas de données médicales réelles dans le développement.**
8. **Ne mets pas le SaaS en production sur la seule base d'un audit réalisé par une IA.**
9. **Fais valider les questions juridiques et réglementaires par des professionnels compétents au Sénégal.**
10. **N'active pas le circuit de prescription tant que les validations ne sont pas acquises.**
11. **Ne considère pas Wave, Orange Money, SMS, e-mail ou vidéo comme intégrés tant que des tests réels ou sandbox avec preuves ne le confirment pas.**
12. **Prévois un vrai pilote contrôlé avant le lancement public.**

## Recommandation finale

Commence avec **Prompt A**, puis **Prompt 00**. Ne lance pas le développement avant d'avoir validé le cadrage, la stack et l'architecture.

L'objectif n'est pas seulement d'obtenir du code, mais de construire un produit exploitable, maintenable, sécurisé, testé, documenté et dont les conditions de mise en production sont clairement vérifiées.
