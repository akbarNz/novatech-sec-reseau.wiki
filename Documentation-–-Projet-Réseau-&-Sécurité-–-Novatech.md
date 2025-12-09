
# Projet Réseau & Sécurité – Novatech

---

## 1. Introduction

### 1.1 Contexte

Résumé du contexte de l’entreprise Novatech, structure, activités, effectifs, enjeux informatiques.

### 1.2 Objectifs du projet

* Concevoir l’architecture réseau globale
* Sécuriser les flux internes et externes
* Mettre en place une DMZ sécurisée
* Gérer les accès inter-sites et nomades
* Structurer le datacenter (logique & physique)
* Présenter un POC fonctionnel sous CML

### 1.3 Périmètre du projet

Indiquer ce qui est inclus et exclu selon l’énoncé.

---

## 2. Présentation des besoins

### 2.1 Besoins fonctionnels

* Accès Internet par site
* VPN nomades
* VPN inter-sites (IPSec)
* Wi-Fi invités isolé
* Accès aux serveurs internes : ERP, CRM, AD
* Services publics : Web, E-commerce, DNS, Mail

### 2.2 Besoins techniques

* Segmentation VLAN
* DMZ sécurisée
* Datacenter virtualisé Proxmox
* Réplication et sauvegardes
* Filtrage firewall strict
* IPv6 désactivé

### 2.3 Contraintes

* Budget PME
* Maximum 5 machines en fonctionnement dans le POC CML
* Documentation claire et justifiée
* Sécurité renforcée pour R&D et PCI-DSS

---

## 3. Topologies réseau globales

### 3.1 Topologie logique – Siège

#### 3.1.1 Schéma logique

*(Insérer diagramme)*


ID / Nom | Adresse Réseau | Masque | Description / Usage
-- | -- | -- | --
VPN_S2S | 10.255.0.0 | /30 | Liaison Siège <-> Atelier. Tunnel IPsec permanent pour relier les deux bâtiments.
VPN_USERS | 10.255.10.0 | /24 | Commerciaux Nomades. Pool d'adresses pour les clients VPN SSL.
WAN_SIEGE | (Public IP) | /xx | IP Publique fournie par le FAI (Fibre) au Siège.
WAN_ATELIER | (Public IP) | /xx | IP Publique fournie par le FAI (xDSL) à l'Atelier.



#### 3.1.2 VLAN du siège


VLAN | Nom | Usage | Sous-réseau | Justification
-- | -- | -- | -- | --
10 | ADMIN | Administratif Siège |  10.10.10.0/24 |
20 | R&D | Recherche & Dév. |10.10.20.0/24 | Isoler strictement 3
30 | COMMERCE | Commerciaux |  10.10.30.0/24 |
50 | DMZ_WEB | Web Vitrine | 10.10.50.0/24 |Public 
60 | DMZ_ECOMM | E-commerce (PCI-DSS) | 10.10.60.0/24 |Isolé du Web Vitrine 
70 | GUEST | Wi-Fi Invités | 10.10.70.0/24 |Accès Internet direct uniquement 
99 | MNGT | Management IT |10.10.99.0/24 | Administration réseau
100 | SECU | Vidéosurveillance/Alarme |  10.10.100.0/24 |
300 | SERVERS | Datacenter Interne | 10.10.300.0/24 |AD, DNS, Fichiers, ERP



#### 3.1.3 Accès et filtrage

Décrire les flux autorisés et interdits.

### 3.2 Topologie logique – Site Production

#### 3.2.1 Schéma logique

*(Insérer diagramme)*

#### 3.2.2 VLAN du site Production

| VLAN | Nom | Usage | Sous-réseau | Justification |
-- | -- | -- | -- | --
10 | ADMIN | Administratifs locaux & Logistique2. Identique au siège. | 10.20.10.0/24 | 
20 | R&D | Recherche & Dév (Partie Atelier). Doit accéder aux mêmes ressources sécurisées que la R&D du siège. | 10.20.20.0/24 | Isolement Strict.
40 | PRODUCTION | Chaîne d'assemblage informatisée. Souvent des automates qui ne doivent pas aller sur Internet. | 10.20.40.0/24 |
45 | INDUSTRIAL | Stocks et logistique | 10.20.45.0/24 |
99 | MNGT/IT | Équipe IT locale. Gestion des switchs et bornes Wi-Fi. | 10.20.99.0/24 |
100 | SECURITY | Caméras & Alarmes. | 10.20.100.0/24



#### 3.2.3 Contraintes spécifiques

Expliquer les particularités du réseau industriel / ateliers.

---

## 4. Topologie du datacenter

### 4.1 Topologie logique du datacenter

#### 4.1.1 Schéma logique du DC

*(Insérer diagramme)*

#### 4.1.2 Segmentation logique

