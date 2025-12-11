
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

voir fichier pdf topo_logique_dc.pdf

#### 4.1.2 Segmentation logique

##### Zone INTERNE – VLANs

| Zone   | VLAN ID | Nom VLAN       | Sous-réseau          | Usage principal                                     |
|--------|---------|----------------|-----------------------|------------------------------------------------------|
| Interne | 10      | VLAN_MGT_INT   | 192.168.10.0/24       | Management des hyperviseurs internes (Proxmox MGT). |
| Interne | 11      | VLAN_CLS_INT   | 192.168.11.0/24       | Réseau corosync / cluster Proxmox interne.          |
| Interne | 12      | VLAN_STO_INT   | 192.168.12.0/24       | Stockage (NFS/iSCSI) vers SAN interne.              |
| Interne | 13      | VLAN_BCK_INT   | 192.168.13.0/24       | Trafic de backup vers NAS interne.                  |
| Interne | 14      | VLAN_SRV_INT   | 192.168.14.0/24       | Services internes : AD, DNS, ERP, CRM, supervision. |
| Interne | 15      | VLAN_RND_INT   | 192.168.15.0/24       | Machines de test / environnement R&D interne.       |
| Interne | 16      | VLAN_ADM_INT   | 192.168.16.0/24       | Accès Jump-INT pour administration interne.         |

##### Zone DMZ – VLANs

| Zone | VLAN ID | Nom VLAN        | Sous-réseau          | Usage principal                                              |
|------|---------|------------------|-----------------------|----------------------------------------------------------------|
| DMZ  | 20      | VLAN_MGT_DMZ     | 192.168.20.0/24       | Management des hyperviseurs et VMs de la DMZ.                 |
| DMZ  | 21      | VLAN_CLS_DMZ     | 192.168.21.0/24       | Réseau cluster/corosync pour hyperviseurs DMZ.                |
| DMZ  | 22      | VLAN_STO_DMZ     | 192.168.22.0/24       | Stockage (NFS/iSCSI) DMZ → SAN DMZ.                           |
| DMZ  | 23      | VLAN_BCK_DMZ     | 192.168.23.0/24       | Backups DMZ vers NAS dédié.                                   |
| DMZ  | 24      | VLAN_WEB_DMZ     | 192.168.24.0/24       | Reverse proxy et serveur Web vitrine.                         |
| DMZ  | 25      | VLAN_DNS_DMZ     | 192.168.25.0/24       | DNS public, mail gateway / relay.                             |
| DMZ  | 26      | VLAN_ECO_DMZ     | 192.168.26.0/24       | Serveur E-commerce (zone PCI-DSS isolée).                     |
| DMZ  | 27      | VLAN_ADM_DMZ     | 192.168.27.0/24       | Accès Jump-DMZ pour administration des services DMZ.          |


### 4.1.3 Services hébergés

La Datacenter héberge l’ensemble des services critiques de l’entreprise.
Ils sont répartis entre **deux clusters Proxmox** : un **cluster interne** (services internes) et un **cluster DMZ** (services exposés).

---

#### 4.1.3.1 Cluster Proxmox

#### **Cluster interne**

* **Hyperviseurs :** Hyp-INT-01, Hyp-INT-02
* **VLAN utilisés :**

  * VLAN_MGT_INT (gestion Proxmox),
  * VLAN_CLS_INT (corosync),
  * VLAN_STO_INT (stockage),
  * VLAN_BCK_INT (backup),
  * VLAN_SRV_INT (services internes).
* **Rôle :** héberge les services critiques internes : AD, DNS interne, ERP, CRM, supervision, R&D.
* **Contrainte :** aucun service exposé à Internet.

#### **Cluster DMZ**

* **Hyperviseurs :** Hyp-DMZ-01, Hyp-DMZ-02
* **VLAN utilisés :**

  * VLAN_MGT_DMZ, VLAN_CLS_DMZ, VLAN_STO_DMZ, VLAN_BCK_DMZ,
  * VLAN_WEB_DMZ, VLAN_ECO_DMZ, VLAN_DNS_DMZ.
* **Rôle :** héberge les services exposés au public (reverse proxy, Web, E-commerce, DNS public, mail).
* **Contrainte :** administration uniquement via Jump-DMZ + FW_DMZ.

---

##### 4.1.3.2 AD / DNS / DHCP interne

* **Localisation :** cluster interne (VLAN_SRV_INT – 192.168.14.0/24).
* **Rôle AD :** authentification des utilisateurs, politiques GPO, gestion des comptes.
* **Rôle DNS interne :** résolution interne du domaine, nécessaires aux services ERP/CRM, au cluster, aux postes LAN.
* **Rôle DHCP interne :** distribution des adresses IP pour les VLAN du siège.
* **Contrainte :** non accessible depuis Internet, flux limités aux VLAN users + VPN nomades.

