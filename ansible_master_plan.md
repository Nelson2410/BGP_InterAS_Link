# Guide d'Automatisation Ansible - Projet BGP Inter-AS

Ce document sert de feuille de route pour déployer et maintenir l'infrastructure réseau BGP Inter-AS (Abidjan et Bangui) de manière déclarative. Il est conçu pour orienter l'utilisateur dans l'usage des outils d'automatisation afin de garantir la cohérence, la sécurité et la conformité aux spécifications techniques.

---

## 1. Structure de l'Inventaire (`inventory.yml`)

Pour commencer, consultez `inventory.yml`. Il est structuré pour séparer logiquement les deux Systèmes Autonomes (AS 37550 et AS 328221). 
*   **Action recommandée :** Utilisez cet inventaire comme base pour définir vos groupes d'hôtes (`abidjan`, `bangui`) et associer les rôles (`is_asbr`, `is_route_reflector`) aux équipements.

```yaml
all:
  children:
    abidjan:
      vars:
        bgp_as: 37550
        igp_protocol: eigrp
        eigrp_as: 100
      hosts:
        # Définir vos hôtes ici (ex: RR-1, RA-1...)
    bangui:
      vars:
        bgp_as: 328221
        igp_protocol: ospf
        ospf_process_id: 1
      hosts:
        # Définir vos hôtes ici (ex: RB-1, RB-2...)
```

---

## 2. Rôles & Sécurité : Comment procéder ?

### A. Gestion de la Sécurité (Ansible Vault)
Ne stockez jamais de secrets en clair. Utilisez Ansible Vault pour sécuriser les clés sensibles.
*   **Fichier cible :** [`group_vars/all/vault.yml`](4-Automation/ansible/group_vars/all/vault.yml)
*   **Variables à définir :** `vault_eigrp_key`, `vault_ospf_key`, `vault_bgp_password`.

### B. Déploiement des Rôles (IGP & BGP)
L'automatisation est segmentée pour une gestion granulaire.
1.  **Rôle IGP ([`roles/igp/`](4-Automation/ansible/roles/igp/)) :** Configure l'authentification MD5 et les processus de routage interne.
    *   *Orientation :* Assurez-vous que les variables `eigrp_interfaces` ou `ospf_interfaces` sont correctement renseignées dans les [`group_vars`](4-Automation/ansible/group_vars/) spécifiques à chaque site avant de lancer ce rôle.
2.  **Rôle BGP ([`roles/bgp/`](4-Automation/ansible/roles/bgp/)) :** Gère le peering iBGP, eBGP (avec GTSM) et la redistribution.
    *   *Orientation :* Ce rôle s'appuie sur la variable `is_asbr`. Vérifiez bien cette configuration dans [`inventory.yml`](4-Automation/ansible/inventory.yml) pour que la sécurité eBGP (MD5 + GTSM) soit appliquée uniquement aux routeurs de bordure.

---

## 3. Workflow de Déploiement Conseillé

Pour garantir une mise en œuvre sans interruption de service :

1.  **Validation Préalable (Dry-Run) :** 
    Avant toute application, simulez les changements pour vérifier la syntaxe et l'impact.
    ```bash
    ansible-playbook -i inventory.yml playbooks/deploy_igp.yml -C
    ansible-playbook -i inventory.yml playbooks/deploy_bgp.yml -C
    ```

2.  **Déploiement Incrémental :**
    Appliquez d'abord le plan IGP, vérifiez la convergence des tables de routage, puis passez au plan BGP.

3.  **Vérification de l'état :**
    Après le déploiement, utilisez des tâches de diagnostic pour confirmer :
    *   Le statut des sessions BGP (`Established`).
    *   La présence des routes redistribuées dans les tables de routage.
    *   La connectivité de bout-en-bout via des tests automatisés (`cisco.ios.ios_ping`).

---
*Ce guide vise à simplifier l'exploitation. Pour toute modification majeure de la topologie, mettez à jour l'inventaire avant d'adapter les variables de groupe.*