| VLAN | Nom | Usage | Sous-réseau | Commentaires |
| ---- | --- | ----- | ----------- | ------------ |

#### 4.1.3 Services hébergés

* Cluster Proxmox
* AD / DNS / DHCP interne
* Serveurs applicatifs (ERP, CRM)
* DMZ : Web, E-commerce, DNS public, Mail, Proxy
* Supervision
* Backup / NAS
* R&D si applicable

#### 4.1.4 Justification de l’architecture logique

Expliquer les choix techniques.

### 4.2 Topologie physique du datacenter

#### 4.2.1 Schéma physique

*(Insérer diagramme)*

#### 4.2.2 Équipements du DC

| Équipement | Rôle | Caractéristiques | Emplacement |
| ---------- | ---- | ---------------- | ----------- |

#### 4.2.3 Connexions et câblage

* Hyperviseurs → Switch ToR
* NAS → Switch ToR
* Switches → Firewall DMZ / Firewall LAN
* Agrégation de liens (LACP)
* Redondance

#### 4.2.4 Disponibilité et résilience

* Réplication entre datacenters
* Haute disponibilité Proxmox
* Backup séparé

---

## 5. Diagramme des flux

### 5.1 Flux internes

#### 5.1.1 Utilisateurs du siège ↔ AD / DNS interne

| ID  | Source (VLAN / zone)                                   | Destination (VLAN / zone)                         | Services / Ports           | Routage / Équipements         | Description                                                         |
|-----|---------------------------------------------------------|---------------------------------------------------|-----------------------------|--------------------------------|---------------------------------------------------------------------|
| FI1 | VLAN_ADMIN, VLAN_COM, VLAN_RND, VLAN_IT (10.10.x.0/16) | AD / DNS interne – VLAN_SRV_INT (192.168.14.0/24) | AD/DNS (53, 88, 389, 445…) | Routage L3 via CSW-01 / CSW-02 | Authentification AD et résolution DNS interne pour tous les users. |

#### 5.1.2 Utilisateurs ↔ ERP

| ID  | Source (VLAN / zone)                        | Destination (VLAN / zone)                          | Services / Ports | Routage / Équipements         | Description                                                         |
|-----|----------------------------------------------|-----------------------------------------------------|------------------|--------------------------------|---------------------------------------------------------------------|
| FI2 | VLAN_ADMIN, VLAN_COM, VLAN_IT (10.10.x.0/16) | ERP – VLAN_SRV_INT (192.168.14.0/24)               | HTTPS (443)      | Routage L3 via CSW-01 / CSW-02 | Accès ERP pour Admin, Commerce et IT (maintenance).                 |

#### 5.1.3 Utilisateurs ↔ CRM

| ID  | Source (VLAN / zone)                        | Destination (VLAN / zone)                          | Services / Ports | Routage / Équipements         | Description                                                         |
|-----|----------------------------------------------|-----------------------------------------------------|------------------|--------------------------------|---------------------------------------------------------------------|
| FI3 | VLAN_ADMIN, VLAN_COM, VLAN_IT (10.10.x.0/16) | CRM – VLAN_SRV_INT (192.168.14.0/24)               | HTTPS (443)      | Routage L3 via CSW-01 / CSW-02 | Accès CRM pour Commerce, Admin et IT.                              |

#### 5.1.4 R&D ↔ Machines de test (DC interne)

| ID  | Source (VLAN / zone)                     | Destination (VLAN / zone)                         | Services / Ports         | Routage / Équipements         | Description                                                          |
|-----|-------------------------------------------|----------------------------------------------------|---------------------------|--------------------------------|----------------------------------------------------------------------|
| FI4 | VLAN_RND (10.10.x.0/24 – siège R&D)       | VMs de test – VLAN_RND_INT (192.168.15.0/24)      | HTTP, SSH, RDP, etc.     | Routage L3 via CSW-01 / CSW-02 | Accès R&D à leurs machines de test hébergées dans le DC interne.    |

#### 5.1.5 IT ↔ Jump-INT (bastion interne)

| ID  | Source (VLAN / zone)                    | Destination (VLAN / zone)                            | Services / Ports    | Routage / Équipements         | Description                                                               |
|-----|------------------------------------------|--------------------------------------------------------|----------------------|--------------------------------|---------------------------------------------------------------------------|
| FI5 | VLAN_IT (10.10.x.0/24 – postes IT)       | Jump-INT – VLAN_ADM_INT (192.168.16.0/24 – DC interne) | RDP (3389), SSH (22) | Routage L3 via CSW-01 / CSW-02 | Accès admin interne via Jump-INT ; aucun accès direct aux VLAN MGT_INT. |

### 5.2 Flux DMZ

#### 5.2.1 Internet → Web (via reverse proxy)