---

##### 4.1.3.3 Serveurs applicatifs (ERP, CRM)

* **Localisation :** cluster interne, VLAN_SRV_INT.
* **Accès autorisés :** VLAN_ADMIN, VLAN_COM, VLAN_IT, VPN SSL.
* **Protocoles :** HTTPS (443).
* **Rôle ERP :** gestion commandes, facturation, reporting administratif et commercial.
* **Rôle CRM :** gestion du pipeline commercial, clients, contacts.
* **Contrainte :** aucun flux direct depuis DMZ ; accessible uniquement via LAN / VPN.

---

#### 4.1.3.4 DMZ : Web, E-commerce, DNS public, Mail, Proxy

##### **Reverse proxy (VLAN_WEB_DMZ)**

* Point d’entrée unique pour tous les services Web.
* Gère HTTPS, redirections, filtrage basique, offload TLS.
* Intermédiaire obligatoire vers E-commerce (HTTPS only).

##### **Serveur Web vitrine (VLAN_WEB_DMZ)**

* Héberge le site vitrine institutionnel.
* Non critique mais exposé.

##### **Serveur E-commerce (VLAN_ECO_DMZ, PCI-DSS)**

* Zone isolée dédiée au site marchand.
* Aucun accès direct depuis Internet, uniquement via reverse proxy.
* Flux chiffré end-to-end (443) reverse proxy → backend.

##### **DNS public (VLAN_DNS_DMZ)**

* Sert les enregistrements publics du domaine (A, MX, CNAME).
* Accessible depuis Internet en DNS 53 TCP/UDP.

##### **Mail gateway / Relay (VLAN_DNS_DMZ)**

* Assure relais SMTP sortant (vers Proton Mail ou autre fournisseur).
* Reçoit les connexions mail entrantes si nécessaire.

---

##### 4.1.3.5 Supervision

* **Localisation :** cluster interne (VLAN_SRV_INT).
* **Rôle :** monitoring des hyperviseurs, VMs internes, services ERP/CRM, réseau (ICMP, HTTP, SNMP).
* **Accès :** réservé au VLAN_IT et Jump-INT.
* **Type :** solution type Zabbix / Centreon.

---

##### 4.1.3.6 Backup / SAN

* **Localisation :** SAN interne + SAN DMZ

  * VLAN_STO_INT / VLAN_STO_DMZ (stockage primaire)
  * VLAN_BCK_INT / VLAN_BCK_DMZ (backup dédié)
* **Rôle :**

  * Stockage des VMs (NFS/iSCSI).
  * Réplication Proxmox interne et DMZ.
  * Sauvegardes quotidiennes via Proxmox Backup Server (PBS).
* **Contrainte :** séparation stricte Stockage / Backup pour éviter une compromission complète.

---

##### 4.1.3.7 R&D 

* **Localisation :** VLAN_RND_INT (192.168.15.0/24).
* **Rôle :** machines de test, sandbox, environnements QA.
* **Accès :** VLAN_RND uniquement + Jump-INT pour l’administration.
* **Contrainte :** aucun accès DMZ, aucun accès ERP/CRM, isolation stricte du LAN.

---

#### 4.1.4 Justification de l’architecture logique

L’architecture logique de la Datacenter a été conçue pour répondre simultanément aux besoins de sécurité, disponibilité, performance et conformité réglementaire. Les principes suivants structurent l’ensemble des choix techniques.

---

#### 1. Sécurité par segmentation

La Datacenter est divisée en deux zones principales : **Interne** et **DMZ**, chacune avec ses propres VLAN, stratégies d’accès et niveaux d’exposition.

* La **DMZ** héberge les services exposés à Internet (Web, E-commerce, DNS public, Mail, Reverse Proxy).
* La **zone interne** héberge les services critiques (AD, DNS interne, ERP, CRM, supervision, R&D).

Cette segmentation limite la surface d’attaque :
une compromission des services exposés dans la DMZ ne permet pas un accès direct aux services internes.

Les segments sensibles (Management, Stockage, Backup) sont isolés dans des VLAN dédiés, accessibles uniquement depuis des jump servers.

---

#### 2. Conformité PCI-DSS pour l’E-commerce

La plateforme E-commerce est isolée dans un VLAN spécifique (VLAN_ECO_DMZ), distinct du reste de la DMZ, pour respecter les principes de **Cardholder Data Environment (CDE)**.

