# Projet réseau multisite — Cisco Packet Tracer

**Inès — Bachelor Administrateur d'infrastructures sécurisées (AIS)**  
La Plateforme, Lille · ECF réseau Cisco · Décembre 2026  
**Version 1.0 — 25 décembre 2026**

## À propos du projet

Le but de ce projet était de construire une infrastructure réseau reliant plusieurs sites, à partir d'une topologie fournie dans le cadre de ma formation. Il ne s'agissait pas seulement de faire communiquer des ordinateurs : il fallait aussi organiser les réseaux, centraliser certains services, sécuriser les accès et rendre l'administration de l'infrastructure plus simple.

J'ai avancé site par site, en vérifiant chaque étape avant de passer à la suivante. Certains problèmes m'ont obligée à revenir sur mes configurations, notamment sur les trunks, les interfaces de management et le routage. C'est finalement cette partie du travail qui m'a le plus aidée à comprendre le fonctionnement du réseau.

> **Périmètre de cette documentation :** laboratoire réalisé dans Cisco Packet Tracer. Les commandes ci-dessous sont des extraits de configuration et des modèles reconstitués à partir des manipulations et captures du TP, pas un export intégral des configurations IOS. Les résultats déclarés réussis sont distingués des tests qui restent à faire. Les mots de passe du TP ne sont pas publiés.

## Sommaire