| ID  | Source         | Destination (VLAN / zone)                      | Services / Ports  | Routage / Équipements                          | Description                                        |
|-----|-----------------|------------------------------------------------|--------------------|-------------------------------------------------|----------------------------------------------------|
| FD1 | Internet (any) | Reverse proxy – VLAN_WEB_DMZ (192.168.24.x)    | HTTP/HTTPS (80/443)| RT-01 → FW_LAN → FW_DMZ → SW_DMZ               | Accès public au site vitrine via reverse proxy.    |

#### 5.2.2 Internet → E-commerce (via reverse proxy)

| ID  | Source         | Destination (VLAN / zone)                      | Services / Ports | Routage / Équipements                          | Description                                                                 |
|-----|-----------------|------------------------------------------------|-------------------|-------------------------------------------------|-----------------------------------------------------------------------------|
| FD2 | Internet (any) | Serveur e-commerce – VLAN_ECO_DMZ (192.168.26.x) | HTTPS (443)       | RT-01 → FW_LAN → FW_DMZ → SW_DMZ → Reverse proxy | Accès e-commerce via reverse proxy ; aucun accès direct au VLAN_ECO_DMZ.   |

#### 5.2.3 Reverse proxy → Web vitrine

| ID  | Source                                     | Destination                              | Services / Ports | Routage / Équipements | Description                             |
|-----|---------------------------------------------|-------------------------------------------|------------------|------------------------|-----------------------------------------|
| FD3 | Reverse proxy – VLAN_WEB_DMZ (192.168.24.x) | Web vitrine – VLAN_WEB_DMZ (192.168.24.x) | HTTP/HTTPS       | Intra-SW_DMZ           | Routage interne HTTP/HTTPS vers le web. |

#### 5.2.4 Reverse proxy → E-commerce (HTTPS only, PCI-DSS)

| ID  | Source                                     | Destination                                 | Services / Ports | Routage / Équipements                | Description                                                       |
|-----|---------------------------------------------|----------------------------------------------|------------------|---------------------------------------|-------------------------------------------------------------------|
| FD4 | Reverse proxy – VLAN_WEB_DMZ (192.168.24.x) | E-commerce – VLAN_ECO_DMZ (192.168.26.x)     | HTTPS (443 only) | SW_DMZ → FW_DMZ → SW_DMZ             | Flux interne DMZ chiffré, conforme PCI-DSS, filtré par FW_DMZ.    |

#### 5.2.5 Internet → DNS Public

| ID  | Source                    | Destination                                 | Services / Ports | Routage / Équipements              | Description                                      |
|-----|----------------------------|----------------------------------------------|------------------|-------------------------------------|--------------------------------------------------|
| FD5 | Résolveurs Internet (any) | DNS public – VLAN_DNS_DMZ (192.168.25.0/24) | DNS (53 TCP/UDP) | RT-01 → FW_LAN → FW_DMZ → SW_DMZ   | Résolution DNS externe pour le domaine public.   |

#### 5.2.6 Mail gateway DMZ → Internet

| ID  | Source                                     | Destination                      | Services / Ports      | Routage / Équipements                                | Description                                                  |
|-----|---------------------------------------------|----------------------------------|------------------------|---------------------------------------------------------|--------------------------------------------------------------|
| FD6 | Mail gateway – VLAN_DNS_DMZ (192.168.25.x) | Serveurs SMTP sur Internet       | SMTP/SMTPS (25, 465…) | SW_DMZ → FW_DMZ → FW_LAN → RT-01                      | Envoi des mails sortants via fournisseur externe (Proton).  |

#### 5.2.7 Utilisateurs internes (sauf R&D) → DMZ Web/E-commerce

| ID  | Source (VLAN users)                                 | Destination                         | Services / Ports | Routage / Équipements                               | Description                                                                               |
|-----|------------------------------------------------------|--------------------------------------|------------------|----------------------------------------------------|-------------------------------------------------------------------------------------------|
| FD7 | VLAN_ADMIN, VLAN_COM, VLAN_IT (10.10.x)              | Reverse proxy – VLAN_WEB_DMZ (192.168.24.x) | HTTP/HTTPS       | CSW-01 → CSW-03 → FW_LAN → FW_DMZ → SW_DMZ          | Les utilisateurs internes (sauf R&D) accèdent au site Web et e-commerce via reverse proxy. |

#### 5.2.8 Jump-DMZ → Management DMZ (via FW_DMZ)

| ID  | Source                                      | Destination                                    | Services / Ports         | Routage / Équipements               | Description                                                                                  |
|-----|----------------------------------------------|-------------------------------------------------|---------------------------|--------------------------------------|----------------------------------------------------------------------------------------------|
| FD8 | Jump-DMZ – VLAN_ADM_DMZ (192.168.27.0/24)   | Cluster/VMs DMZ – VLAN_MGT_DMZ (192.168.20.x) | Admin (HTTPS 8006, SSH…) | SW_DMZ → FW_DMZ → SW_DMZ            | Toute admin de la DMZ passe via Jump-DMZ et FW_DMZ. Aucun poste LAN n’accède à MGT_DMZ.     |