Les exigences PCI-DSS se traduisent par :

* Flux entrants obligatoirement terminés sur un **reverse proxy**.
* Flux reverse proxy → E-commerce limités au **HTTPS only (443)**.
* Aucun accès direct LAN → E-commerce.
* Administration via **Jump-DMZ**, filtrée par FW_DMZ.
* Stockage et backups séparés des autres environnements.

Cette approche réduit fortement les risques liés à l’exposition publique.

---

#### 3. Haute disponibilité des services critiques

La Datacenter repose sur **deux clusters Proxmox distincts** :

* **Cluster interne** : services AD, ERP, CRM, supervision, R&D.
* **Cluster DMZ** : reverse proxy, Web, E-commerce, DNS public, mail.

Chaque cluster dispose d’interconnexions dédiées pour :

* **corosync** (réseau de cluster),
* **stockage SAN** (NFS/iSCSI),
* **réseau de backup**,
* **réseau de management**.

La séparation des réseaux permet :

* d’éviter la congestion (corosync très sensible à la latence),
* de maintenir des performances stables,
* de permettre la migration live des VMs.

---

#### 4. Administration sécurisée via bastions

L’administration des hyperviseurs, VMs et équipements réseau passe **obligatoirement** par des jump servers dédiés :

* **Jump-INT** pour la zone interne,
* **Jump-DMZ** pour la DMZ.

Ces jump servers sont isolés dans des VLAN d’administration (VLAN_ADM_INT / VLAN_ADM_DMZ), accessibles uniquement par l’équipe IT.

Avantages :

* Aucun poste utilisateur ou VLAN interne ne peut atteindre les réseaux de management.
* Les flux d’administration sont filtrés par les firewalls.
* Journalisation centralisée des connexions administratives.

---

#### 5. Optimisation des flux internes

Le trafic interne (LAN ↔ DC interne) ne traverse pas FW_LAN :
il est géré directement par les **switches L3 (CSW-01/02/03)**.

Cette approche réduit :

* la latence pour AD/DNS/ERP/CRM,
* la charge inutile sur les firewalls,
* le risque de goulot d’étranglement.

Seuls les flux nécessitant une inspection passent par les firewalls :

* Internet ↔ DMZ,
* LAN ↔ DMZ,
* Administration DMZ.

---

#### 6. Cloisonnement strict des environnements

Chaque environnement est isolé pour éviter les interférences ou compromissions latérales :

* **R&D** : VLAN séparé dans le LAN, VLAN séparé dans le DC (VLAN_RND_INT), aucun accès aux services critiques.
* **E-commerce** : VLAN PCI-DSS distinct, pas de mélange avec Web vitrine.
* **Stockage / Backup** : séparés pour éviter qu’un ransomware touche les snapshots ou les SAN.
* **Management** : VLAN exclusifs pour les hyperviseurs et la supervision.

Cette séparation rend l’architecture résiliente et maintenable.

---

#### 7. Cohérence globale avec les contraintes PME

L’architecture reste adaptée à une PME :

* Deux clusters à deux hyperviseurs chacun : coût maîtrisé.
* SAN mutualisé par zone : simplicité et performance suffisante.
* VLANs clairement séparés mais nombre raisonnable.
* Administration centralisée via deux bastions plutôt qu’une solution complexe type PAM.

L’ensemble assure l’équilibre entre sécurité, performance et budget PME.

---

### 4.2 Topologie physique du datacenter

La topologie physique du Datacenter est organisée en trois racks principaux :

- **Rack zone INTERNE** : héberge le cluster interne (services AD/ERP/CRM/R&D).
- **Rack zone COEUR** : héberge les commutateurs de cœur (CSW-01/02/03) et FW_LAN.
- **Rack zone DMZ** : héberge le cluster DMZ (Web, E-commerce, DNS public, Mail) et FW_DMZ.

Chaque zone dispose de ses propres commutateurs de type Top-of-Rack (ToR), avec une double attache des hyperviseurs et des baies de stockage pour assurer une haute disponibilité.

#### 4.2.1 Schéma physique

Voir fichier topo_physique_dc.pdf

#### 4.2.1 Rack zone INTERNE

**Équipements principaux :**

- SW-INT-A, SW-INT-B : commutateurs ToR de la zone interne.
- Hyp-INT-01, Hyp-INT-02 : hyperviseurs du cluster Proxmox interne.
- SAN-INT : baie de stockage / sauvegarde interne.
- Jump-INT : bastion d’administration interne.

**Câblage :**

