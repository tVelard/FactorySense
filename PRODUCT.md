# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
- Ingénieurs de production et équipes de maintenance d'une usine : surveiller l'état des machines en temps réel, être alertés d'une dérive avant la panne, acquitter les alertes.
- Jury académique (Télécom Paris) qui évalue le projet : présentation PDF de 5 diapositives (+ diapo 0 membres), prototype Docker Compose, questions individuelles.

## Product Purpose
FactorySense est un prototype de supervision IoT industrielle : il collecte la télémétrie (vibration, température, pression), déclenche des alertes en temps réel sur dépassement de seuil, et fournit un tableau de bord avec historique et alertes en direct. Objectif : réduire les arrêts non planifiés par une maintenance proactive.

## Positioning
Détection sur franchissement de seuil (une alerte par franchissement, escalade warning → critical), traçabilité de l'acquittement, et architecture multi-conteneurs dont les services applicatifs se scalent horizontalement (nginx + PostgreSQL LISTEN/NOTIFY).

## Operating Context
- Projet de cours Télécom Paris. Critères : présentation 60 % (schéma d'architecture clair, distinction besoins métier / techniques, analyse de sécurité, questions individuelles), fonctionnalités 20 %, esthétique/qualité 20 %.
- Présentation : 5 diapositives imposées (0 membres, 1 besoins métier, 2 besoins techniques, 3 architecture, 4 risques et atténuation), rendue en PDF uniquement.

## Capabilities and Constraints
- Stack : Docker Compose, 6 services (nginx lb, frontend Node/Express BFF, backend FastAPI, sensor-simulator Python, InfluxDB 2.7, PostgreSQL 16). Détails : README.md.
- Modèle de déploiement retenu pour la présentation : hybride (edge / cloud privé IaaS sur site pour ingestion et alertes ; cloud public PaaS pour historique long terme et dashboard).
- Diaporama : fichier HTML + CSS éditable à la main, exporté en PDF 16:9 via le navigateur.

## Evidence on Hand
- Code, README (sécurité, scalabilité, choix techniques, limites), tests (23 backend + relais WebSocket), démo de scalabilité vérifiée (3 backends / 2 frontends / 3 simulateurs).
- Noms des membres du groupe : non fournis, emplacements à compléter. Aucun chiffre d'économie ou de gain réel : ne pas inventer de statistiques.

## Product Principles
- Détecter avant la panne, pas au moment de la panne.
- Ne montrer que ce que le prototype fait réellement ; ce qui relève de la production est présenté comme tel.
- Chaque choix d'outil est justifié par un besoin.