### 5.3 Flux inter-sites

#### 5.3.1 Tunnel IPSec site-to-site

| ID  | Source (site production)  | Destination (siège)                 | Services / Ports | Routage / Équipements            | Description                                           |
|-----|----------------------------|--------------------------------------|------------------|-----------------------------------|-------------------------------------------------------|
| FS1 | 10.20.0.0/16               | 10.10.0.0/16 + 192.168.x.0/24 (DC)   | IP (tunnel IPSec)| RT-Prod ↔ RT-01 (tunnel IPSec)    | Chiffrement des communications inter-sites.           |

#### 5.3.2 Utilisateurs production ↔ DC interne

| ID  | Source (site production)       | Destination (DC interne)                     | Services / Ports                 | Routage / Équipements                        | Description                                                         |
|-----|--------------------------------|----------------------------------------------|----------------------------------|-----------------------------------------------|---------------------------------------------------------------------|
| FS2 | VLANs Production (10.20.x.0/16)| AD / ERP / CRM – VLAN_SRV_INT (192.168.14.x) | AD/DNS, HTTPS (443), etc.        | Prod LAN → RT-Prod → Tunnel IPSec → RT-01 → CSW-01/02 | Utilisateurs du site prod accèdent aux services DC via tunnel IPSec. |

### 5.4 Flux nomades

#### 5.4.1 VPN SSL nomades → ERP/CRM

| ID  | Source (VPN)                  | Destination (DC interne)                     | Services / Ports | Routage / Équipements                                     | Description                                                               |
|-----|--------------------------------|----------------------------------------------|------------------|------------------------------------------------------------|---------------------------------------------------------------------------|
| FN1 | Pool VPN_SSL (ex. 10.99.0.0/24)| ERP/CRM – VLAN_SRV_INT (192.168.14.x)       | HTTPS (443)      | Internet → RT-01 → FW_LAN → CSW-03 → CSW-01/02 → DC interne | Les utilisateurs nomades accèdent à ERP/CRM via VPN SSL.                  |

#### 5.4.2 VPN SSL nomades → AD/DNS (optionnel)

| ID  | Source (VPN)                  | Destination (DC interne)                         | Services / Ports      | Routage / Équipements                                     | Description                                                                  |
|-----|--------------------------------|--------------------------------------------------|-----------------------|------------------------------------------------------------|------------------------------------------------------------------------------|
| FN2 | Pool VPN_SSL (10.99.0.0/24)    | AD/DNS – VLAN_SRV_INT (192.168.14.0/24)         | AD/DNS (53, 88, etc.) | Internet → RT-01 → FW_LAN → CSW-03 → CSW-01/02 → DC interne | Permet l’authentification AD/DNS interne depuis un laptop en VPN. (Option.) |


*(Insérer diagrammes et tables de flux)*

---

## 6. Sécurité du réseau

### 6.1 Segmentation

* VLAN
* Zones firewall
* Isolation R&D
* DMZ multi-tier

### 6.2 Politiques firewall

* Politique "deny all by default"
* Flux autorisés par zones
* Règles spécifiques

### 6.3 Accès distants

* VPN SSL nomades
* VPN IPSec inter-sites

### 6.4 Désactivation IPv6

Justification et méthode.

### 6.5 Hardening (niveau examen)

* Administration sécurisée
* Journaux
* ACL
* NAT et PAT
* Sécurisation du Wi-Fi invité

---

## 7. Preuve de concept (POC) – Cisco CML

### 7.1 Objectif du POC

Objectifs pédagogiques.

### 7.2 Topologie CML

*(Insérer diagramme)*

### 7.3 Machines du POC

| Machine | Rôle | Fonction | Image/OS | Commentaires |
| ------- | ---- | -------- | -------- | ------------ |

### 7.4 Configurations remarquables

*(Extraits d’ACL, NAT, VLAN, OSPF, VPN, etc.)*

### 7.5 Tests réalisés

* Ping inter-VLAN
* Accès DMZ
* VPN nomade fonctionnel
* Isolation R&D vérifiée

---

## 8. Hypothèses et justification globale

* Choix du design
* Contraintes budgétaires
* Risques identifiés
* Alternatives (ex : cluster DMZ séparé)

---

## 9. Conclusion

Résumé de l’architecture finale et pistes d’amélioration.

---

## 10. Annexes

### 10.1 Schémas HD

### 10.2 Plan d’adressage complet

### 10.3 Table VLAN complète

### 10.4 Table de flux firewall

### 10.5 Configurations brutes

---