1. [Objectifs et architecture](#1-objectifs-et-architecture)
2. [Plan d'adressage](#2-plan-dadressage)
3. [Roubaix — VLAN et switches multicouches](#3-roubaix--vlan-et-switches-multicouches)
4. [Dunkerque — VLAN et EtherChannel](#4-dunkerque--vlan-et-etherchannel)
5. [Marcq et Villeneuve — réseaux locaux et routage statique](#5-marcq-et-villeneuve--réseaux-locaux-et-routage-statique)
6. [Interconnexion WAN et EIGRP](#6-interconnexion-wan-et-eigrp)
7. [DHCP centralisé](#7-dhcp-centralisé)
8. [Accès au réseau externe — NAT/PAT](#8-accès-au-réseau-externe--natpat)
9. [Filtrage réseau — ACL](#9-filtrage-réseau--acl)
10. [Administration à distance — SSH](#10-administration-à-distance--ssh)
11. [Redondance de passerelle — HSRP](#11-redondance-de-passerelle--hsrp)
12. [Sécurisation d'un port — Port Security](#12-sécurisation-dun-port--port-security)
13. [Sauvegardes TFTP](#13-sauvegardes-tftp)
14. [Tests et validation](#14-tests-et-validation)
15. [Les problèmes rencontrés et leur résolution](#15-les-problèmes-rencontrés-et-leur-résolution)
16. [Améliorations proposées](#16-améliorations-proposées)
17. [Mémo des commandes](#17-mémo-des-commandes)
18. [Bilan personnel](#18-bilan-personnel)

## 1. Objectifs et architecture

L'énoncé demandait notamment un adressage cohérent, un seul serveur DHCP, l'administration à distance et les sauvegardes des équipements sur TFTP, VTP à Roubaix et Dunkerque, une ACL de filtrage et le routage EIGRP sur le WAN. Les besoins complémentaires portent sur la redondance de la passerelle du serveur TFTP et le Port Security sur un port Gigabit.

La topologie fournie nomme Marcq-en-Barœul sur le schéma alors que le texte mentionne Mons-en-Barœul. J'ai conservé le nom **Marcq** utilisé dans la maquette. Les deux réseaux de Marcq et de Villeneuve sont raccordés à des interfaces physiques distinctes du routeur ; leur communication est assurée par le routage IP, sans trunk ni sous-interface sur ces sites.

| Site | Rôle dans l'infrastructure |
|---|---|
| Roubaix | Deux domaines VTP, six VLAN utilisateurs, routage sur switches L3 |
| Dunkerque | Trois VLAN utilisateurs, triangle de switches, LACP et Router-on-a-Stick |
| Marcq-en-Barœul | Deux LAN, routeur EIGRP et liaison vers Villeneuve |
| Villeneuve-d'Ascq | Deux LAN, routage statique vers Marcq |
| Lomme | Routeur central, DHCP, NAT/PAT, filtrage vers TFTP |
| FAI | Accès au serveur externe simulé |
| Réseau TFTP | Sauvegardes, passerelle HSRP et port serveur sécurisé |

Au total : **21 équipements réseau, 29 postes clients DHCP et deux serveurs simulés.** Les équipements se répartissent en 7 routeurs, 2 switches multicouches et 12 switches L2.

### Vue d'ensemble

```mermaid
flowchart LR
    V["Villeneuve<br/>LAN 200 / 201"] ---|"Statique · 10.59.4.0/30"| M["Marcq<br/>LAN 150 / 151"]
    M ---|"EIGRP · 10.59.1.0/30"| L["Lomme<br/>DHCP • NAT • ACL"]
    R["Roubaix<br/>VLAN 40 à 90"] ---|"10.59.0.0/30"| L
    D["Dunkerque<br/>VLAN 10 à 30"] ---|"10.59.2.0/30"| L
    R ---|"10.59.3.0/30"| D
    L ---|"10.59.9.0/30"| F["FAI"]
    F --- E["Serveur externe<br/>209.161.47.2"]
    L --- TSW["SW_TFTP"]
    B["Lomme_Secours<br/>HSRP Standby"] --- TSW
    TSW --- T["TFTP<br/>192.168.100.1"]
```

Le schéma représente les liaisons effectivement retenues. Le HSRP fournit une adresse de passerelle virtuelle sur le LAN TFTP ; le routeur de secours n'a pas de liaison WAN indépendante.

## 2. Plan d'adressage

### Réseaux utilisateurs

Les passerelles se terminent en **.254**. Tous les réseaux utilisateurs sont en /24 (255.255.255.0). Les postes utilisent DHCP dans la configuration finale ; les IP statiques éventuellement utilisées pendant les premiers tests ne sont plus le plan définitif.

| Site | VLAN / LAN | Réseau | Passerelle | Clients DHCP observés |
|---|---:|---|---|---:|
| Dunkerque | 10 | 192.168.10.0/24 | 192.168.10.254 | 3 |
| Dunkerque | 20 | 192.168.20.0/24 | 192.168.20.254 | 3 |
| Dunkerque | 30 | 192.168.30.0/24 | 192.168.30.254 | 3 |
| Roubaix A | 40 | 192.168.40.0/24 | 192.168.40.254 | 2 |
| Roubaix A | 50 | 192.168.50.0/24 | 192.168.50.254 | 2 |
| Roubaix A | 60 | 192.168.60.0/24 | 192.168.60.254 | 2 |
| Roubaix B | 70 | 192.168.70.0/24 | 192.168.70.254 | 2 |
| Roubaix B | 80 | 192.168.80.0/24 | 192.168.80.254 | 2 |
| Roubaix B | 90 | 192.168.90.0/24 | 192.168.90.254 | 2 |
| Marcq | 150 | 192.168.150.0/24 | 192.168.150.254 | 2 |
| Marcq | 151 | 192.168.151.0/24 | 192.168.151.254 | 2 |
| Villeneuve | 200 | 192.168.200.0/24 | 192.168.200.254 | 2 |
| Villeneuve | 201 | 192.168.201.0/24 | 192.168.201.254 | 2 |

### Adresses de management

Les switches L2 disposent d'une IP de management sur leur SVI VLAN 1 et d'une passerelle, ce qui permet notamment le SSH et les sauvegardes vers TFTP.

| Équipement | Adresse /24 | Passerelle |
|---|---|---|
| Roubaix L3_A | 3.3.3.254 | Routage IP |
| Roubaix A S1 | 3.3.3.2 | 3.3.3.254 |
| Roubaix A S2 | 3.3.3.3 | 3.3.3.254 |
| Roubaix L3_B | 2.2.2.254 | Routage IP |
| Roubaix B S1 | 2.2.2.4 | 2.2.2.254 |
| Roubaix B S2 | 2.2.2.1 | 2.2.2.254 |
| Dunkerque S1 (gauche) | 1.1.1.1 | 1.1.1.254 |
| Dunkerque S2 (haut) | 1.1.1.3 | 1.1.1.254 |
| Dunkerque S3 (droite) | 1.1.1.2 | 1.1.1.254 |
| Marcq LAN 150 | 192.168.150.150 | 192.168.150.254 |
| Marcq LAN 151 | 192.168.151.151 | 192.168.151.254 |
| Villeneuve LAN 200 | 192.168.200.200 | 192.168.200.254 |
| Villeneuve LAN 201 | 192.168.201.201 | 192.168.201.254 |
| SW_TFTP | 192.168.100.251 | 192.168.100.254 (HSRP) |

Les réseaux 1.1.1.0/24, 2.2.2.0/24 et 3.3.3.0/24 ne sont **pas des réseaux privés RFC 1918**. Leur usage est limité à cette simulation. En production, je choisirais un plan d'adressage privé dédié au management.

### Liaisons entre équipements L3

| Réseau | Première extrémité | Seconde extrémité |
|---|---|---|
| 10.59.0.0/30 | Roubaix Se0/0/0 : 10.59.0.1 | Lomme Se0/0/1 : 10.59.0.2 |
| 10.59.1.0/30 | Lomme Se0/0/0 : 10.59.1.1 | Marcq Se0/0/0 : 10.59.1.2 |
| 10.59.2.0/30 | Lomme Se0/1/0 : 10.59.2.1 | Dunkerque Se0/0/0 : 10.59.2.2 |
| 10.59.3.0/30 | Roubaix Se0/0/1 : 10.59.3.1 | Dunkerque Se0/0/1 : 10.59.3.2 |
| 10.59.4.0/30 | Marcq Se0/0/1 : 10.59.4.1 | Villeneuve Se0/0/0 : 10.59.4.2 |
| 10.59.5.0/30 | L3_A Fa0/1 : 10.59.5.1 | L3_B Fa0/1 : 10.59.5.2 |
| 10.59.9.0/30 | FAI Gi0/0 : 10.59.9.1 | Lomme Gi0/0 : 10.59.9.2 |
| 192.168.0.0/24 | L3_B Fa0/2 : 192.168.0.1 | Roubaix Gi0/0 : 192.168.0.254 |

Le /30 laisse deux adresses utilisables : il est adapté aux liaisons point à point. Masque : 255.255.255.252 ; wildcard EIGRP : 0.0.0.3.

### Serveurs et passerelle TFTP

| Équipement | Adresse | Passerelle |
|---|---|---|
| Serveur externe | 209.161.47.2/24 | 209.161.47.1 (FAI Gi0/1) |
| Serveur TFTP | 192.168.100.1/24 | 192.168.100.254 |
| Lomme Gi0/1 (après HSRP) | 192.168.100.253/24 | — |
| Lomme_Secours Gi0/0 | 192.168.100.252/24 | Route par défaut via 192.168.100.253 |
| Passerelle virtuelle HSRP | 192.168.100.254 | Adresse partagée |

## 3. Roubaix — VLAN et switches multicouches

### Organisation du réseau

À Roubaix, j'ai séparé les postes en deux domaines indépendants. Un VLAN permet de créer plusieurs réseaux logiques sur les mêmes équipements physiques. Les switches multicouches (L3) font ensuite le lien entre ces réseaux : ils assurent à la fois la commutation et le routage.

| Domaine | VLAN | VTP | Équipements |
|---|---|---|---|
| A | 40, 50, 60 | red.a.fr | L3_A et deux 2960 |
| B | 70, 80, 90 | red.b.fr | L3_B et deux 2960 |

```mermaid
flowchart LR
    A1["S1 A<br/>VTP server"] ---|"trunk"| A["L3_A"]
    A2["S2 A<br/>VTP client"] ---|"trunk"| A
    A ---|"Fa0/1 routé · 10.59.5.0/30"| B["L3_B"]
    B1["S1 B<br/>VTP server"] ---|"trunk"| B
    B2["S2 B<br/>VTP client"] ---|"trunk"| B
    B ---|"Fa0/2 routé · 192.168.0.0/24"| R["Routeur Roubaix"]
```

### VTP : éviter de recréer les VLAN partout

VTP propage la base des VLAN entre les switches d'un même domaine. Il ne configure pas automatiquement les ports utilisateurs ou les passerelles.

Exemple : serveur VTP du domaine A (remplacer le mot de passe par celui du TP).

```cisco
vtp domain red.a.fr
vtp mode server
vtp password <MOT_DE_PASSE_VTP>
vlan 40
vlan 50
vlan 60
```

Sur L3_A et S2 A : même domaine et même mot de passe, avec `vtp mode client`. Le domaine B reprend le principe avec `red.b.fr` et les VLAN 70, 80, 90. Avant de raccorder un switch VTP déjà utilisé, contrôler sa version et sa révision.

### Ports access et trunks

Un port access accueille un poste appartenant à un seul VLAN. Un trunk transporte plusieurs VLAN entre équipements. Les trois ports utilisateurs de chaque switch sont associés à leurs VLAN respectifs ; vérifier les numéros exacts de ports sur la maquette avant toute reproduction.

```cisco
! Exemple : port d'un poste du VLAN 40
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 40
```

Les L3 utilisent Gi0/1 et Gi0/2 pour les trunks vers les switches d'accès ; S1 utilise son Gi0/1, S2 son Gi0/2. Les uplinks L2 ont été corrigés pour transporter également le VLAN de management.

```cisco
! Exemple sur le 2960 S1 du domaine A
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,40,50,60
```

Sur le domaine B : VLAN autorisés 1,70,80,90. Le VLAN natif est 1. Sur les 3560, l'encapsulation `switchport trunk encapsulation dot1q` peut être nécessaire avant le mode trunk.

### Routage inter-VLAN avec les SVI

Une SVI (Switch Virtual Interface) est une interface logique associée à un VLAN. Son IP sert de passerelle aux postes.

```cisco
! Exemple sur L3_A
ip routing
interface vlan 40
 ip address 192.168.40.254 255.255.255.0
 ip helper-address 10.59.1.1
 no shutdown
```

Même principe pour les VLAN 50 et 60 sur L3_A, puis 70, 80 et 90 sur L3_B. Le relais DHCP est détaillé en section 7.

### Interconnexion des switches L3

La liaison Fa0/1 entre les switches n'est pas un trunk : c'est une liaison routée. Les domaines VTP restent séparés.

```cisco
! L3_A
interface FastEthernet0/1
 no switchport
 ip address 10.59.5.1 255.255.255.252
 no shutdown
```

L3_B utilise 10.59.5.2 sur Fa0/1 et 192.168.0.1/24 sur Fa0/2 vers Roubaix. Le routeur Roubaix possède 192.168.0.254/24 sur Gi0/0. EIGRP échange les routes entre ces trois équipements et le WAN (section 6).

### Management

Exemple sur S1 du domaine A :

```cisco
interface vlan 1
 ip address 3.3.3.2 255.255.255.0
 no shutdown
exit
ip default-gateway 3.3.3.254
```

Un switch L2 ne route pas entre réseaux : il utilise sa passerelle pour envoyer ses propres communications hors de son sous-réseau. Les L3 disposent de SVI VLAN 1 et d'annonces EIGRP pour leurs réseaux de management.

**Vérifications :** `show vlan brief`, `show vtp status`, `show interfaces trunk`, `show ip interface brief`, `show ip route`. Connectivité locale, routage et accès TFTP déclarés fonctionnels après les corrections de trunks.

## 4. Dunkerque — VLAN et EtherChannel

### Une topologie en triangle

Trois switches 2960 relient neuf postes, répartis en trois VLAN. Chaque switch accueille un poste par VLAN. Pour relier les switches, trois liens physiques sont regroupés par paire de switches grâce à EtherChannel, avec le protocole LACP en mode active.

```mermaid
flowchart TD
    R["Routeur Dunkerque"] ---|"Trunk Gi0/0 vers Gi0/1"| S1["S1 · VTP serveur"]
    S1 ---|"Po1 · 3 liens"| S2["S2 · VTP client"]
    S2 ---|"Po2 · 3 liens"| S3["S3 · VTP client"]
    S3 ---|"Po3 · 3 liens"| S1
```

Domaine VTP : `red.fr`. S1 est serveur ; S2 et S3 sont clients. Les VLAN 10, 20 et 30 sont créés sur S1. Les ports Fa0/22, Fa0/23 et Fa0/24 sur les trois switches correspondent respectivement aux VLAN 10, 20 et 30.

### EtherChannel / LACP

EtherChannel regroupe plusieurs câbles en une seule liaison logique. LACP négocie cette agrégation entre les switches. Cela apporte de la capacité répartie entre plusieurs flux et permet de conserver la liaison logique si un membre tombe. Le Spanning Tree reste nécessaire dans le triangle pour prévenir les boucles entre les liaisons logiques.

| Liaison | Ports aux deux extrémités | Port-channel |
|---|---|---|
| S1 ↔ S2 | Fa0/2 à Fa0/4 | Po1 |
| S2 ↔ S3 | Fa0/5 à Fa0/7 | Po2 |
| S1 ↔ S3 | Fa0/8 à Fa0/10 | Po3 |

Exemple du premier groupe, à appliquer sur S1 et S2 :

```cisco
interface range FastEthernet0/2 - 4
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 channel-group 1 mode active
 no shutdown
exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
```

Pour Po2 et Po3, adapter le groupe et la plage de ports selon le tableau. La liste de VLAN autorisés est identique sur les interfaces physiques et les interfaces logiques.

La commande `show etherchannel summary` a confirmé les groupes en état **SU** (Layer 2, utilisés) avec des ports membres **P** (agrégés). `show spanning-tree` permet de vérifier les chemins bloqués par STP pour éviter les boucles ; je ne considère pas le basculement STP sous panne comme testé exhaustivement.

### Router-on-a-Stick

Dunkerque utilise un routeur externe pour faire communiquer les VLAN. Un seul câble physique transporte plusieurs réseaux grâce à des sous-interfaces 802.1Q, une par VLAN.

Sur S1 :

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
```

Sur le routeur :

```cisco
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.1
 encapsulation dot1Q 1 native
 ip address 1.1.1.254 255.255.255.0
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.254 255.255.255.0
 ip helper-address 10.59.1.1
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.254 255.255.255.0
 ip helper-address 10.59.1.1
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.254 255.255.255.0
 ip helper-address 10.59.1.1
```

Les trois switches disposent d'une SVI sur le VLAN 1 et de la passerelle 1.1.1.254. Les pings locaux et l'accès distant ont été validés après la réactivation des liaisons et l'autorisation du VLAN 1.

## 5. Marcq et Villeneuve — réseaux locaux et routage statique

Ces deux sites utilisent des réseaux locaux séparés, chacun connecté à une interface physique du routeur. Contrairement à Dunkerque, aucun trunk Router-on-a-Stick n'a été nécessaire dans la maquette retenue.

| Routeur | Interface Gi0/0 | Interface Gi0/1 |
|---|---|---|
| Marcq | 192.168.150.254/24 | 192.168.151.254/24 |
| Villeneuve | 192.168.200.254/24 | 192.168.201.254/24 |

Les quatre interfaces sont activées et assurent aussi le relais du DHCP. La liaison série entre Marcq et Villeneuve utilise 10.59.4.0/30.

Le routage statique consiste à indiquer manuellement au routeur où envoyer un paquet pour un réseau qu'il ne connaît pas directement.

Sur Marcq :

```cisco
ip route 192.168.200.0 255.255.255.0 10.59.4.2
ip route 192.168.201.0 255.255.255.0 10.59.4.2
```

Sur Villeneuve :

```cisco
ip route 192.168.150.0 255.255.255.0 10.59.4.1
ip route 192.168.151.0 255.255.255.0 10.59.4.1
ip route 0.0.0.0 0.0.0.0 10.59.4.1
```

La route par défaut de Villeneuve lui permet de joindre les autres sites via Marcq. En retour, Marcq redistribue les routes statiques de Villeneuve dans EIGRP (voir section suivante).

Le tracert depuis un poste du réseau 200 vers le TFTP a confirmé le passage par 192.168.200.254, 10.59.4.1, 10.59.1.1 puis 192.168.100.1 avant le changement HSRP. Les accès entre sites ont été confirmés.

## 6. Interconnexion WAN et EIGRP

### Pourquoi du routage dynamique ?

Avec plusieurs routeurs, maintenir manuellement toutes les routes devient difficile. EIGRP permet aux équipements de partager leurs informations de routage. Dans ce TP, le numéro de système autonome (AS) est **100**.

Le WAN central forme un triangle Lomme–Roubaix–Dunkerque, avec Marcq rattaché à Lomme. Villeneuve et le FAI ne participent pas à EIGRP.

Les interfaces série sont configurées selon le plan d'adressage. Sur le côté DCE uniquement, un `clock rate 64000` a été configuré ; chaque liaison a été activée avec `no shutdown`. L'identification du DCE et du voisin est plus fiable que la lecture des étiquettes de la topologie.

### Réseaux annoncés

| Équipement | Réseaux annoncés dans EIGRP 100 |
|---|---|
| L3_A | 10.59.5.0/30, 3.3.3.0/24, VLAN 40/50/60 |
| L3_B | 10.59.5.0/30, 192.168.0.0/24, 2.2.2.0/24, VLAN 70/80/90 |
| Roubaix | 10.59.0.0/30, 10.59.3.0/30, 192.168.0.0/24 |
| Dunkerque | 10.59.2.0/30, 10.59.3.0/30, 1.1.1.0/24, VLAN 10/20/30 |
| Lomme | 10.59.0.0/30, 10.59.1.0/30, 10.59.2.0/30, 192.168.100.0/24 |
| Marcq | 10.59.1.0/30, 10.59.4.0/30, LAN 150/151 ; routes de Villeneuve redistribuées |

Exemple de configuration sur Lomme :

```cisco
router eigrp 100
 no auto-summary
 network 10.59.0.0 0.0.0.3
 network 10.59.1.0 0.0.0.3
 network 10.59.2.0 0.0.0.3
 network 192.168.100.0 0.0.0.255
 redistribute static metric 10000 100 255 1 1500
exit
ip route 0.0.0.0 0.0.0.0 10.59.9.1
```

La route par défaut pointe vers le FAI. Sa redistribution permet aux autres routeurs EIGRP de connaître la sortie vers le réseau externe.

Sur Marcq :

```cisco
router eigrp 100
 no auto-summary
 network 10.59.1.0 0.0.0.3
 network 10.59.4.0 0.0.0.3
 network 192.168.150.0 0.0.0.255
 network 192.168.151.0 0.0.0.255
 passive-interface Serial0/0/1
 redistribute static metric 10000 100 255 1 1500
```

L'interface passive annonce le réseau 10.59.4.0/30 sans chercher à établir de voisinage EIGRP avec Villeneuve. Les routes statiques de Villeneuve deviennent disponibles dans le WAN en tant que routes externes EIGRP.

Sur le FAI, une route statique a été ajoutée pour permettre l'accès à TFTP :

```cisco
ip route 192.168.100.0 255.255.255.0 10.59.9.2
```

### Vérifications

```cisco
show ip interface brief
show cdp neighbors
show ip eigrp neighbors
show ip route
```

Les captures ont confirmé notamment les voisins attendus entre Lomme, Marcq, Roubaix et Dunkerque et les routes vers les VLAN distants. Dans la table de routage : C signifie connecté, L local, S statique, D EIGRP interne et D EX EIGRP externe. Les réseaux 200 et 201 ont bien été vus en D EX sur Lomme.

## 7. DHCP centralisé

### Un seul serveur pour tous les sites

Au lieu de configurer manuellement chaque poste, j'ai centralisé l'attribution des adresses IP sur Lomme. Le DHCP fournit notamment l'adresse, le masque et la passerelle du poste.

Le problème : une requête DHCP initiale est un broadcast et ne traverse pas naturellement les routeurs. Les passerelles de chaque LAN transmettent donc ces requêtes au serveur DHCP grâce à un relais.

```mermaid
flowchart LR
    P["PC sans adresse IP"] -->|"DHCP Discover"| G["Passerelle du VLAN<br/>ip helper-address"]
    G -->|"Relais vers 10.59.1.1"| L["Lomme<br/>13 pools DHCP"]
    L -->|"Réponse DHCP"| G
    G --> P
```

### Répartition des pools

| Réseaux | Plage d'attribution prévue | Adresses exclues |
|---|---|---|
| 192.168.10/20/30/40/50/60/70/80/90.0/24 | .50 à .200 | .1–.49 et .201–.254 |
| 192.168.150/151/200/201.0/24 | .50 à .149 | .1–.49 et .150–.254 |

Les exclusions réservent les adresses des équipements réseau et empêchent le DHCP de les distribuer aux clients. Dans chaque pool, la passerelle est l'adresse .254 du réseau. Les serveurs restent adressés statiquement.

Exemple sur Lomme :

```cisco
ip dhcp excluded-address 192.168.40.1 192.168.40.49
ip dhcp excluded-address 192.168.40.201 192.168.40.254
ip dhcp pool vlan40
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.254
```

Pour les 13 réseaux, adapter le réseau, le nom du pool, la passerelle et les exclusions. Exemple de relais :

```cisco
! Sur L3_A
interface vlan 40
 ip helper-address 10.59.1.1
```

Le relais est présent sur les six SVI utilisateurs de Roubaix, les trois sous-interfaces utilisateurs de Dunkerque et les interfaces LAN de Marcq et Villeneuve. Les PC sont passés en mode DHCP.

### Résultats

```cisco
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

Les sorties de Lomme montrent **29 baux automatiques** répartis sur les 13 réseaux et aucun conflit affiché. Par exemple, un client du VLAN 40 a reçu 192.168.40.50/24, avec la passerelle 192.168.40.254. Les tests vers sa passerelle et vers le TFTP (avant application de l'ACL) ont réussi.

La capture des exclusions n'est pas un export de toutes les lignes de configuration ; les plages prévues sont à recouper avec `show running-config` pour une recette exhaustive.

## 8. Accès au réseau externe — NAT/PAT

Les adresses privées des postes ne sont pas directement routables sur un réseau externe. Le NAT permet de traduire ces adresses ; le PAT permet à plusieurs postes de partager l'adresse de sortie du routeur en distinguant leurs communications.

Le réseau externe est simulé dans Packet Tracer : il ne s'agit pas d'une connexion à Internet.

Sur Lomme, ACL standard 10 : elle identifie les réseaux utilisateurs concernés par la traduction. Elle n'est pas utilisée ici pour filtrer les paquets d'une interface.

```cisco
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 permit 192.168.20.0 0.0.0.255
access-list 10 permit 192.168.30.0 0.0.0.255
access-list 10 permit 192.168.40.0 0.0.0.255
access-list 10 permit 192.168.50.0 0.0.0.255
access-list 10 permit 192.168.60.0 0.0.0.255
access-list 10 permit 192.168.70.0 0.0.0.255
access-list 10 permit 192.168.80.0 0.0.0.255
access-list 10 permit 192.168.90.0 0.0.0.255
access-list 10 permit 192.168.150.0 0.0.0.255
access-list 10 permit 192.168.151.0 0.0.0.255
access-list 10 permit 192.168.200.0 0.0.0.255
access-list 10 permit 192.168.201.0 0.0.0.255
!
interface Serial0/0/0
 ip nat inside
exit
interface Serial0/0/1
 ip nat inside
exit
interface Serial0/1/0
 ip nat inside
exit
interface GigabitEthernet0/0
 ip nat outside
exit
ip nat inside source list 10 interface GigabitEthernet0/0 overload
```

L'interface Gi0/0 de Lomme utilise 10.59.9.2. C'est cette adresse qui est partagée pour atteindre le FAI, et non une véritable adresse publique Internet.

```cisco
show ip nat translations
show ip nat statistics
```

Une capture montre 12 translations ICMP dynamiques depuis 192.168.30.50, 192.168.40.50 et 192.168.200.50 vers le serveur externe 209.161.47.2. La colonne Inside global indique 10.59.9.2. La couverture des 13 réseaux est configurée ; la capture ne démontre pas à elle seule un test externe de chaque réseau.

## 9. Filtrage réseau — ACL

L'énoncé prévoit de bloquer les pings de Roubaix vers le TFTP. J'ai retenu une ACL étendue ciblant les six réseaux utilisateurs de Roubaix, afin de conserver l'accès au TFTP pour les équipements réseau et de ne pas bloquer les sauvegardes.

Une ACL standard filtre principalement la source. Une ACL étendue permet de préciser le protocole, la source et la destination. Ici, je ne bloque que les requêtes ICMP echo (ping).

Sur Lomme :

```cisco
ip access-list extended FILTRE_TFTP
 deny icmp 192.168.40.0 0.0.0.255 host 192.168.100.1 echo
 deny icmp 192.168.50.0 0.0.0.255 host 192.168.100.1 echo
 deny icmp 192.168.60.0 0.0.0.255 host 192.168.100.1 echo
 deny icmp 192.168.70.0 0.0.0.255 host 192.168.100.1 echo
 deny icmp 192.168.80.0 0.0.0.255 host 192.168.100.1 echo
 deny icmp 192.168.90.0 0.0.0.255 host 192.168.100.1 echo
 permit ip any any
exit
interface GigabitEthernet0/1
 ip access-group FILTRE_TFTP out
```

Le filtrage se fait à la sortie de Lomme vers TFTP. Quel que soit le chemin utilisé dans le WAN, le trafic passe par cette interface dans la topologie actuelle. Le `permit ip any any` est important : sans lui, le refus implicite en fin d'ACL bloquerait les autres flux.

| Flux | Comportement attendu |
|---|---|
| PC des VLAN 40 à 90 → ping TFTP | Refusé |
| Autres sites → ping TFTP | Autorisé |
| IP de management de Roubaix → ping TFTP | Autorisé |
| Sauvegardes TFTP (UDP) | Autorisées |
| PC de Roubaix → serveur externe | Autorisé |

Les tests de filtrage ont été confirmés pendant le TP. Une nouvelle recette ciblée après HSRP est recommandée. Si un chemin WAN de secours est ajouté ultérieurement, il faudra appliquer une politique équivalente sur celui-ci.

## 10. Administration à distance — SSH

SSH permet d'administrer les routeurs et switches depuis un poste distant. Contrairement à Telnet, il chiffre la session. J'ai privilégié SSH version 2 et une authentification locale, en respectant les identifiants imposés par l'énoncé sans les publier ici.

Exemple de configuration à reproduire sur les équipements (hostname unique configuré au préalable) :

```cisco
ip domain-name red.fr
username admin secret <MOT_DE_PASSE_SSH>
enable secret <MOT_DE_PASSE_PRIVILEGIE>
crypto key generate rsa
! Saisir 2048 bits si pris en charge
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exec-timeout 5 0
exit
```

Configurer également les lignes VTY 5 à 15 si présentes. Le domaine SSH est distinct de la configuration VTP : ces deux mécanismes n'ont pas la même fonction.

Depuis un PC : `ssh -l admin 192.168.100.253` (adresse physique de Lomme après HSRP), puis `enable` pour le mode privilégié. Les 19 équipements initiaux puis les deux nouveaux ont été configurés et les connexions ont été déclarées réussies. Une matrice exhaustive depuis chaque machine vers chaque équipement n'a pas été archivée.

Pour les switches L2, je me connecte à leur IP de management. Pour le routeur de secours, qui ne dispose que du réseau local TFTP, une route par défaut vers l'IP physique de Lomme permet l'administration à distance en fonctionnement normal :

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.100.253
```

## 11. Redondance de passerelle — HSRP

### Le problème de départ

Au départ, le TFTP était relié directement à Lomme, qui utilisait 192.168.100.254 comme passerelle. Si cette interface tombait, le serveur perdait sa passerelle.

Le HSRP (Hot Standby Router Protocol) permet à deux routeurs de partager une IP virtuelle. L'un est actif, l'autre attend de prendre le relais. Dans ce TP, la consigne du formateur était d'ajouter un routeur et un switch sans raccorder le secours à Roubaix.

### Topologie locale retenue

```mermaid
flowchart TD
    A["Lomme<br/>192.168.100.253<br/>Priorité 110"] ---|"Gi0/1 ↔ Gi0/1"| S["SW_TFTP<br/>192.168.100.251"]
    B["Lomme_Secours<br/>192.168.100.252<br/>Priorité 100"] ---|"Gi0/0 ↔ Fa0/1"| S
    S ---|"Gi0/2 ↔ Gi1 · Port Security"| T["TFTP · 192.168.100.1<br/>Passerelle virtuelle 192.168.100.254"]
```

Les trois ports sont dans le même VLAN (VLAN 1). Le switch est de niveau 2 ; l'IP virtuelle appartient aux routeurs HSRP, pas au switch.

### Configuration

Sur Lomme (l'ACL existante reste appliquée sur Gi0/1) :

```cisco
interface GigabitEthernet0/1
 ip address 192.168.100.253 255.255.255.0
 standby 1 ip 192.168.100.254
 standby 1 priority 110
 standby 1 preempt
 no shutdown
```

Sur Lomme_Secours :

```cisco
interface GigabitEthernet0/0
 ip address 192.168.100.252 255.255.255.0
 standby 1 ip 192.168.100.254
 standby 1 priority 100
 standby 1 preempt
 no shutdown
```

La priorité la plus élevée favorise Lomme ; `preempt` lui permet de reprendre le rôle actif après son rétablissement. L'IP de passerelle du serveur reste inchangée. Le switch de management SW_TFTP utilise également 192.168.100.254 comme passerelle.

### Test de basculement

Commande de contrôle : `show standby brief`.

| Étape | Observation |
|---|---|
| Fonctionnement normal | Lomme Active, Lomme_Secours Standby |
| Shutdown de Gi0/1 sur Lomme | Lomme quitte l'état Active |
| Après convergence | Lomme_Secours devient Active |
| Depuis TFTP : ping 192.168.100.254 | 4 réponses sur 4, 0 % de perte après convergence |
| No shutdown sur Lomme, puis attente | Lomme redevient Active, secours Standby |

J'ai observé le cycle complet : élection, panne simulée, reprise et retour du routeur principal. Le ping réussi après convergence ne mesure pas la perte éventuelle pendant la transition.

> **Limite importante :** ce test valide la disponibilité de la passerelle virtuelle sur le LAN. Le secours n'a pas de liaison indépendante au WAN ; il ne peut pas garantir l'accès distant au TFTP lorsque Lomme tombe complètement en panne. DHCP, NAT et le switch TFTP restent aussi des points de défaillance. La redondance de bout en bout est une amélioration à concevoir, pas une fonctionnalité déjà démontrée.

## 12. Sécurisation d'un port — Port Security

L'objectif est d'autoriser uniquement le serveur TFTP sur son port physique. Le switch apprend son adresse MAC et peut bloquer un autre équipement qui tenterait d'utiliser ce même port.

Ce mécanisme limite les adresses MAC autorisées ; il ne constitue pas une authentification forte, notamment face à une usurpation de MAC.

Sur SW_TFTP, le port Gi0/2 est celui du serveur (Gi0/1 est relié à Lomme).

```cisco
interface GigabitEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
exit
```

- Maximum 1 : une seule adresse MAC.
- Sticky : mémorisation de l'adresse MAC apprise.
- Shutdown : le port est désactivé si une violation est détectée.

Après avoir lancé un ping depuis le TFTP, son adresse MAC a été apprise. Les commandes de contrôle sont les suivantes :

```cisco
show port-security interface GigabitEthernet0/2
show port-security address
```

| Indicateur | Valeur observée |
|---|---|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Shutdown |
| Maximum MAC Addresses | 1 |
| Total / Sticky MAC Addresses | 1 / 1 |
| Type | SecureSticky |
| Security Violation Count | 0 |

La configuration et l'apprentissage ont été validés. **Le test avec un équipement non autorisé n'a pas été réalisé.** Pour le compléter, dans la simulation uniquement, débrancher le TFTP, connecter un PC de test, générer du trafic puis vérifier l'état Secure-shutdown. Rebrancher ensuite le serveur avant de réactiver le port avec shutdown / no shutdown. Sauvegarder la configuration sticky afin de conserver l'adresse apprise.

## 13. Sauvegardes TFTP

L'objectif est de centraliser les configurations des routeurs et switches sur un seul serveur. Cela permet de conserver une copie de leur configuration et facilite une éventuelle restauration.

Le service TFTP est accessible sur 192.168.100.1. Le protocole est simple mais non chiffré, sans authentification : il est adapté à ce laboratoire, pas à une stratégie de sauvegarde sécurisée en production.

Depuis le mode privilégié de chaque équipement :

```cisco
write memory
copy running-config tftp:
```

À la demande d'adresse du serveur, saisir `192.168.100.1`, puis un nom de fichier unique. Le nom doit distinguer les sites et les switches portant le même hostname. Le nom exact n'a pas besoin de correspondre à celui proposé dans la documentation.

Exemples de classement et inventaire (un fichier par équipement) :

| Site | Équipements à sauvegarder | Nombre |
|---|---|---:|
| WAN | Lomme, Lomme_Secours, Roubaix, Dunkerque, Marcq, Villeneuve, FAI | 7 |
| Roubaix A | L3_A, S1, S2 | 3 |
| Roubaix B | L3_B, S1, S2 | 3 |
| Dunkerque | S1, S2, S3 | 3 |
| Marcq | Switch LAN 150, switch LAN 151 | 2 |
| Villeneuve | Switch LAN 200, switch LAN 201 | 2 |
| TFTP | SW_TFTP | 1 |
| **Total** | | **21** |

La sauvegarde des 21 équipements a été déclarée terminée. Une capture de la liste des fichiers du serveur montre notamment RT_VILLENEUVE.cfg, SW1_DUNKERQUE, SW1_MARCQ, SW1_VILLENEUVE, SW2_DUNKERQUE, SW2_MARCQ, SW2_VILLENEUVE, SW3_DUNKERQUE, les six fichiers des switches de Roubaix (dont un nom avec une coquille) et SW_TFTP. La capture est partielle ; elle ne permet pas de vérifier individuellement les 21 fichiers.

Dans Packet Tracer : serveur → Services → TFTP, vérifier la liste complète. La restauration d'un fichier n'a pas été testée. Les configurations exportées peuvent contenir des informations sensibles ; ne pas publier les fichiers bruts ou la maquette complète sans contrôle préalable.

## 14. Tests et validation

Cette synthèse distingue les résultats constatés pendant le projet des vérifications qui restent à documenter. Une réussite ponctuelle ne démontre pas une recette exhaustive sur toutes les machines.

| Test | Résultat / état | Preuve ou méthode |
|---|---|---|
| VLAN et trunks | Validé fonctionnellement | show vlan brief, show interfaces trunk |
| VTP Roubaix et Dunkerque | Configuré / fonctionnel | show vtp status |
| Routage inter-VLAN Roubaix et Dunkerque | Validé | Pings entre VLAN, routes connectées |
| EtherChannel | Validé | Po1/Po2/Po3 en SU, membres P |
| Routage statique Villeneuve ↔ Marcq | Validé | Tables et tracert vers TFTP |
| Voisinage EIGRP | Validé | show ip eigrp neighbors |
| Redistribution statique | Validé | Routes 200/201 en D EX |
| Connectivité TFTP des équipements | Confirmée | Pings puis sauvegardes |
| DHCP | Validé | 29 baux, aucun conflit affiché |
| NAT/PAT | Validé sur les sources observées | 12 translations ICMP |
| ACL ICMP Roubaix | Test déclaré réussi | Pings autorisés/refusés et show access-lists |
| SSH | Connexions déclarées réussies | Administration sur les 21 équipements ; matrice complète non archivée |
| HSRP | Basculement local validé | show standby brief, ping de l'IP virtuelle, preempt |
| TFTP distant pendant panne totale de Lomme | Non garanti par cette topologie | Pas de WAN sur le secours |
| Port Security | Configuration et MAC sticky validées | État Secure-up, une MAC |
| Violation Port Security | Non testé | Test négatif à compléter |
| Sauvegardes TFTP | Déclarées terminées | Liste serveur partielle disponible |
| Restauration TFTP | Non testée | À intégrer à une prochaine recette |
| Contrôle complet après modifications finales | À consolider | Rejouer les tests des services et du filtrage |

Les captures les plus utiles pour le rendu sont les tables de routage, la table des baux DHCP, les traductions NAT, les règles ACL, les états HSRP avant/pendant/après la panne, les sorties Port Security et la liste TFTP.

## 15. Les problèmes rencontrés et leur résolution

Ce projet n'a pas fonctionné du premier coup. J'ai appris à partir d'un symptôme et à vérifier progressivement les couches du réseau plutôt que de modifier des commandes au hasard.

| Problème rencontré | Ce que j'ai vérifié / corrigé | Ce que je retiens |
|---|---|---|
| Pings impossibles entre VLAN | Passerelles, ports access, SVI, ip routing sur les L3 | Créer un VLAN ne suffit pas pour router |
| Message DTP de domaine différent | Domaine VTP et mode trunk des deux côtés | Vérifier les paramètres des voisins avant de forcer une liaison |
| Voisinage EIGRP absent malgré un ping | AS, réseaux annoncés, interfaces et transit routé | Un ping ne prouve pas qu'un protocole dynamique échange ses routes |
| Port-channel suspendu ou down | LACP des deux côtés, bonne plage de ports ; activation des membres désactivés | Tous les membres doivent avoir une configuration cohérente |
| VLAN 1 en up/down | VLAN 1 absent des trunks ; autorisation sur les membres physiques et les trunks, réactivation de la SVI | Une SVI a besoin d'un VLAN actif et d'un port L2 opérationnel |
| Liaisons WAN de Roubaix incohérentes | show cdp neighbors, vérification des câbles et correction des IP série | Le voisin réel est plus fiable qu'une étiquette mal lue |
| Configurations perdues après ajout de modules | Reconfiguration puis write memory | Sauvegarder avant de couper l'alimentation dans Packet Tracer |
| TFTP inaccessible depuis certains sites | Interface du serveur, routes aller et retour ; routes statiques redistribuées à Marcq | Un échange réseau nécessite un chemin retour |
| FAI incapable de ping TFTP | Route statique vers 192.168.100.0/24 via Lomme | Le routeur FAI ne participe pas à EIGRP |
| Switchs L2 de Roubaix injoignables | Passerelles correctes mais VLAN 1 exclu des trunks ; ajout du VLAN 1 et réactivation de la SVI | Le VLAN natif n'est pas nécessairement autorisé sur le trunk |
| HSRP en Listen au début | Attente de la convergence puis vérification des deux voisins | L'état intermédiaire n'indique pas forcément une panne |

### Ma méthode de dépannage

1. Vérifier les câbles, les interfaces et l'état up/up.
2. Vérifier les VLAN, les ports access et les trunks : la couche 2.
3. Vérifier l'IP, le masque, la passerelle.
4. Ping de la passerelle, du prochain routeur, puis de la destination.
5. Contrôler les routes dans les deux sens et les voisins EIGRP.
6. Si le réseau est joignable, contrôler le service (DHCP, NAT, ACL, SSH ou TFTP).

Cette méthode m'a permis d'isoler les incidents au lieu de recommencer toute la configuration.

## 16. Améliorations proposées

Les propositions suivantes sont distinctes de la maquette réalisée. Elles répondent aux limites identifiées pendant le TP et constituent des pistes de conception pour un environnement réel.

| Priorité | Proposition | Intérêt |
|---|---|---|
| Haute | Ajouter une liaison WAN indépendante au routeur HSRP de secours, avec routage, suivi de lien et ACL équivalente | Maintenir l'accès distant au TFTP lors d'une panne de Lomme |
| Haute | Prévoir une architecture redondante pour DHCP, sortie externe/NAT et réseau d'accès au TFTP | Réduire les points uniques de défaillance résiduels |
| Haute | Remplacer TFTP par un système de sauvegarde authentifié et chiffré (SCP/SFTP), avec tests de restauration | Protéger les configurations et garantir leur récupération |
| Haute | Utiliser un VLAN de management privé dédié et limiter SSH à des postes d'administration | Réduire la surface d'exposition ; supprimer les plages publiques utilisées pour le TP |
| Moyenne | Comptes nominatifs, secrets robustes, AAA centralisé et journalisation | Mieux contrôler et tracer l'administration |
| Moyenne | Renforcer la protection L2 : ports inutilisés désactivés, BPDU Guard sur ports d'accès adaptés, DHCP Snooping selon compatibilité | Limiter les équipements non autorisés et les perturbations réseau |
| Moyenne | Revoir la gestion VTP (VTPv3 ou VLAN administrés localement), limiter les VLAN autorisés et séparer le VLAN natif du management | Réduire les erreurs de propagation et la portée des incidents |
| Moyenne | Revoir les règles de filtrage selon le moindre privilège | L'ACL actuelle bloque un ping, mais n'isole pas tous les services sensibles |
| Moyenne | Superviser les équipements (Syslog, SNMPv3, NTP) | Détecter plus rapidement les pannes et conserver des traces cohérentes |
| À planifier | Formaliser le plan VLAN de Marcq/Villeneuve si l'on souhaite réellement mutualiser plusieurs VLAN sur leurs liens | Clarifier l'écart entre le texte et la topologie fournie ; ne pas présenter cette évolution comme appliquée |

Le HSRP ne protège pas tous les services de Lomme et le Port Security ne remplace pas un contrôle d'accès fort. L'objectif de ces améliorations serait de dépasser une infrastructure fonctionnelle pour obtenir une infrastructure réellement résiliente et mieux sécurisée.

## 17. Mémo des commandes

| Commande IOS | À quoi elle sert |
|---|---|
| show ip interface brief | Vérifier les IP et l'état des interfaces |
| show interfaces status | État des ports du switch |
| show cdp neighbors | Identifier les voisins Cisco et les ports |
| show vlan brief | Voir les VLAN et leurs ports access |
| show vtp status | Vérifier le domaine et le mode VTP |
| show interfaces trunk | Vérifier les VLAN transportés |
| show etherchannel summary | Vérifier les agrégations et membres |
| show spanning-tree | Vérifier la topologie L2 et les ports STP |
| show ip eigrp neighbors | Vérifier les voisins EIGRP |
| show ip route | Lire les chemins vers les réseaux |
| show ip dhcp pool | Voir les pools DHCP |
| show ip dhcp binding | Voir les baux attribués |
| show ip dhcp conflict | Vérifier les conflits DHCP |
| show ip nat translations | Voir les traductions NAT/PAT |
| show ip nat statistics | Vérifier les interfaces et compteurs NAT |
| show access-lists | Vérifier les ACL et compteurs |
| show ip interface GigabitEthernet0/1 | Vérifier l'ACL appliquée à l'interface |
| show ip ssh | Vérifier l'activation/version SSH |
| show standby brief | Vérifier l'état HSRP |
| show port-security interface GigabitEthernet0/2 | Vérifier la sécurité du port TFTP |
| show port-security address | Voir les MAC sécurisées |
| ping / traceroute | Tester la connectivité et le chemin |
| show running-config | Inspecter la configuration active |
| write memory | Enregistrer la configuration localement |
| copy running-config tftp: | Sauvegarder la configuration sur le serveur |

Depuis le mode configuration, préfixer les commandes de vérification par `do` lorsque nécessaire. Depuis un PC Packet Tracer, utiliser `ipconfig`, `ping`, `tracert` et `ssh -l admin IP`.

## 18. Bilan personnel

En commençant ce projet, certaines notions comme le routage dynamique, les relais DHCP ou la configuration des trunks restaient difficiles pour moi à relier concrètement. Le fait de travailler sur une infrastructure qui rassemble plusieurs sites m'a permis de comprendre comment ces notions s'articulent.

J'ai notamment retenu qu'une adresse IP correcte ne garantit pas la communication, qu'un chemin aller ne suffit pas sans chemin retour, et que la disponibilité d'une passerelle ne signifie pas automatiquement que toute une infrastructure est redondante.

Le dépannage m'a appris à prendre le temps de comprendre les sorties des commandes, à vérifier les voisins, à lire les tables de routage et à tester progressivement les services. J'ai aussi compris l'importance de sauvegarder régulièrement les configurations.

Cette maquette est une étape concrète dans mon apprentissage de l'administration d'infrastructures sécurisées. Elle me permet de faire le lien entre la mise en place d'un réseau, son exploitation, sa disponibilité et sa sécurité, tout en gardant un regard critique sur les choix réalisés et les points à améliorer.

---

*Projet pédagogique réalisé dans Cisco Packet Tracer dans le cadre du Bachelor AIS — décembre 2026.*
