---
layout: default
title: Projet Groupemen
nav_order: 5
lang: fr
---

# Projet Groupemen — environnement Windows de pré-production

Dans le cadre d’un stage d’administration systèmes et réseaux, j’ai conçu et mis en œuvre un environnement Windows isolé de pré-production, destiné à valider des intégrations avant production. Le projet est terminé et entièrement testé.

## Vue d’ensemble

L’environnement repose sur un domaine **Active Directory** dédié (services d’annuaire et de noms, notamment **AD DS** et **DNS**), une infrastructure de confiance avec une **autorité de certification** interne (**AD CS**) pour les certificats, et une distribution de correctifs via **WSUS**. Les utilisateurs et postes de travail distants sont gérés dans ce périmètre à l’aide des mécanismes usuels de **stratégies de groupe (GPO)** et de durcissement associés. L’orchestration et l’automatisation s’appuient sur **Ansible** et **Semaphore** ; le suivi et la gestion des demandes passent par **GLPI**. L’ensemble est isolé du réseau de production afin de reproduire de façon maîtrisée un modèle d’identité d’entreprise.

## Résultat concret

Auparavant, un grand nombre de serveurs étaient difficiles à maintenir à jour et un serveur est devenu irréparable après une mise à jour mal appliquée. Le rôle développé vérifie l’état de l’ensemble des serveurs et signale les interventions nécessaires avant l’installation de nouvelles mises à jour ; l’installation échoue si les serveurs ne passent pas un contrôle de préparation rigoureux, ce qui protège contre un état dégradé. Le rôle peut être exécuté de façon planifiée en dehors des heures de travail afin de ne pas perturber l’usage quotidien.

## Choix de conception (principes)

- Les services critiques s’appuient sur des adresses stables et des dépendances maîtrisées, sans s’appuyer sur le DHCP pour l’identité du domaine.
- Les échanges d’authentification et d’annuaire sont chiffrés ; la confiance s’appuie sur une chaîne de certificats interne contrôlée.
- L’authentification des utilisateurs s’appuie sur l’annuaire d’entreprise pour un accès unifié aux outils de gestion.
- Les déploiements applicatifs privilégient des versions figées afin de limiter les régressions lors des mises à jour.
- L’environnement est volontairement isolé de la production (aucune interconnexion, aucun risque de collision de noms dans ce périmètre).

## Périmètre réseau (simplifié)

Les flux sont limités au nécessaire entre l’annuaire, les services de gestion et les postes de test, au sein d’un périmètre isolé. Les détails de protocoles et d’adressage ne sont pas publiés.

## Validation (extraits)

- Domaine et services d’annuaire opérationnels, résolution de noms et réplication vérifiées.
- Accès d’annuaire sécurisé et fonctionnel pour les besoins du projet.
- Services web de gestion exposés en HTTPS avec une chaîne de confiance interne.
- Connexions utilisateurs validées sur plusieurs comptes à partir de l’annuaire.
- Procédures de réveil des postes testées dans les conditions d’usage prévues.

## Limites assumées

- Certains choix d’architecture (notamment l’hébergement de services d’infrastructure sur un même hôte que l’annuaire) ont été faits par contrainte de périmètre et restent identifiés comme points à reconsidérer.
- L’environnement ne contient pas de données de production et reste isolé.
- Une partie de la documentation opérationnelle annexe reste à finaliser.
- Certaines intégrations avancées (API et automatisations complémentaires) n’ont pas été traitées dans ce périmètre.

## Pages liées

- [← Accueil](/)
- [IaC et automatisation →](/iac-automation.html)
- [Base de connaissances (BDC)](https://bdc.pearsalls.fr) — documentation détaillée disponible sur le site BDC.
