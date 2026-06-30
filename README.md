<div align="center">
  <h1>🌐 Interconnexion BGP Inter-AS Sécurisée (Abidjan ↔ Bangui)</h1>
  <h3>Conception, Déploiement et Sécurisation d'une Infrastructure Réseau Multi-Datacenters</h3>
  <p>
    <img src="https://img.shields.io/badge/BGP-eBGP%20%7C%20iBGP-blue?style=for-the-badge&logo=cisco" alt="BGP" />
    <img src="https://img.shields.io/badge/OSPF-Multi--Area-orange?style=for-the-badge&logo=cisco" alt="OSPF" />
    <img src="https://img.shields.io/badge/EIGRP-AS%20100-yellow?style=for-the-badge&logo=cisco" alt="EIGRP" />
    <img src="https://img.shields.io/badge/Security-GTSM%20%7C%20MD5-red?style=for-the-badge&logo=cisco" alt="Security" />
    <img src="https://img.shields.io/badge/IaC-Ansible-darkgreen?style=for-the-badge&logo=ansible" alt="Ansible" />
    <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status" />
  </p> 
</div>

---

## Table des matières

- [I. Auteur](#i-auteur)
- [II. Présentation du Projet](#ii-présentation-du-projet)
- [III. Topologie Réseau](#iii-topologie-réseau)
- [IV. Plan d'Adressage IP & Rôles](#iv-plan-dadressage-ip--rôles)
- [V. Matrice de sécurité](#v-matrice-de-sécurité)
- [VI. Compétences techniques mobilisées](#vi-compétences-techniques-mobilisées)
- [VII. Plan d'automatisation avec Ansible](#vii-plan-dautomatisation-avec-ansible)
- [VIII. Indicateurs de réussite de l'implémentation](#viii-indicateurs-de-réussite-de-limplémentation)
- [IX. Guide de dépannage & Commandes clés](#ix-guide-de-dépannage--commandes-clés)
- [X. Structure du dépôt](#x-structure-du-dépôt)

---

## I. Auteur

**Nelson Bandos**  
*Réseaux & Sécurité*

- **GitHub:** [Nelson2410](http://www.github.com/Nelson2410)
- **Site web:** [nelson-bandos.vercel.app](https://nelson-bandos.vercel.app)
- **LinkedIn:** [nelson-bandos](https://www.linkedin.com/in/nelson-bandos)

Passionné par la conception et le déploiement d'architectures réseaux robustes, ce projet illustre ma capacité à concevoir et implémenter des solutions d'entreprise de niveau opérateur et datacenter.

---

## II. Présentation du Projet

Ce projet consiste à interconnecter et sécuriser deux Datacenters géographiquement distincts appartenant à deux Systèmes Autonomes (AS) différents. L'objectif est d'assurer une connectivité globale, redondante et résiliente entre les sites tout en appliquant les meilleures pratiques de sécurité, de routage interne (IGP), externe (EGP) et d'optimisation de transit.

### 1. Datacenter 1 : Abidjan (AS 37550)
- **Protocole IGP :** EIGRP (AS 100) pour un routage interne à convergence très rapide.
- **Architecture BGP :** Utilisation de **Route Reflectors (RR-1, RR-2)** pour assurer l'évolutivité et éviter la contrainte de Full-Mesh iBGP.
- **Périmètre :** Connecte 3 datacenters d'entreprise distincts (DC-1, DC-2, DC-3) à l'infrastructure d'accès BGP.

### 2. Datacenter 2 : Bangui (AS 328221)
- **Protocole IGP :** OSPF Multi-Area (Area 0, 1, 2, 3) pour segmenter, structurer et optimiser la propagation des LSAs.
- **Architecture BGP :** Topologie iBGP en **Full-Mesh** pour l'échange direct de routes entre les routeurs d'accès et les ASBR.
- **Périmètre :** Connecte 3 segments de Réseaux Locaux (LAN1, LAN2, LAN3).

### 3. Interconnexion eBGP et Sécurisation
- Sessions eBGP redondantes entre les ASBR des deux datacenters (RA-1, RA-2 ↔ RB-1, RB-2).
- Sécurisation forte des voisinages BGP via authentification **MD5**.
- Prévention des attaques de type DoS/DDoS via le mécanisme **GTSM (Generalized TTL Security Mechanism)**.
- Redistribution mutuelle EIGRP ↔ BGP (Abidjan) et OSPF ↔ BGP (Bangui).
- Modification de l'attribut `next-hop-self` pour garantir une parfaite joignabilité des routes intra-AS.

---

## III. Topologie Réseau

<b>Architecture Physique (EVE-NG)</b>

![Topologie du Projet](1-Docs/Topology.png)

## IV. Plan d'Adressage IP & Rôles

Le tableau ci-dessous récapitule l'intégralité du plan réseau configuré sur les équipements :

| Routeur | AS | Rôle Réseau | IP Loopback0 | Adresses IP Interfaces Physiques | IGP | BGP Rôle / Voisinages |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RA-1** | 37550 | ASBR / Border | `41.66.0.1/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.5/30</td></tr><tr><td><code>e0/3</code></td><td>10.0.225.1/30</td></tr><tr><td><code>s8/0</code></td><td>196.201.63.1/30</td></tr><tr><td><code>s8/1</code></td><td>196.201.63.5/30</td></tr></table> | EIGRP 100 | Client RR / Peers eBGP vers RB-1 & RB-2 |
| **RA-2** | 37550 | ASBR / Border | `41.66.0.2/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.9/30</td></tr><tr><td><code>e0/3</code></td><td>10.0.225.2/30</td></tr><tr><td><code>s8/0</code></td><td>196.201.63.9/30</td></tr><tr><td><code>s8/1</code></td><td>196.201.63.13/30</td></tr></table> | EIGRP 100 | Client RR / Peers eBGP vers RB-1 & RB-2 |
| **RA-3** | 37550 | Internal / Access | `41.66.0.3/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.14/30</td></tr></table> | EIGRP 100 | Client RR iBGP |
| **RA-4** | 37550 | Internal / Access | `41.66.0.4/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.18/30</td></tr></table> | EIGRP 100 | Client RR iBGP |
| **RA-5** | 37550 | Internal / Access | `41.66.0.5/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.22/30</td></tr></table> | EIGRP 100 | Client RR iBGP |
| **RR-1** | 37550 | Route Reflector | `10.255.0.1/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.6/30</td></tr><tr><td><code>e0/1</code></td><td>10.0.225.13/30</td></tr><tr><td><code>e0/2</code></td><td>10.0.225.17/30</td></tr><tr><td><code>e0/3</code></td><td>10.0.225.21/30</td></tr></table> | EIGRP 100 | RR iBGP / Peer iBGP avec RR-2 |
| **RR-2** | 37550 | Route Reflector | `10.255.0.2/32` | <table><tr><td><code>e0/0</code></td><td>10.0.225.10/30</td></tr><tr><td><code>e0/1</code></td><td>10.0.225.25/30</td></tr><tr><td><code>e0/2</code></td><td>10.0.225.29/30</td></tr><tr><td><code>e0/3</code></td><td>10.0.225.33/30</td></tr></table> | EIGRP 100 | RR iBGP / Peer iBGP avec RR-1 |
| **RB-1** | 328221 | ASBR / ABR Border | `154.73.0.1/32` | <table><tr><td><code>e0/3</code></td><td>10.0.236.1/30 (Area 0)</td></tr><tr><td><code>e0/0</code></td><td>10.0.236.5/30 (Area 1)</td></tr><tr><td><code>e0/1</code></td><td>10.0.236.9/30 (Area 2)</td></tr><tr><td><code>e0/2</code></td><td>10.0.236.13/30 (Area 3)</td></tr><tr><td><code>s8/0</code></td><td>196.201.63.2/30 (eBGP)</td></tr><tr><td><code>s8/1</code></td><td>196.201.63.10/30 (eBGP)</td></tr></table> | OSPF 1 | Full-Mesh iBGP / Peers eBGP vers RA-1 & RA-2 |
| **RB-2** | 328221 | ASBR / ABR Border | `154.73.0.2/32` | <table><tr><td><code>e0/3</code></td><td>10.0.236.2/30 (Area 0)</td></tr><tr><td><code>e0/0</code></td><td>10.0.236.17/30 (Area 1)</td></tr><tr><td><code>e0/1</code></td><td>10.0.236.21/30 (Area 2)</td></tr><tr><td><code>e0/2</code></td><td>10.0.236.25/30 (Area 3)</td></tr><tr><td><code>s8/0</code></td><td>196.201.63.14/30 (eBGP)</td></tr><tr><td><code>s8/1</code></td><td>196.201.63.6/30 (eBGP)</td></tr></table> | OSPF 1 | Full-Mesh iBGP / Peers eBGP vers RA-1 & RA-2 |
| **RB-3** | 328221 | LAN1 Gateway | `154.73.0.3/32` | <table><tr><td><code>e0/0</code></td><td>10.0.236.6/30 (Area 1)</td></tr><tr><td><code>e0/1</code></td><td>10.0.236.18/30 (Area 1)</td></tr><tr><td><code>e0/2</code></td><td>10.0.236.29/30 (Area 1)</td></tr><tr><td><code>e0/3</code></td><td>154.73.28.1/30 (LAN1)</td></tr></table> | OSPF 1 | Full-Mesh iBGP |
| **RB-4** | 328221 | LAN2 Gateway | `154.73.0.4/32` | <table><tr><td><code>e0/0</code></td><td>10.0.236.22/30 (Area 2)</td></tr><tr><td><code>e0/1</code></td><td>10.0.236.10/30 (Area 2)</td></tr><tr><td><code>e0/2</code></td><td>10.0.236.30/30 (Area 1)</td></tr><tr><td><code>e0/3</code></td><td>10.0.236.33/30 (Area 2)</td></tr><tr><td><code>e1/0</code></td><td>154.73.28.5/30 (LAN2)</td></tr></table> | OSPF 1 | Full-Mesh iBGP |
| **RB-5** | 328221 | LAN3 Gateway | `154.73.0.5/32` | <table><tr><td><code>e0/0</code></td><td>10.0.236.14/30 (Area 3)</td></tr><tr><td><code>e0/1</code></td><td>10.0.236.26/30 (Area 3)</td></tr><tr><td><code>e0/2</code></td><td>10.0.236.34/30 (Area 2)</td></tr><tr><td><code>e0/3</code></td><td>154.73.28.9/30 (LAN3)</td></tr></table> | OSPF 1 | Full-Mesh iBGP |

---

## V. Matrice de sécurité

Dans le besoin de s'aligner derrière les standards de sécurité, l'infrastructure réseau a été durcie grâce aux mécanismes suivants :

| Protocole | Mécanisme de Sécurité | Périmètre | Type / Chiffrement | Paramètres / Clés |
| :--- | :--- | :--- | :--- | :--- |
| **EIGRP 100** | Authentification de Voisinage | Adjacences internes (Abidjan) | MD5 Key-chain | `EIGRP100-AS37550-Key@123` |
| **OSPF 1** | Authentification Cryptographique | Adjacences internes (Bangui) | MD5 Interface-level | `OSPF-AS328221@Key123` |
| **eBGP** | Authentification de Peering | Sessions inter-ASBR (Zone de Peering) | MD5 TCP | `AS-AS@KeyAcces123` |
| **eBGP** | Protection Anti-Spoofing & Anti-DoS | Sessions inter-ASBR (Zone de Peering) | **GTSM** (Generalized TTL Security Mechanism) | `ttl-security hops 1` (Rejette les paquets BGP ayant un TTL < 254) |

---

## VI. Compétences techniques mobilisées

La réussite de ce projet exige une solide compréhension de plusieurs concepts des réseaux et de la sécurité d'entreprise regroupés comme suit :

### 1️⃣ Protocoles de routage externe (EGP)
- **BGP (Border Gateway Protocol) :** 
  - Déploiement eBGP inter-AS et iBGP intra-AS complexes.
  - Maîtrise des attributs BGP (Next-Hop, Local-Pref, Weight, etc.) et du processus de Best Path Selection.
  - Optimisation de topologie iBGP : Mise en place de Route Reflectors.
  - Durcissement et Sécurité : Authentification MD5, implémentation de GTSM.

### 2️⃣ Protocoles de routage interne (IGP)
- **OSPF (Open Shortest Path First) :**
  - Conception hiérarchique Multi-Area (Backbone Area 0, Standard Areas).
  - Maîtrise des rôles spécifiques (ABR, ASBR).
  - Sécurisation OSPF (Authentification).
  
- **EIGRP (Enhanced Interior Gateway Routing Protocol) :**  
  - Ingénierie du protocole propriétaire (maintenant standard) Cisco, gestion des tables topologiques et métriques composites.

### 3️⃣ Redistribution des routes et évolutivité
- Ponts de redistribution contrôlée IGP ↔ BGP.
- Prévention des boucles de routage inter-domaines.

### 4️⃣ Troubleshooting et diagnostic
- Analyse approfondie des tables de routage, d'adjacence OSPF/EIGRP et de la BGP RIB.
- Débogage des problèmes de control-plane et d'états d'adjacence BGP (Idle, Active, Established).
- Utilisation des outils de bout-en-bout (`ping`, `traceroute`, TCP/IP suite).

---

## VII. Plan d'automatisation avec Ansible

L'infrastructure est conçue avec une possibilité d'être déployée de manière déclarative par le biais d'Ansible, évitant ainsi les erreurs humaines de configuration manuelle.

Le plan complet d'automatisation incluant les variables Vault cryptées et les modèles Jinja2 est documenté dans le fichier **[ansible_master_plan.md](ansible_master_plan.md)** dont les configurations se trouvent dans le dossier **[4-Automation](4-Automation)**
```text
4-Automation/ansible
├── group_vars/
│   ├── all/
│   │   └── vault.yml          # Mots de passe cryptés (BGP, OSPF, EIGRP)
│   ├── abidjan.yml            # Configurations variables de l'AS 37550
│   └── bangui.yml             # Configurations variables de l'AS 328221
├── inventory.yml              # Hôtes physiques et groupes logiques
├── playbooks/
│   ├── deploy_igp.yml         # Playbook de configuration IGP
│   └── deploy_bgp.yml         # Playbook de configuration BGP
└── roles/
    ├── igp/                   # Templates et tâches OSPF & EIGRP
    └── bgp/                   # Templates et tâches iBGP & eBGP
```

---

## VIII. Indicateurs de réussite de l'implémentation

Ci-dessous sont les différentes étapes de validation avec captures d'écran prouvant le bon fonctionnement de l'infrastructure.

### 1. Validation de la Topologie OSPF Interne (Datacenter Bangui)
> **Objectif :** S'assurer que les voisinages OSPF sont correctement établis.  
> **Commande :** `show ip ospf neighbor`
>
> ![Voisinage OSPF RB-1](3-Resultats/1-Routage_Interne_IGP/AS328221_Bangui_OSPF/RB-1.png)  
> *On observe que les voisins OSPF (RB-2, RB-3, RB-5) sont bien à l'état **FULL** avec RB-1, confirmant la stabilité de l'IGP.*

### 2. Validation des Sessions iBGP avec Route Reflectors (Datacenter Abidjan)
> **Objectif :** Vérifier que les Route Reflectors servent correctement les routeurs d'accès.  
> **Commande :** `show ip bgp summary`
>
> ![Statut iBGP RR-1](3-Resultats/2-Plan_de_controle_BGP/1-BGP_Interne_iBGP/1-Segment_Abidjan/RR-1.png)  
> *Le RR maintient activement ses sessions iBGP avec 4 clients, évitant ainsi le problème n(n-1)/2 du full-mesh BGP.*

### 3. Validation de la Sécurité eBGP Inter-AS (GTSM + MD5)
> **Objectif :** Vérifier que le TTL minimum (254) est exigé pour contrer les attaques DoS à distance.  
> **Commande :** `show ip bgp neighbors 196.201.63.2 | include TTL|MD5`
>
> ![Sécurité eBGP RA-1](3-Resultats/2-Plan_de_controle_BGP/2-BGP_Externe_eBGP/Securite_GTSM_MD5/RA-1.png)  
> *La commande confirme l'exigence "Minimum incoming TTL 254", prouvant que la protection GTSM et l'authentification sont actives.*

### 4. Validation de la Redistribution IGP vers BGP
> **Objectif :** S'assurer que les réseaux internes EIGRP sont bien injectés vers l'extérieur.  
> **Commande :** `show ip protocols`
>
> ![Redistribution BGP/EIGRP RR-1](3-Resultats/3-Redistribution_des_routes/1-Injection_LAN_Abidjan/RR-1.png)  
> *La section "Redistributing: bgp 37550" prouve que le routeur redistribue effectivement les routes dans le domaine EIGRP.*

### 5. Vérification de la Joignabilité de Bout en Bout (Ping)
> **Objectif :** Confirmer le passage des paquets data (Plan de données) d'un LAN à un DC via BGP.  
> **Commande :** `ping 41.66.0.226`
>
> ![Ping LAN3 vers tous les DCs](3-Resultats/4-Plan_de_donnees_Bout_en_Bout/1-Joignabilite_Ping/ping_LAN3_to_All_DCs.png)  
> *Le ping démontre une résilience totale et un acheminement optimal en 5 sauts entre Bangui et Abidjan.*

### 6. Validation des Chemins Réseaux (Traceroute)
> **Objectif :** Confirmer l'exactitude du chemin réseau emprunté par les paquets IP à travers les différents routeurs.  
> **Commande :** `traceroute`
>
> ![Traceroute LAN1 vers tous les DCs](3-Resultats/4-Plan_de_donnees_Bout_en_Bout/2-Chemins_Reseaux/tracer_LAN1_to_All_DCs.png)  
> *Le traceroute depuis le LAN1 montre le cheminement des paquets vers l'ensemble des Datacenters.*
>
> ![Traceroute LAN3 vers tous les DCs](3-Resultats/4-Plan_de_donnees_Bout_en_Bout/2-Chemins_Reseaux/tracer_LAN3_to_All_DCs.png)  
> *Le traceroute depuis le LAN3 montre le cheminement à travers les différents routeurs.*

*(Toutes les preuves de tests de pings et de traceroutes se trouvent respectivement dans les répertoires `3-Resultats/4-Plan_de_donnees_Bout_en_Bout/1-Joignabilite_Ping/` et `3-Resultats/4-Plan_de_donnees_Bout_en_Bout/2-Chemins_Reseaux/`)*  

---

## IX. Guide de dépannage & Commandes clés

En cas d'incident réseau, voici les outils et les commandes de diagnostic à exécuter, classés par domaine technologique :

### 1. Dépannage du Plan de Contrôle BGP

*   **Vérifier les raisons d'un voisinage BGP non établi :**
    ```bash
    show ip bgp neighbors [IP_VOISIN]
    # Permet de rechercher des erreurs d'authentification MD5 ou des violations de TTL (GTSM).
    ```
*   **Vérifier les préfixes annoncés à un voisin spécifique :**
    ```bash
    show ip bgp neighbors [IP_VOISIN] advertised-routes
    ```
*   **Vérifier les préfixes reçus de la part d'un voisin :**
    ```bash
    show ip bgp neighbors [IP_VOISIN] routes
    ```
*   **Forcer le rafraîchissement des routes de manière non disruptive (Soft Reconfig) :**
    ```bash
    clear ip bgp * soft
    ```

### 2. Dépannage de l'IGP (OSPF / EIGRP)

*   **Vérifier l'état global et les voisinages OSPF :**
    ```bash
    show ip ospf neighbor
    show ip ospf interface brief
    ```
*   **Activer le debug en temps réel des adjacences OSPF :**
    ```bash
    debug ip ospf adj
    ```
*   **Vérifier la table topologique EIGRP et les successeurs :**
    ```bash
    show ip eigrp topology
    ```

### 3. Dépannage de la Redistribution de Routes

*   **Vérifier la présence et l'origine des routes externes (D EX pour EIGRP, O E1/E2 pour OSPF) :**
    ```bash
    show ip route | include O E|D EX
    ```

---

## X. Structure du dépôt

Le présent projet est structuré selon l'arborescence suivante :

```text
Projet_BGP_Inter_AS/
├── 1-Docs/                               # Documentations
│   ├── DAT_BGP_v3_securise.pdf           # Dossier d'Architecture Technique
│   └── Topology.png                      # Topologie physique de l'infrastructure
├── 2-Configs/                            # Configurations des Routeurs
│   ├── 1-Datacenter_Abidjan/             # Routeurs du site Abidjan
│   └── 2-Datacenter_Bangui/              # Routeurs du site Bangui
├── 3-Resultats/                          # Captures et logs de validation
│   ├── 1-Routage_Interne_IGP/            # Vérification de routage interne
│   ├── 2-Plan_de_controle_BGP/           # Vérification des essions BGP, MD5 & GTSM
│   ├── 3-Redistribution_des_routes/      # Vérification de rédistribution IGP <=> BGP
│   └──4-Plan_de_donnees_Bout_en_Bout/    # Résultats de Pings et de Traceroutes
├── 4-Automation/ansible                  # Templates YAML d'automatisation avec Ansible
├── README.md                             # La présentation générale du projet
└── ansible_master_plan.md                # Plan directeur d'automatisation Ansible
```

---

<div align="center">
  <i>Conçu, documenté et déployé par <b>Nelson Bandos</b>.</i>
</div>
