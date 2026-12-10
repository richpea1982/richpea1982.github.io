---
layout: default
title: Accueil
nav_order: 1
lang: fr
---

<div class="hero-card" markdown="1">
<p class="hero-kicker">Administration systèmes et réseaux · Infrastructure as Code</p>

# Richard Pearsall — administration systèmes et réseaux

<p class="hero-lead">Reconversion TSSR (L'IDEM Le Soler, fin janvier 2027) — disponible à partir de février 2027. Homelab utilisé comme terrain d'entraînement quotidien : Infrastructure as Code, virtualisation, Kubernetes et sécurisation sous contraintes matérielles réelles.</p>

<div class="hero-actions">
  <a class="chip-link" href="/infrastructure.html">Voir l'infrastructure</a>
  <a class="chip-link" href="/iac-automation.html">IaC &amp; automatisation</a>
  <a class="chip-link" href="/portfolio-tests-and-verification.html">Reprise après sinistre</a>
</div>
</div>

Après une vingtaine d'années dans la restauration puis la plomberie, j'ai engagé une reconversion vers les systèmes et réseaux. Je suis actuellement en formation **TSSR (Technicien Supérieur Systèmes et Réseaux)** à L'IDEM Le Soler, avec une fin prévue en janvier 2027, et je suis disponible à partir de février 2027.

Mon homelab me sert de terrain d'entraînement quotidien. J'y pratique l'Infrastructure as Code, la virtualisation, Kubernetes et la sécurisation d'infrastructures sous contraintes matérielles réelles. Ce site présente les choix d'architecture, la chaîne d'automatisation et un retour d'expérience sur une reprise après sinistre.

> Les dépôts contenant le code d'infrastructure restent privés. Les adresses IP, les noms d'hôtes et les identifiants internes sont volontairement absents de cette présentation.

## Mon parcours

- **Étape 1** — Premier contact avec Linux sur un vieux portable (dual-boot, ligne de commande).
- **Étape 2** — Premier site WordPress auto-hébergé sur l'offre gratuite de Google Cloud Platform.
- **Étape 3** — Retour au local : mini-PC sous Proxmox, tunnel Cloudflare, premiers conteneurs et supervision.
- **Étape 4** — Deuxième machine, Traefik, services internes, reconstruction complète via Terraform et Ansible.
- **Étape 5** — Segmentation réseau par VLAN et ajout d'un switch administrable.
- **Étape 6** — Consolidation : cluster Proxmox + Ceph à trois nœuds, NAS dédié en ZFS, cluster K3s à trois nœuds.

## Architecture en résumé

### Plan de gestion, isolé du cluster de calcul

- Pare-feu et routage (OPNsense), sauvegardes (Proxmox Backup Server), automatisation (Semaphore et Ansible) sur une machine dédiée.
- NAS bare-metal : Debian, ZFS en RAID-Z2 (six disques d'un téraoctet), stockage objet compatible S3 et partages NFS.

### Plan de calcul

- Trois hyperviseurs Proxmox en cluster avec stockage Ceph.
- VMs WordPress publiques, nœuds du cluster K3s et conteneurs LXC média.

### Réseau et exposition

- Segmentation en VLAN : gestion, services, média, DMZ et environnement de test.
- Publication via des tunnels Cloudflare sortants (plusieurs sites web publiés depuis des machines dédiées, isolées en VLAN dans la DMZ) ; accès d'administration par un VPN WireGuard ou Tailscale.

### Kubernetes

- Cluster K3s à trois nœuds avec etcd embarqué et une adresse IP virtuelle pour l'API.
- Bootstrap et configuration du socle par Ansible, puis déploiements applicatifs en GitOps via ArgoCD.
- Le déploiement K3s est terminé pour le périmètre défini ; la redondance porte sur le plan de contrôle, tandis que la résilience des charges dépend du stockage (Ceph/NFS) et des sauvegardes (voir la page Reprise après sinistre).

## État d'avancement actuel

- Proxmox, Ceph, NAS et segmentation réseau : en usage quotidien.
- Provisionnement Terraform, configuration Ansible et orchestration Semaphore : opérationnels.
- Cluster K3s : déploiement terminé pour le périmètre défini (plan de contrôle redondé à trois nœuds, etcd embarqué, adresse API virtuelle), socle configuré par Ansible.
- Déploiements applicatifs : pilotés en GitOps via ArgoCD sur le périmètre migré vers le cluster.

## Méthode de travail

- Tout est versionné dans Git ; les modifications manuelles durables sont évitées.
- Le plan de gestion est isolé du plan de calcul pour éviter les dépendances circulaires.
- Les choix techniques sont guidés par les contraintes réelles du matériel : latence disque, mémoire limitée, anciens processeurs.
- J'utilise l'IA comme aide à la rédaction de code répétitif, mais je valide et comprends chaque bloc avant de le déployer.

## Pour aller plus loin

- [Vue d'ensemble de l'infrastructure](/infrastructure.html)
- [IaC et automatisation](/iac-automation.html)
- [Reprise après sinistre : reconstruction du cluster et restauration etcd](/portfolio-tests-and-verification.html)
- [Projet Groupemen : environnement Windows de pré-production](/groupemen.html)