- Chaque hyperviseur (Hyp-INT-01/02) dispose de **2 interfaces réseau**, reliées à :
  - SW-INT-A
  - SW-INT-B

  Ces deux liens forment un **bond LACP** unique qui transporte tous les VLAN internes du cluster  
  (MGT_INT, CLS_INT, STO_INT, BCK_INT, SRV_INT, RND_INT).

- Le SAN-INT est relié en **redondance** aux deux ToR :
  - NIC1 → SW-INT-A
  - NIC2 → SW-INT-B  
  en **trunk** avec les VLAN **STO_INT** et **BCK_INT**.

- Jump-INT est relié en **access** au VLAN **ADM_INT** sur SW-INT-A.  
  Ce serveur sert de point d’entrée unique pour l’administration de la zone interne.

- Les deux switches SW-INT-A et SW-INT-B sont reliés au cœur LAN (CSW-02) via des **trunks uplink** transportant au minimum les VLAN :
  - SRV_INT (services internes AD/ERP/CRM),
  - RND_INT (R&D),
  - ADM_INT (administration).

#### Liaisons physiques – Zone INTERNE

| Équipement A | Port A | → | Équipement B | Port B | Type   | VLANs transportés                 |
|--------------|--------|---|--------------|--------|--------|-----------------------------------|
| Hyp-INT-01   | NIC1   | → | SW-INT-A     | G0/1   | LACP   | Tous VLAN INT (MGT/CLS/STO/BCK/SRV/RND) |
| Hyp-INT-01   | NIC2   | → | SW-INT-B     | G0/1   | LACP   | Tous VLAN INT                     |
| Hyp-INT-02   | NIC1   | → | SW-INT-A     | G0/2   | LACP   | Tous VLAN INT                     |
| Hyp-INT-02   | NIC2   | → | SW-INT-B     | G0/2   | LACP   | Tous VLAN INT                     |
| SAN-INT      | NIC1   | → | SW-INT-A     | G0/3   | Trunk  | STO_INT, BCK_INT                  |
| SAN-INT      | NIC2   | → | SW-INT-B     | G0/3   | Trunk  | STO_INT, BCK_INT                  |
| Jump-INT     | NIC1   | → | SW-INT-A     | G1/4   | Access | VLAN_ADM_INT                      |
| SW-INT-A     | G0/4   | → | CSW-02       | G1/1   | Trunk  | SRV_INT, RND_INT, ADM_INT         |
| SW-INT-B     | G0/4   | → | CSW-02       | G1/2   | Trunk  | SRV_INT, RND_INT, ADM_INT         |


#### 4.2.2 Rack zone COEUR

Le rack central regroupe les équipements de cœur de réseau du siège :

- CSW-01, CSW-02, CSW-03 : commutateurs L3 de distribution / cœur.
- FW_LAN : pare-feu entre le LAN interne et Internet.
- Connexion vers RT-01 (routeur FAI).

Les uplinks provenant des racks INTERNE et DMZ arrivent sur CSW-02 et FW_LAN, ce qui permet :
- le routage inter-VLAN côté LAN,
- le filtrage entre LAN et DMZ,
- l’accès à Internet via RT-01.

#### Liaisons physiques – Zone COEUR

| Équipement A | Port A | → | Équipement B | Port B | Type  | VLANs transportés          |
|--------------|--------|---|--------------|--------|-------|----------------------------|
| FW_LAN       | IF-2   | → | RT-01        | G0/1   | Trunk | Vers WAN / Internet        |
| FW_LAN       | IF-1   | → | CSW-03       | G1/1   | Trunk | Vers LAN interne           |
| FW_LAN       | IF-3   | → | FW_DMZ       | IF-3   | Trunk | Vers DMZ                   |   
| CSW-03       | G0/1   | → | CSW-02       | G0/3   | Trunk+LACP | Interconnexion cœur LAN    |
| CSW-03       | G0/2   | → | CSW-02       | G0/4   | Trunk+LACP | Interconnexion cœur LAN    |
| CSW-03       | G0/3   | → | CSW-01       | G0/3   | Trunk+LACP | Interconnexion cœur LAN    |
| CSW-03       | G0/4   | → | CSW-01       | G0/4   | Trunk+LACP | Interconnexion cœur LAN    |
| CSW-01       | G0/1   | → | CSW-02       | G0/1   | Trunk+LACP | Distribution / accès LAN   |
| CSW-01       | G0/2   | → | CSW-02       | G0/2   | Trunk+LACP | Distribution / accès LAN   |


#### 4.2.3 Rack zone DMZ

**Équipements principaux :**

