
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

Exemple : LAN ↔ AD, R&D ↔ machines de test, ERP ↔ utilisateurs.

### 5.2 Flux DMZ

Exemple: Internet → Web / E-commerce.

### 5.3 Flux inter-sites

Exemple: Tunnel IPSec site-to-site.

### 5.4 Flux nomades

Exemple: VPN SSL → LAN interne.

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