- SW-DMZ-A, SW-DMZ-B : commutateurs ToR de la DMZ.
- Hyp-DMZ-01, Hyp-DMZ-02 : hyperviseurs du cluster Proxmox DMZ.
- SAN-DMZ : baie de stockage DMZ (données Web/E-commerce, etc.).
- Jump-DMZ : bastion d’administration DMZ.
- FW_DMZ : pare-feu entre le LAN (FW_LAN / cœur) et la zone DMZ.

**Câblage :**

- Chaque hyperviseur DMZ (Hyp-DMZ-01/02) est relié aux deux switches SW-DMZ-A/B :
  - NIC1 → SW-DMZ-A
  - NIC2 → SW-DMZ-B

  Ces liens forment un **bond LACP** unique transportant les VLAN :
  - MGT_DMZ, CLS_DMZ, STO_DMZ, BCK_DMZ,
  - WEB_DMZ, ECO_DMZ, DNS_DMZ, ADM_DMZ.

- Le SAN-DMZ est relié en **trunk redondant** à SW-DMZ-A et SW-DMZ-B avec les VLAN **STO_DMZ** et **BCK_DMZ**.

- Jump-DMZ est relié en **access** au VLAN **ADM_DMZ** sur SW-DMZ-A.  
  Toute administration des services DMZ se fait via ce bastion.

- FW_DMZ dispose de **deux interfaces connectées aux ToR DMZ** :
  - IF-1 → SW-DMZ-A (trunk WEB/ECO/DNS/ADM)
  - IF-2 → SW-DMZ-B (trunk WEB/ECO/DNS/ADM)

  Ces liens transportent les VLAN des services DMZ exposés.

- Une troisième interface IF-3 de FW_DMZ est reliée à **FW_LAN**, ce qui permet de chaîner :
  - LAN → FW_LAN → FW_DMZ → DMZ.

#### 4.2.4 Redondance et haute disponibilité

La topologie physique du Datacenter est conçue pour tolérer la panne d’un équipement ToR ou d’un lien unique :

- Chaque hyperviseur (interne et DMZ) est relié à **deux switches ToR** via un bond LACP.  
  La perte d’un switch ou d’un lien ne coupe pas l’accès aux VMs.

- Les baies SAN (INT et DMZ) sont également multi-homées sur les deux ToR de leur zone.

- FW_DMZ est connecté à **deux switches DMZ** (SW-DMZ-A/B), ce qui permet de maintenir les flux Internet ↔ DMZ même en cas de panne d’un des ToR.

- Les ToR internes sont tous deux reliés au cœur LAN (CSW-02) par des uplinks redondants.

En résumé, une panne isolée d’un switch ToR ou d’un lien ne doit pas interrompre les services critiques du Datacenter ; elle ne fait que réduire la capacité disponible.

#### Liaisons physiques – Zone DMZ

| Équipement A | Port A | → | Équipement B | Port B | Type   | VLANs transportés                          |
|--------------|--------|---|--------------|--------|--------|--------------------------------------------|
| FW_DMZ       | IF-1   | → | SW-DMZ-A     | G0/4   | Trunk  | WEB_DMZ, ECO_DMZ, DNS_DMZ, ADM_DMZ         |
| FW_DMZ       | IF-2   | → | SW-DMZ-B     | G0/4   | Trunk  | WEB_DMZ, ECO_DMZ, DNS_DMZ, ADM_DMZ         |
| FW_DMZ       | IF-3   | → | FW_LAN       | IF-3   | Trunk  | Interconnexion LAN ↔ DMZ                    |
| Hyp-DMZ-01   | NIC1   | → | SW-DMZ-A     | G0/1   | LACP   | Tous VLAN DMZ (MGT/CLS/STO/BCK/WEB/ECO/DNS/ADM) |
| Hyp-DMZ-01   | NIC2   | → | SW-DMZ-B     | G0/1   | LACP   | Tous VLAN DMZ                              |
| Hyp-DMZ-02   | NIC1   | → | SW-DMZ-A     | G0/2   | LACP   | Tous VLAN DMZ                              |
| Hyp-DMZ-02   | NIC2   | → | SW-DMZ-B     | G0/2   | LACP   | Tous VLAN DMZ                              |
| SAN-DMZ      | NIC1   | → | SW-DMZ-A     | G0/3   | Trunk  | STO_DMZ, BCK_DMZ                           |
| SAN-DMZ      | NIC2   | → | SW-DMZ-B     | G0/3   | Trunk  | STO_DMZ, BCK_DMZ                           |
| Jump-DMZ     | NIC1   | → | SW-DMZ-A     | G1/1   | Access | VLAN_ADM_DMZ                               |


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
