# Projet réseau Cisco Packet Tracer — Fiche de route

**Auteur :** Inès  
**Formation :** Bachelor Administrateur d'infrastructures sécurisées (AIS)  
**Version :** 0.3 — 22 décembre 2026  
**État :** Parties 1 et 2 : connectivité locale validée ; WAN et services à venir.

Cette documentation retrace la construction d'une infrastructure réseau segmentée en VLAN, l'interconnexion de deux commutateurs multicouches et la mise en place du routage dynamique EIGRP. Elle sert de support de révision, de guide de reproduction et de journal de dépannage.

> Cette version repose sur les captures Packet Tracer, les commandes échangées et les tests déclarés réussis. Les configurations intégrales des équipements n'ont pas encore été exportées. Les exemples signalés « à vérifier » doivent être comparés au fichier Packet Tracer avant d'être présentés comme des configurations réellement appliquées.

## Sommaire

1. [Architecture et périmètre](#1-architecture-et-périmètre)
2. [Plan d'adressage](#2-plan-dadressage)
3. [VTP et création des VLAN](#3-vtp-et-création-des-vlan)
4. [Ports access et trunks](#4-ports-access-et-trunks)
5. [SVI et routage inter-VLAN](#5-svi-et-routage-inter-vlan)
6. [Interconnexion des L3](#6-interconnexion-des-l3)
7. [Routage dynamique EIGRP](#7-routage-dynamique-eigrp)
8. [VLAN de management](#8-vlan-de-management)
9. [Recette et sauvegarde](#9-recette-et-sauvegarde)
10. [Troubleshooting](#10-troubleshooting)
11. [Mémo des commandes](#11-mémo-des-commandes)
12. [Suite du projet](#12-suite-du-projet)
13. [Partie 2 — Configuration détaillée du LAN de Dunkerque](#13-partie-2--configuration-détaillée-du-lan-de-dunkerque)

## 1. Architecture et périmètre

Les sections 1 à 11 documentent uniquement la **partie 1 (zone inférieure gauche, côté Roubaix)**. Le projet global s’étend aux sites de Dunkerque, Marcq-en-Barœul, Villeneuve-d’Ascq et Lomme ainsi qu’à un FAI. Le plan global figure en section 12, la configuration détaillée de Dunkerque en section 13.

- 2 switches multicouches Cisco Catalyst 3560.
- 4 switches d'accès Cisco Catalyst 2960.
- 12 postes clients (PC12 à PC23).
- 6 VLAN utilisateurs (40, 50, 60, 70, 80, 90).
- 2 domaines VTP indépendants : `red.a.fr` et `red.b.fr`.
- VLAN natif 1 ; management prévu sur le VLAN 1, avec un sous-réseau distinct de chaque côté.
- Liaison routée entre les L3 : `10.59.5.0/30`.
- EIGRP : AS 100.

### Schéma logique

```mermaid
flowchart TD
    A["L3_A · 3560<br/>10.59.5.1/30"]
    B["L3_B · 3560<br/>10.59.5.2/30"]
    A <-->|"Fa0/1 ↔ Fa0/1 · EIGRP 100"| B
    A ---|"Gi0/1 · trunk"| A1["L2_A1 · 2960<br/>3.3.3.2"]
    A ---|"Gi0/2 · trunk"| A2["L2_A2 · 2960<br/>3.3.3.3"]
    B ---|"Gi0/1 · trunk"| B1["L2_B1 · 2960<br/>2.2.2.4"]
    B ---|"Gi0/2 · trunk"| B2["L2_B2 · 2960<br/>2.2.2.1"]
    A1 --- P1["PC12 / PC13 / PC14<br/>VLAN 40 / 50 / 60"]
    A2 --- P2["PC15 / PC16 / PC17<br/>VLAN 40 / 50 / 60"]
    B1 --- P3["PC18 / PC19 / PC20<br/>VLAN 70 / 80 / 90"]
    B2 --- P4["PC21 / PC22 / PC23<br/>VLAN 70 / 80 / 90"]
```

Les identifiants L2_A1, L2_A2, L2_B1 et L2_B2 sont des alias documentaires ; les hostnames réels restent à relever. La topologie finale présente les liens d'accès en état opérationnel. La liaison inter-L3 est **routée**, pas un trunk : les domaines VTP et le VLAN 1 des deux côtés restent séparés au niveau 2.

### Niveau de preuve

| Élément | État |
|---|---|
| VLAN 40/50/60, SVI et trunks de L3_A | Observés dans les sorties CLI |
| VLAN 70/80/90 et configuration EIGRP AS 100 | Observés dans les captures et validés fonctionnellement |
| Transit 10.59.5.0/30 | Réseau définitif confirmé ; ping de transit réussi après correction |
| Voisinage EIGRP et routes distantes | Tests déclarés réussis |
| Communications entre postes | Réussite globale déclarée ; matrice exhaustive à archiver |
| Domaines, modes VTP, IP de management | Indiqués sur le schéma ; état CLI final à archiver |
| Masques des réseaux de management, annonces EIGRP de management | /24 proposé ; à confirmer dans la configuration finale |
| Affectation précise des ports access, noms des équipements | À vérifier avec les configurations réelles |

## 2. Plan d'adressage

### VLAN utilisateurs

| Domaine | VLAN | Réseau | Passerelle SVI | Masque |
|---|---:|---|---|---|
| A | 40 | 192.168.40.0/24 | 192.168.40.254 | 255.255.255.0 |
| A | 50 | 192.168.50.0/24 | 192.168.50.254 | 255.255.255.0 |
| A | 60 | 192.168.60.0/24 | 192.168.60.254 | 255.255.255.0 |
| B | 70 | 192.168.70.0/24 | 192.168.70.254 | 255.255.255.0 |
| B | 80 | 192.168.80.0/24 | 192.168.80.254 | 255.255.255.0 |
| B | 90 | 192.168.90.0/24 | 192.168.90.254 | 255.255.255.0 |

Les SVI du domaine A ont été observées dans la CLI. Les passerelles du domaine B suivent le plan utilisé pendant le dépannage ; confirmer leur valeur finale sur L3_B.

### Postes clients

Le VLAN de chaque poste est visible sur la topologie. Les adresses suivent la convention .1/.2 du TP ; PC12 a été vérifié avec `ipconfig`. Les autres IP individuelles sont à contrôler sur les postes.

| Poste | VLAN | IPv4 | Passerelle |
|---|---:|---|---|
| PC12 | 40 | 192.168.40.1 | 192.168.40.254 |
| PC13 | 50 | 192.168.50.1 | 192.168.50.254 |
| PC14 | 60 | 192.168.60.1 | 192.168.60.254 |
| PC15 | 40 | 192.168.40.2 | 192.168.40.254 |
| PC16 | 50 | 192.168.50.2 | 192.168.50.254 |
| PC17 | 60 | 192.168.60.2 | 192.168.60.254 |
| PC18 | 70 | 192.168.70.1 | 192.168.70.254 |
| PC19 | 80 | 192.168.80.1 | 192.168.80.254 |
| PC20 | 90 | 192.168.90.1 | 192.168.90.254 |
| PC21 | 70 | 192.168.70.2 | 192.168.70.254 |
| PC22 | 80 | 192.168.80.2 | 192.168.80.254 |
| PC23 | 90 | 192.168.90.2 | 192.168.90.254 |

Sur chaque PC : **Desktop → IP Configuration → Static**. Masque : `255.255.255.0`. La passerelle est indispensable pour joindre les réseaux distants ; le DNS n'est pas nécessaire pour un ping vers une adresse IP.

### Réseau de transit

| Paramètre | Valeur |
|---|---|
| Réseau | 10.59.5.0/30 |
| L3_A Fa0/1 | 10.59.5.1 |
| L3_B Fa0/1 | 10.59.5.2 |
| Broadcast | 10.59.5.3 |
| Masque | 255.255.255.252 |
| Wildcard EIGRP | 0.0.0.3 |

### Réseaux de management

Les adresses et passerelles suivantes sont indiquées sur la topologie. Le masque /24 est une hypothèse utilisée pendant la configuration et doit être confirmé.

| Équipement | SVI | IPv4 | Passerelle |
|---|---|---|---|
| L2_A1 | VLAN 1 | 3.3.3.2 | 3.3.3.254 |
| L2_A2 | VLAN 1 | 3.3.3.3 | 3.3.3.254 |
| L3_A | VLAN 1 | 3.3.3.254 | Routage IP |
| L2_B1 | VLAN 1 | 2.2.2.4 | 2.2.2.254 |
| L2_B2 | VLAN 1 | 2.2.2.1 | 2.2.2.254 |
| L3_B | VLAN 1 | 2.2.2.254 | Routage IP |

Attention : les plages 2.2.2.0/24 et 3.3.3.0/24 ne sont pas des plages privées RFC 1918. Elles sont reprises ici uniquement comme adresses du laboratoire ; ne pas reproduire ce choix en production.

## 3. VTP et création des VLAN

**Objectif :** synchroniser les VLAN entre les switches d'un même domaine. VTP propage la base VLAN ; il ne configure pas les ports access, les trunks, les IP des SVI, ni le routage.

### Modes VTP indiqués sur le schéma

| Équipement | Domaine | Mode |
|---|---|---|
| L3_A | red.a.fr | Client |
| L2_A1 | red.a.fr | Server |
| L2_A2 | red.a.fr | Client (confirmé par le schéma global ; configuration CLI à vérifier) |
| L3_B | red.b.fr | Client |
| L2_B1 | red.b.fr | Server |
| L2_B2 | red.b.fr | Client |

Le mot de passe VTP du laboratoire est indiqué comme `red` sur la topologie. Ce n'est pas un secret à réutiliser hors du TP. La version VTP n'est pas confirmée ; garder une version compatible au sein d'un domaine.

### Domaine A

Sur L2_A1, serveur VTP (reconstitution à vérifier) :

```cisco
enable
configure terminal
vtp domain red.a.fr
vtp mode server
vtp password red
vlan 40
 name 40
exit
vlan 50
 name 50
exit
vlan 60
 name 60
exit
end
```

Sur L3_A, client :

```cisco
enable
configure terminal
vtp domain red.a.fr
vtp mode client
vtp password red
end
```

Sur L2_A2, client, conformément au schéma global (configuration effective à vérifier) :

```cisco
configure terminal
vtp domain red.a.fr
vtp password red
vtp mode client
end
```

### Domaine B

Sur L2_B1, serveur VTP :

```cisco
enable
configure terminal
vtp domain red.b.fr
vtp mode server
vtp password red
vlan 70
 name 70
exit
vlan 80
 name 80
exit
vlan 90
 name 90
exit
end
```

Sur L3_B et L2_B2, clients :

```cisco
enable
configure terminal
vtp domain red.b.fr
vtp mode client
vtp password red
end
```

Les blocs VTP sont une reconstruction du plan, non une extraction de la configuration réelle. En VTP client, la création des VLAN se fait sur le serveur approprié. Avant de relier un switch VTP déjà configuré, vérifier le domaine, la version et le numéro de révision pour éviter une propagation indésirable.

### Vérifications

```cisco
show vtp status
show vlan brief
show interfaces trunk
```

Attendu : VLAN 40, 50, 60 dans le domaine A et VLAN 70, 80, 90 dans le domaine B. Les trunks doivent exister pour propager les annonces.

## 4. Ports access et trunks

### 4.1 Trunks 802.1Q

Sur **les deux L3** (Gi0/1 et Gi0/2 ; encapsulation et mode vérifiés sur L3_A) :

```cisco
enable
configure terminal
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit
interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit
end
```

Sur **L2_A1 et L2_B1** (uplink Gi0/1) :

```cisco
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
end
```

Sur **L2_A2 et L2_B2** (uplink Gi0/2) :

```cisco
configure terminal
interface gigabitEthernet 0/2
 switchport mode trunk
end
```

Les ports Gigabit sont indiqués sur la topologie ; contrôler chaque câble dans Packet Tracer. Sur les 2960, 802.1Q est l'encapsulation prise en charge : ne pas ajouter `switchport trunk encapsulation dot1q` si la commande n'est pas disponible.

**VLAN natif :** VLAN 1 par défaut, observé sur L3_A. La commande explicite, si nécessaire, est `switchport trunk native vlan 1` sur les deux extrémités d'un même trunk. Le VLAN natif doit correspondre. La capture montre les VLAN autorisés 1–1005 et non une liste restreinte.

### 4.2 Ports utilisateurs

Reconstitution : les trois ports FastEthernet sont utilisés pour les postes. Le tableau suppose Fa0/1, Fa0/2 et Fa0/3 pour les VLAN dans l'ordre croissant. Les labels de câblage se chevauchent sur la capture ; **vérifier le port réel de chaque PC avant d'appliquer les commandes**.

Sur L2_A1 et L2_A2 :

```cisco
configure terminal
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 40
exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 50
exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 60
exit
end
```

Sur L2_B1 et L2_B2 :

```cisco
configure terminal
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 70
exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 80
exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 90
exit
end
```

### Vérifications

```cisco
show vlan brief
show interfaces trunk
show interfaces switchport
show interfaces status
show cdp neighbors
```

Attendu : chaque port utilisateur dans le bon VLAN ; les trunks en état trunking et les VLAN attendus en forwarding. Sur L3_A, les deux trunks transportaient les VLAN 1, 40, 50 et 60 actifs.

## 5. SVI et routage inter-VLAN

Une SVI (Switch Virtual Interface) représente un VLAN au niveau 3. Son IP sert de passerelle aux postes du VLAN. `ip routing` active le routage sur le 3560.

### L3_A

```cisco
enable
configure terminal
ip routing
interface vlan 40
 ip address 192.168.40.254 255.255.255.0
 no shutdown
exit
interface vlan 50
 ip address 192.168.50.254 255.255.255.0
 no shutdown
exit
interface vlan 60
 ip address 192.168.60.254 255.255.255.0
 no shutdown
exit
end
```

### L3_B

```cisco
enable
configure terminal
ip routing
interface vlan 70
 ip address 192.168.70.254 255.255.255.0
 no shutdown
exit
interface vlan 80
 ip address 192.168.80.254 255.255.255.0
 no shutdown
exit
interface vlan 90
 ip address 192.168.90.254 255.255.255.0
 no shutdown
exit
end
```

### Vérification avant interconnexion

```cisco
show ip interface brief
show vlan brief
show interfaces trunk
show ip route
show running-config
show running-config | include ip routing
```

Attendu : SVI en `up/up`, routes connectées (C) vers les VLAN locaux. Une SVI peut rester down si le VLAN n'existe pas ou si aucun port actif ne transporte ce VLAN.

Depuis PC12 :

```text
ipconfig
ping 192.168.40.2
ping 192.168.40.254
ping 192.168.50.254
ping 192.168.50.1
ping 192.168.50.2
ping 192.168.60.1
ping 192.168.60.2
```

Le routage local a été validé avant de relier les deux switches L3.

## 6. Interconnexion des L3

**Objectif :** créer une liaison routée entre les domaines A et B. Relier Fa0/1 à Fa0/1 (câble cuivre croisé ou connexion automatique de Packet Tracer). Le port Fa0/24 envisagé dans les premiers échanges n'est pas celui retenu.

### L3_A

```cisco
configure terminal
ip routing
interface fastEthernet 0/1
 no switchport
 ip address 10.59.5.1 255.255.255.252
 no shutdown
end
```

### L3_B

```cisco
configure terminal
ip routing
interface fastEthernet 0/1
 no switchport
 ip address 10.59.5.2 255.255.255.252
 no shutdown
end
```

`no switchport` transforme un port commuté en port routé. L'interface ne participe plus à la négociation d'un trunk DTP, ni à VTP sur ce lien.

### Vérifications

Sur L3_A :

```cisco
show ip interface brief
show ip route
ping 10.59.5.2
```

Sur L3_B :

```cisco
show ip interface brief
show ip route
ping 10.59.5.1
```

Attendu : Fa0/1 en up/up, réseau 10.59.5.0/30 directement connecté, ping bidirectionnel réussi. Ce ping ne valide pas encore le routage vers les VLAN distants.

## 7. Routage dynamique EIGRP

**Objectif :** apprendre automatiquement les sous-réseaux de l'autre domaine. Le protocole EIGRP est imposé dans le TP. AS 100 choisi lors de la configuration, identique sur les deux équipements.

### L3_A

```cisco
configure terminal
router eigrp 100
 no auto-summary
 network 10.59.5.0 0.0.0.3
 network 192.168.40.0 0.0.0.255
 network 192.168.50.0 0.0.0.255
 network 192.168.60.0 0.0.0.255
end
```

### L3_B

```cisco
configure terminal
router eigrp 100
 no auto-summary
 network 10.59.5.0 0.0.0.3
 network 192.168.70.0 0.0.0.255
 network 192.168.80.0 0.0.0.255
 network 192.168.90.0 0.0.0.255
end
```

| Commande | Fonction |
|---|---|
| `router eigrp 100` | Crée/active le processus EIGRP dans l'AS 100 |
| `no auto-summary` | Désactive le résumé automatique aux frontières classful |
| `network adresse wildcard` | Sélectionne les interfaces locales participant à EIGRP et permet d'annoncer leurs réseaux |
| `0.0.0.3` | Wildcard du /30 |
| `0.0.0.255` | Wildcard du /24 |

La wildcard est l'inverse du masque de sous-réseau (soustraction octet par octet à 255).

### Vérifications

```cisco
show ip protocols
show running-config | section router eigrp
show ip eigrp interfaces
show ip eigrp neighbors
show ip eigrp topology
show ip route
```

Depuis le mode configuration, préfixer les commandes EXEC avec `do` (ex. `do show ip protocols`) ou revenir en mode privilégié avec `end`.

- L3_A doit voir le voisin 10.59.5.2 sur Fa0/1.
- L3_B doit voir le voisin 10.59.5.1 sur Fa0/1.
- `show ip eigrp interfaces` doit indiquer Fa0/1 participant au processus 100.
- Les routes apprises via EIGRP interne portent la lettre D et une distance administrative de 90.

Exemple de sortie attendue sur L3_A (métriques non relevées) :

```text
D 192.168.70.0/24 [90/...] via 10.59.5.2
D 192.168.80.0/24 [90/...] via 10.59.5.2
D 192.168.90.0/24 [90/...] via 10.59.5.2
```

L3_B doit apprendre les réseaux 192.168.40.0/24, 192.168.50.0/24 et 192.168.60.0/24 via 10.59.5.1.

### Option de durcissement (non appliquée / à valider)

Une interface passive empêche l'émission des Hello EIGRP sur le lien concerné tout en permettant d'annoncer son réseau. Sur chaque L3, rendre passives les interfaces utilisateurs, mais conserver Fa0/1 active :

```cisco
configure terminal
router eigrp 100
 passive-interface default
 no passive-interface fastEthernet 0/1
end
```

Ne pas appliquer sans adapter la liste si la suite du projet prévoit d'autres voisins EIGRP. Vérifier de nouveau les voisins et les routes après modification.

### Alternative évoquée : routage statique (non retenu)

Ces commandes avaient été proposées avant la confirmation du protocole EIGRP. Elles sont conservées comme mémo, **ne pas les appliquer dans cette configuration EIGRP**. Les next-hops sont corrigés pour le réseau de transit définitif.

L3_A :

```cisco
ip route 192.168.70.0 255.255.255.0 10.59.5.2
ip route 192.168.80.0 255.255.255.0 10.59.5.2
ip route 192.168.90.0 255.255.255.0 10.59.5.2
```

L3_B :

```cisco
ip route 192.168.40.0 255.255.255.0 10.59.5.1
ip route 192.168.50.0 255.255.255.0 10.59.5.1
ip route 192.168.60.0 255.255.255.0 10.59.5.1
```

Si des routes statiques ont été ajoutées par erreur, les identifier dans `show running-config` et les retirer individuellement avec `no ip route ...` avant la validation EIGRP. Les routes statiques ont normalement une distance administrative plus faible et peuvent masquer les routes apprises.

## 8. VLAN de management

Le VLAN natif transporte par défaut les trames non taguées sur un trunk 802.1Q. Le VLAN de management permet l'administration du commutateur via une SVI. Dans ce TP, les deux fonctions utilisent le VLAN 1 ; elles ne sont pas synonymes.

La topologie finale contient les IP de management. Les blocs suivants reprennent la solution proposée dans la conversation avec le masque /24 **à confirmer**.

### L2_A1

```cisco
configure terminal
interface vlan 1
 ip address 3.3.3.2 255.255.255.0
 no shutdown
exit
ip default-gateway 3.3.3.254
end
```

### L2_A2

```cisco
configure terminal
interface vlan 1
 ip address 3.3.3.3 255.255.255.0
 no shutdown
exit
ip default-gateway 3.3.3.254
end
```

### L2_B1

```cisco
configure terminal
interface vlan 1
 ip address 2.2.2.4 255.255.255.0
 no shutdown
exit
ip default-gateway 2.2.2.254
end
```

### L2_B2

```cisco
configure terminal
interface vlan 1
 ip address 2.2.2.1 255.255.255.0
 no shutdown
exit
ip default-gateway 2.2.2.254
end
```

### L3_A : passerelle de management

```cisco
configure terminal
interface vlan 1
 ip address 3.3.3.254 255.255.255.0
 no shutdown
exit
router eigrp 100
 network 3.3.3.0 0.0.0.255
end
```

### L3_B : passerelle de management

```cisco
configure terminal
interface vlan 1
 ip address 2.2.2.254 255.255.255.0
 no shutdown
exit
router eigrp 100
 network 2.2.2.0 0.0.0.255
end
```

Les annonces EIGRP de management sont nécessaires si l'énoncé exige la joignabilité entre domaines de ces réseaux. Vérifier leur présence réelle dans `show ip route` avant de conclure à leur fonctionnement.

### Vérifications

Sur chaque L2 :

```cisco
show ip interface brief
show running-config
show interfaces trunk
```

Depuis L2_A1 :

```cisco
ping 3.3.3.254
ping 3.3.3.3
ping 2.2.2.4
```

Depuis L2_B1 :

```cisco
ping 2.2.2.254
ping 2.2.2.1
ping 3.3.3.2
```

Sur chaque L3 : `show ip route` et `show ip interface brief`.

En production, préférer un VLAN de management dédié, des adresses privées, des ACL et un accès SSH sécurisé. Une IP de gestion seule ne signifie pas que SSH est configuré.

## 9. Recette et sauvegarde

| Test | Résultat / état |
|---|---|
| VLAN et trunks A | Vérifiés via CLI |
| PC d'un même VLAN | Réussite déclarée |
| Routage inter-VLAN local | Réussite déclarée après correction des passerelles |
| Ping transit .1 ↔ .2 | Réussite déclarée |
| Voisin EIGRP | Réussite déclarée |
| Routes EIGRP distantes | Réussite déclarée |
| Ping entre les deux domaines | Réussite déclarée |
| Ping management local et distant | À archiver séparément |
| Sauvegarde des six configurations | À vérifier |

### Matrice de tests à conserver dans GitHub

Depuis PC12 (VLAN 40) :

```text
ipconfig
ping 192.168.40.2
ping 192.168.40.254
ping 192.168.50.1
ping 192.168.60.1
ping 192.168.70.1
ping 192.168.80.1
ping 192.168.90.1
```

Depuis PC19 (VLAN 80), test de retour :

```text
ipconfig
ping 192.168.80.254
ping 192.168.80.2
ping 192.168.70.1
ping 192.168.90.1
ping 192.168.40.1
ping 192.168.50.1
ping 192.168.60.1
tracert 192.168.40.1
```

Le premier ping peut perdre un paquet pendant la résolution ARP ; répéter pour confirmer. Ces exemples couvrent les principaux chemins, pas les 132 couples orientés entre les 12 postes. Pour une recette exhaustive, chaque PC doit joindre chacun des 11 autres.

### Sauvegarde

Sur chaque switch :

```cisco
end
copy running-config startup-config
```

Si déjà en mode privilégié, exécuter directement la commande `copy`. Valider le nom de destination si demandé. Le mot de passe et la base VLAN peuvent aussi dépendre de fichiers ou paramètres propres au modèle ; conserver le fichier Packet Tracer complet avec Ctrl + S.

Pour l'archivage, copier `show running-config` de chacun des six équipements dans un fichier texte distinct (retirer tout vrai secret avant publication). Ajouter les captures de `show ip route`, `show ip eigrp neighbors` et des pings.

## 10. Troubleshooting

### Incident 1 — Ping inter-VLAN impossible

**Symptôme :** communication locale possible entre deux postes du même VLAN, mais impossible vers les autres VLAN.

**Diagnostic :** les VLAN existaient, les trunks fonctionnaient, les SVI étaient up/up, les réseaux étaient connectés et `ip routing` était activé.

La commande `ipconfig` sur PC12 a révélé :

```text
IPv4 Address    : 192.168.40.1
Subnet Mask     : 255.255.255.0
Default Gateway : 0.0.0.0
```

**Cause :** passerelle par défaut non renseignée.

**Correction :** renseigner 192.168.40.254 sur PC12 et la passerelle correspondante sur chacun des autres PC. Le routage inter-VLAN a ensuite fonctionné.

**Leçon :** commencer par vérifier les IP, masques et passerelles des postes avant de reconfigurer toute l'infrastructure.

### Incident 2 — DTP-5-DOMAINMISMATCH

**Symptôme :** message de négociation trunk impossible sur Fa0/1 à cause de domaines VTP différents.

**Cause :** la liaison inter-L3 était encore utilisée comme port de commutation et DTP tentait de négocier un trunk.

**Correction retenue :**

```cisco
configure terminal
interface fa0/1
 no switchport
end
```

Puis attribution des IP de transit (section 6). Ne pas fusionner les domaines VTP pour résoudre ce problème.

**À distinguer :** `switchport nonegotiate` désactive DTP sur un port commuté configuré dans un mode compatible ; `no switchport` crée un port routé. La première commande n'est pas nécessaire sur la liaison routée choisie.

### Incident 3 — Aucun voisin EIGRP malgré un ping de transit réussi

**Symptôme :** Fa0/1 up/up, ping entre L3 réussi, mais `show ip eigrp neighbors` vide et Fa0/1 absente de `show ip eigrp interfaces`.

**Cause :** les interfaces de transit avaient été configurées dans 10.59.50.0/30, alors que le processus EIGRP déclarait le réseau 10.59.5.0/30. Une autre variante erronée, 10.50.5.0/30, a également été évoquée.

**Réseau final confirmé par l'énoncé : 10.59.5.0/30.**

**Correction :** aligner l'adressage des deux ports et la déclaration EIGRP, puis reconstruire le processus EIGRP 100 avec les réseaux locaux.

En cas d'annonce incorrecte résiduelle, la supprimer en ciblant la ligne exacte réellement présente :

```cisco
configure terminal
router eigrp 100
 no network 10.59.50.0 0.0.0.3
 no network 10.50.5.0 0.0.0.3
 network 10.59.5.0 0.0.0.3
end
```

Ne pas supprimer le réseau correct 10.59.5.0/30. La remise à zéro du processus (commande de référence : `no router eigrp 100` en configuration globale) interrompt les routes apprises ; elle n'est utile qu'en laboratoire lorsque l'on veut reconstruire volontairement la configuration. Réappliquer ensuite la section 7 sur les deux L3. Ne pas confondre cette remise à zéro avec `no ip routing`, qui désactive le routage global.

**Résultat :** voisinage et routes EIGRP rétablis ; communications fonctionnelles.

### Arbre de diagnostic réutilisable

```mermaid
flowchart TD
    A["Ping impossible"] --> B["Vérifier ipconfig : IP / masque / passerelle"]
    B --> C{"Ping même VLAN et passerelle OK ?"}
    C -->|Non| D["Vérifier ports access, VLAN, trunks, SVI"]
    C -->|Oui| E{"Ping des deux L3 sur transit OK ?"}
    E -->|Non| F["Vérifier câbles, ports up/up, no switchport, IP et masque"]
    E -->|Oui| G{"Voisin EIGRP présent ?"}
    G -->|Non| H["Vérifier AS, network, wildcard, interface passive, paramètres EIGRP"]
    G -->|Oui| I{"Routes D vers réseaux distants ?"}
    I -->|Non| J["Vérifier annonces locales et état des SVI"]
    I -->|Oui| K["Vérifier passerelle du PC distant, routes de retour et filtrage"]
```

## 11. Mémo des commandes

| Commande | Usage |
|---|---|
| `enable` | Passer en mode privilégié |
| `configure terminal` / `conf t` | Entrer en configuration globale |
| `exit` / `end` | Remonter d'un mode / revenir au mode privilégié |
| `show running-config` / `show startup-config` | Configuration courante / sauvegardée |
| `show vlan brief` | VLAN et ports access |
| `show vtp status` | Domaine, mode, version, révision VTP |
| `show interfaces trunk` | État des trunks, VLAN natif, VLAN autorisés et actifs |
| `show interfaces switchport` | Mode administratif et opérationnel des ports L2 |
| `show interfaces status` | État des ports |
| `show cdp neighbors` | Voisins Cisco directement reliés |
| `show ip interface brief` | IP et statut des interfaces et SVI |
| `show ip route` | Table de routage (C : connecté, L : local si affiché, D : EIGRP, S : statique) |
| `show running-config \| include ip routing` | Vérifie l'activation du routage |
| `show running-config \| section router eigrp` | Extrait la configuration EIGRP |
| `show ip protocols` | Paramètres et réseaux du protocole |
| `show ip eigrp interfaces` | Interfaces participant à EIGRP |
| `show ip eigrp neighbors` | Adjacences EIGRP |
| `show ip eigrp topology` | Topologie EIGRP |
| `ping adresse_IP` | Test de connectivité ICMP |
| `ipconfig` | Vérification de l'IP, du masque et de la passerelle sur PC |
| `tracert adresse_IP` | Suivi du chemin depuis un PC (IOS : traceroute) |
| `copy running-config startup-config` | Sauvegarde de la configuration |

Les variantes abrégées des commandes vues dans le TP (par ex. `sh int trunk`, `sh ip proto`) sont équivalentes lorsqu'elles sont reconnues sans ambiguïté par IOS.

## 12. Suite du projet

Le schéma global a été fourni après la réalisation de la première partie. Le projet sera construit et validé par zones, dans l'ordre choisi : **bas gauche → droite → haut gauche → WAN**.

| Phase | Zone | État |
|---|---|---|
| 1 | LAN côté Roubaix (bas gauche) | Terminé selon les tests déclarés |
| 2 | LAN de Dunkerque (droite) | Terminé : connectivité locale validée |
| 3 | LAN de Villeneuve-d’Ascq et Marcq-en-Barœul (haut gauche) | Prochaine étape |
| 4 | Interconnexion WAN et services réseau | À faire |

### Partie 1 — Zone inférieure gauche : LAN côté Roubaix

- [x] VLAN 40, 50, 60, 70, 80 et 90 ; trunks et VTP (red.a.fr / red.b.fr).
- [x] Routage inter-VLAN sur les deux 3560.
- [x] Liaison 10.59.5.0/30 et routage EIGRP AS 100 entre les deux L3.
- [x] Adressage de management suivant le schéma.
- [ ] Exporter les six running-config et vérifier les paramètres reconstruits.
- [ ] Archiver les pings de management et la matrice finale de connectivité.

Le raccordement du LAN au routeur de Roubaix (192.168.0.0/24) appartient à l'interconnexion globale et n'est pas déclaré terminé.

### Partie 2 — Zone droite : LAN de Dunkerque

- [x] VLAN 10, 20 et 30, VTP red.fr, ports access et trunks.
- [x] Trois EtherChannel LACP et topologie redondante.
- [x] SVI de management des trois switches et pings locaux.
- [x] Router-on-a-Stick et routage inter-VLAN.
- [x] Connectivité locale déclarée réussie.
- [ ] Archiver les configurations finales, les rôles STP et les preuves de recette.
- [ ] Tester la résilience des liens redondants.

Voir la section 13 pour les commandes, l'adressage, les vérifications et les incidents rencontrés.

### Partie 3 — Zone supérieure gauche : Villeneuve-d’Ascq et Marcq-en-Barœul

| Site | Réseau LAN | IP de management VLAN 1 | Passerelle |
|---|---|---|---|
| Villeneuve-d’Ascq | 192.168.200.0/24 | 192.168.200.200 | 192.168.200.254 |
| Villeneuve-d’Ascq | 192.168.201.0/24 | 192.168.201.201 | 192.168.201.254 |
| Marcq-en-Barœul | 192.168.150.0/24 | 192.168.150.150 | 192.168.150.254 |
| Marcq-en-Barœul | 192.168.151.0/24 | 192.168.151.151 | 192.168.151.254 |

- [ ] Configurer les quatre LAN et les passerelles locales.
- [ ] Configurer les SVI de management des commutateurs L2.
- [ ] Relier les deux routeurs via 10.59.4.0/30 (Marcq .1, Villeneuve .2).
- [ ] Mettre en place le routage statique entre les deux sites.
- [ ] Vérifier les communications locales et intersites avant le raccordement WAN.

### Partie 4 — WAN, interconnexion et services réseau

Les réseaux ci-dessous sont relevés sur le schéma global ; aucune liaison supplémentaire n'est présentée comme déjà opérationnelle.

| Liaison | Réseau | Adresses indiquées |
|---|---|---|
| L3_B – Roubaix | 192.168.0.0/24 | L3_B .1, Roubaix .254 |
| Roubaix – Lomme | 10.59.0.0/30 | Roubaix .1, Lomme .2 |
| Marcq-en-Barœul – Lomme | 10.59.1.0/30 | Marcq .2, Lomme .1 |
| Lomme – Dunkerque | 10.59.2.0/30 | Lomme .1, Dunkerque .2 |
| Roubaix – Dunkerque | 10.59.3.0/30 | Roubaix .1, Dunkerque .2 |
| Lomme – FAI | 10.59.9.0/30 | Lomme .2, FAI .1 |
| Lomme – serveur TFTP | 192.168.100.0/24 | Lomme .254, serveur .1 |
| FAI – réseau externe | 209.161.47.0/24 | FAI .1, serveur .2 |

- [ ] Interconnecter les routeurs et le LAN côté Roubaix ; raccorder les autres LAN.
- [ ] Configurer le routage EIGRP sur le WAN interne et assurer la joignabilité des réseaux accessibles par routage statique ; choisir le mécanisme de propagation selon l'énoncé.
- [ ] Déployer **un seul serveur DHCP centralisé** pour l'ensemble de l'infrastructure ; configurer les relais DHCP pour les réseaux distants et convertir tous les postes clients en DHCP (serveurs en IP statique).
- [ ] Configurer le NAT sur Lomme pour la liaison vers le FAI.
- [ ] Configurer le serveur TFTP de Lomme ; sauvegarder les configurations de **tous** les équipements réseau sur ce serveur.
- [ ] Mettre en place la redondance de passerelle du serveur TFTP (HSRP indiqué sur la topologie de l'énoncé) et tester la bascule.
- [ ] Configurer Port Security sur un port Gigabit adapté, selon l'énoncé, sans perturber un trunk agrégé.
- [ ] Appliquer l'ACL bloquant le trafic ICMP provenant de Roubaix vers le serveur TFTP, conformément à l'annotation (portée et sens exacts à confirmer).
- [ ] Configurer l'accès distant sur tous les équipements réseau (SSH recommandé plutôt que Telnet) depuis n'importe quelle machine autorisée ; ne pas publier les secrets utilisés.
- [ ] Vérifier la redondance du routage WAN et les communications de bout en bout autorisées, ainsi que les refus attendus par l'ACL.
- [ ] Rédiger une rubrique dédiée aux améliorations proposées et justifier chaque choix (adressage privé de management, SSH, etc.).
- [ ] Annoter la topologie, réaliser la recette globale, rédiger le README final et préparer la présentation PowerPoint demandée.

### Vue d'ensemble des phases

```mermaid
flowchart TD
    P1["1 · Zone Roubaix<br/>VLAN 40 à 90 · L3 · EIGRP"] --> P2["2 · Zone Dunkerque<br/>VLAN 10 à 30 · EtherChannel"]
    P2 --> P3["3 · Villeneuve-d’Ascq et Marcq-en-Barœul<br/>4 LAN · routage statique"]
    P3 --> P4["4 · WAN et services<br/>EIGRP · DHCP · NAT · ACL · TFTP · SSH"]
    P4 --> R["Recette globale · documentation finale"]
```

Les phases 3 et 4 sont des objectifs tirés du schéma et de l'énoncé pratique (PDF fourni le 22 décembre), pas des configurations exécutées. Le texte de l'énoncé mentionne Mons-en-Barœul tandis que le schéma indique Marcq-en-Barœul ; faire confirmer le nom et les exigences exactes de routage inter-VLAN avant cette phase. Les commandes et preuves seront ajoutées lors de chaque phase.

### Organisation GitHub conseillée

```text
cisco-network-infrastructure/
├── README.md
├── documentation/
│   ├── FICHE-ROUTE-PACKET-TRACER.md
│   ├── partie-03-villeneuve-marcq.md # à créer plus tard
│   └── partie-04-wan-services.md    # à créer plus tard
├── configurations/                  # exports réels à ajouter
│   ├── L3_A.txt
│   ├── L3_B.txt
│   ├── L2_A1.txt
│   ├── L2_A2.txt
│   ├── L2_B1.txt
│   ├── L2_B2.txt
│   ├── S1.txt
│   ├── S2.txt
│   ├── S3.txt
│   └── Dunkerque.txt
├── screenshots/
│   ├── topologie-partie-01.png
│   ├── eigrp-neighbors.png
│   ├── tables-routage.png
│   └── tests-ping.png
└── packet-tracer/
    └── projet-reseau.pkt
```

Arborescence proposée : ces fichiers annexes ne sont pas encore créés. Avant publication, vérifier les secrets et la possibilité de partager l'énoncé et le fichier de formation.

### Modèle pour chaque nouvelle étape

- **Objectif :**
- **Équipements concernés :**
- **Plan d'adressage :**
- **Prérequis :**
- **Commandes appliquées :**
- **Explication technique :**
- **Vérifications et résultats :**
- **Incidents et corrections :**
- **Captures / preuves :**
- **État :** à faire / en cours / validé.

### Journal des versions

| Version | Date | Modifications |
|---|---|---|
| 0.1 | 2026-12-21 | Partie 1 : VLAN, VTP, trunks, SVI, interconnexion L3, EIGRP, management et dépannage |
| 0.2 | 2026-12-21 | Plan global en quatre phases selon la topologie complète ; clarification du rôle VTP de L2_A2 |
| 0.3 | 2026-12-22 | Configuration Dunkerque, LACP, management, Router-on-a-Stick et dépannage ; exigences du PDF ajoutées |
| 0.4 | À définir | Partie supérieure gauche et exports des configurations réelles |

> Bilan : le dépannage a montré l'intérêt de vérifier les couches dans l'ordre, de tester chaque segment et de comparer les adresses configurées au plan d'adressage avant de modifier le routage.

## 13. Partie 2 — Configuration détaillée du LAN de Dunkerque

**Date :** 22 décembre 2026  
**État :** connectivité locale validée par les tests déclarés. Raccordement au WAN et services globaux non réalisés.

### 13.1. Architecture et adressage

Trois commutateurs Cisco 2960-24TT forment un triangle redondant de neuf liens physiques, agrégés en trois EtherChannel LACP. Chaque switch dessert trois postes répartis sur les VLAN 10, 20 et 30. Le routeur Dunkerque assure le routage inter-VLAN par Router-on-a-Stick.

```mermaid
flowchart TD
    S2["S2 · haut<br/>VTP client · 1.1.1.3"]
    S1["S1 · gauche<br/>VTP serveur · 1.1.1.1"]
    S3["S3 · droite<br/>VTP client · 1.1.1.2"]
    S1 ---|"Po1 · Fa0/2-4"| S2
    S2 ---|"Po2 · Fa0/5-7"| S3
    S1 ---|"Po3 · Fa0/8-10"| S3
    S1 --- A["PC24 / PC25 / PC26<br/>VLAN 10 / 20 / 30"]
    S2 --- B["PC31 / PC30 / PC32<br/>VLAN 10 / 20 / 30"]
    S3 --- C["PC27 / PC28 / PC29<br/>VLAN 10 / 20 / 30"]
    R["Routeur Dunkerque<br/>Gi0/0 : sous-interfaces 802.1Q"] ---|"Trunk Gi0/1 côté S1"| S1
```

| VLAN | Réseau | Passerelle |
|---:|---|---|
| 1 — Management et VLAN natif | 1.1.1.0/24 | 1.1.1.254 |
| 10 | 192.168.10.0/24 | 192.168.10.254 |
| 20 | 192.168.20.0/24 | 192.168.20.254 |
| 30 | 192.168.30.0/24 | 192.168.30.254 |

Masque : 255.255.255.0 pour l'ensemble de ces réseaux. Les passerelles et les réseaux connectés ont été observés dans la table de routage de Dunkerque.

| Switch | Position | Mode VTP | IP de management |
|---|---|---|---|
| S1 | Gauche | Server | 1.1.1.1 |
| S2 | Haut | Client | 1.1.1.3 |
| S3 | Droite | Client | 1.1.1.2 |

L'adresse de S2 est un choix de configuration, absent du schéma initial, confirmé ensuite par sa sortie CLI. Le réseau de management 1.1.1.0/24 est public : utilisé en laboratoire selon l'énoncé, à remplacer par un réseau privé dédié dans une proposition d'amélioration.

| Port access | VLAN | PC sur S1 | PC sur S2 | PC sur S3 |
|---|---:|---|---|---|
| Fa0/22 | 10 | PC24 | PC31 | PC27 |
| Fa0/23 | 20 | PC25 | PC30 | PC28 |
| Fa0/24 | 30 | PC26 | PC32 | PC29 |

Les affectations de S1 sont visibles dans `show vlan brief`. Les autres correspondent au câblage et aux commandes utilisées ; les vérifier dans les exports finaux. Les adresses hôtes exactes des PC n'ont pas été relevées : ne pas inventer de valeurs .1/.2/.3. Les postes utilisent temporairement des IP statiques uniques dans leur /24 ; leur passage en DHCP centralisé est prévu en partie 4.

### 13.2. VTP et création des VLAN

Configuration sur S1 :

```cisco
enable
configure terminal
hostname S1
vtp mode server
vtp domain red.fr
vtp password red
vlan 10
 name 10
exit
vlan 20
 name 20
exit
vlan 30
 name 30
exit
end
```

Sur S2 :

```cisco
enable
configure terminal
hostname S2
vtp mode client
vtp domain red.fr
vtp password red
end
```

Sur S3 :

```cisco
enable
configure terminal
hostname S3
vtp mode client
vtp domain red.fr
vtp password red
end
```

Le mot de passe ci-dessus appartient au TP uniquement ; ne pas réutiliser de secrets réels dans un dépôt public. L'annotation initiale « ref.fr » sur S3 était une coquille : le domaine commun est red.fr.

```cisco
show vlan brief
show vtp status
```

Sur S1, la capture confirme VTP version 1, mode Server, domaine red.fr, VLAN 10/20/30 actifs et noms numériques 10/20/30. Les clients reçoivent la base VLAN par les trunks ; VTP ne propage pas l'affectation des ports access.

Avant de connecter un switch VTP déjà utilisé, contrôler le domaine, la version, le mode et la révision pour éviter une propagation indésirable.

### 13.3. Ports access des neuf postes

Appliquer sur S1, puis S2 et S3 après propagation des VLAN :

```cisco
configure terminal
interface fa0/22
 switchport mode access
 switchport access vlan 10
exit
interface fa0/23
 switchport mode access
 switchport access vlan 20
exit
interface fa0/24
 switchport mode access
 switchport access vlan 30
end
```

Vérifier avec `show vlan brief`. Les PC du même VLAN doivent se joindre sans routeur lorsque leur adressage IP et leur masque sont corrects.

### 13.4. EtherChannel — LACP

**Choix :** LACP en mode active aux deux extrémités. Aucun protocole EtherChannel particulier n'était imposé. L'agrégation augmente la capacité totale pour plusieurs flux et permet de conserver la liaison logique en cas de panne d'un membre ; un flux individuel n'utilise pas forcément la somme de toutes les bandes passantes.

| Liaison | Ports aux deux extrémités | Groupe |
|---|---|---:|
| S1 ↔ S2 | Fa0/2, Fa0/3, Fa0/4 | 1 |
| S2 ↔ S3 | Fa0/5, Fa0/6, Fa0/7 | 2 |
| S1 ↔ S3 | Fa0/8, Fa0/9, Fa0/10 | 3 |

Le numéro de groupe est local au switch ; conserver des numéros identiques entre extrémités simplifie ici la documentation. Ne jamais agréger dans un seul groupe des ports vers des switches indépendants.

**Channel 1 : sur S1 et S2**

```cisco
configure terminal
interface range fa0/2 - 4
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 channel-group 1 mode active
 no shutdown
exit
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
end
```

**Channel 2 : sur S2 et S3**

```cisco
configure terminal
interface range fa0/5 - 7
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 channel-group 2 mode active
 no shutdown
exit
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
end
```

**Channel 3 : sur S1 et S3**

```cisco
configure terminal
interface range fa0/8 - 10
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 channel-group 3 mode active
 no shutdown
exit
interface port-channel 3
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
end
```

Ces blocs reconstituent la configuration finale fonctionnelle, en intégrant les corrections apportées durant le TP. Les interfaces physiques et les Port-channel ont été harmonisés avec la même liste de VLAN autorisés. On peut ajouter un VLAN à une liste existante sans la remplacer avec `switchport trunk allowed vlan add 1`.

Câbler chaque liaison avec trois câbles cuivre croisés ou le choix de câble automatique dans Packet Tracer. Construire un groupe à la fois et vérifier son état avant de fermer le triangle.

Si un port a été attribué au mauvais groupe, vérifier d'abord `show etherchannel summary` et le running-config. En laboratoire, retirer uniquement le groupe erroné sur la plage concernée avec `no channel-group 1`, puis attribuer le bon groupe, par exemple `channel-group 2 mode active` sur Fa0/5 à Fa0/7. Ne pas supprimer un groupe opérationnel.

**Vérifier :**

```cisco
show etherchannel summary
show interfaces status
show interfaces trunk
show vlan brief
```

Résultats observés :

| Switch | Port-channel | Membres |
|---|---|---|
| S1 | Po1(SU), Po3(SU) | Fa0/2-4(P), Fa0/8-10(P) |
| S2 | Po1(SU), Po2(SU) | Fa0/2-4(P), Fa0/5-7(P) |
| S3 | Po2(SU), Po3(SU) | Fa0/5-7(P), Fa0/8-10(P) |

S = Layer 2 ; U = in use ; P = membre agrégé ; D = down ; s = suspended ; I = stand-alone.

### 13.5. Spanning Tree et redondance

```cisco
show spanning-tree vlan 1
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
```

Spanning Tree évite les boucles de niveau 2 en choisissant des chemins actifs par VLAN. Une liaison EtherChannel peut être opérationnelle au niveau LACP et bloquée par STP pour un VLAN. S1 a été observé comme Root Bridge du VLAN 10, et également du VLAN 1 dans les captures de dépannage. Le rôle final exact de chaque port STP reste à archiver après convergence du triangle complet.

Un voyant orange est compatible avec un port bloqué ou en convergence ; un voyant rouge ne doit pas être assimilé à un blocage STP normal.

Test de résilience à réaliser et documenter : débrancher un membre d'un EtherChannel puis vérifier que le groupe reste opérationnel ; rebrancher ce membre. Tester ensuite la perte d'un groupe entier et mesurer le rétablissement du chemin STP. Ne pas présenter ces tests comme déjà exécutés.

### 13.6. Management sur les switches

**S1 :**

```cisco
configure terminal
interface vlan 1
 ip address 1.1.1.1 255.255.255.0
 no shutdown
exit
ip default-gateway 1.1.1.254
end
```

**S2 :**

```cisco
configure terminal
interface vlan 1
 ip address 1.1.1.3 255.255.255.0
 no shutdown
exit
ip default-gateway 1.1.1.254
end
```

**S3 :**

```cisco
configure terminal
interface vlan 1
 ip address 1.1.1.2 255.255.255.0
 no shutdown
exit
ip default-gateway 1.1.1.254
end
```

```cisco
show ip interface brief
show interfaces trunk
show spanning-tree vlan 1
show arp
show mac address-table vlan 1
```

Depuis S1 : `ping 1.1.1.2` et `ping 1.1.1.3`. Les trois SVI ont été observées en up/up après correction et la connectivité entre les trois switches a été confirmée.

### 13.7. Routage inter-VLAN — Router-on-a-Stick

Les 2960 sont des switches L2. Un routeur et un trunk 802.1Q assurent donc le routage entre les quatre VLAN.

Sur S1 (Gi0/1 vers le routeur, choix retenu dans le TP) :

```cisco
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30
 no shutdown
end
```

Sur le routeur Dunkerque :

```cisco
enable
configure terminal
hostname Dunkerque
interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.1
 encapsulation dot1Q 1 native
 ip address 1.1.1.254 255.255.255.0
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.254 255.255.255.0
exit

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.254 255.255.255.0
exit

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.254 255.255.255.0
exit
end
```

Ne pas attribuer d'IP à Gi0/0 elle-même. Le VLAN natif 1 n'est pas tagué par défaut ; le mot-clé native doit être cohérent avec le trunk côté switch. Les sous-interfaces fournissent les passerelles. Le routeur n'a pas encore besoin d'EIGRP pour joindre les réseaux directement connectés.

```cisco
show ip interface brief
show ip route
```

Les captures confirment Gi0/0 et les quatre sous-interfaces en up/up, et les routes C (Connected) et L (Local) correspondantes. Aucune route par défaut n'était définie à ce stade, conformément au périmètre local. Le raccordement au WAN sera configuré plus tard.

### 13.8. Tests de validation

Sur les PC, vérifier `ipconfig` et la passerelle correspondant au VLAN (.254). Tester dans cet ordre :

| Source | Destination | Attendu |
|---|---|---|
| S1 | 1.1.1.2 et 1.1.1.3 | Même réseau de management |
| PC24 | PC27 et PC31 |Même VLAN 10 |
| PC25 | PC28 et PC30 | Même VLAN 20 |
| PC26 | PC29 et PC32 | Même VLAN 30 |
| PC24 | 192.168.10.254 | Passerelle locale |
| PC24 | 192.168.20.254 et 192.168.30.254 | Autres passerelles |
| PC24 | PC25, PC29, PC32 | Routage entre VLAN |
| PC24 | 1.1.1.1, 1.1.1.2, 1.1.1.3 | Routage vers le management |

Les pings intra-VLAN ont été confirmés avant le routeur, puis les tests inter-VLAN et management après sa configuration. Un ping fourni vers 1.1.1.1 a répondu à deux requêtes sur quatre ; la résolution ARP explique possiblement les pertes initiales. Répéter le ping et vérifier l'absence de pertes persistantes. L'ensemble des pings a ensuite été déclaré fonctionnel ; matrice exhaustive et captures finales à archiver.

### 13.9. Journal de dépannage

| Incident | Diagnostic | Correction / résultat |
|---|---|---|
| Ports suspendus à la création du Po1 | LACP non activé sur l'équipement distant (message LACP currently not enabled on the remote port) | Configurer LACP sur les deux extrémités ; Po1 opérationnel |
| Utilisation du groupe 1 pour plusieurs voisins | Numérotation locale mal interprétée | Groupes distincts 1, 2 et 3 selon les liaisons |
| Po1(SD), trois liens rouges | S2 : Fa0/2–4 disabled ; S1 : notconnect | Réactiver les interfaces physiques et Po1 sur S2 ; Po1(SU), trois membres (P) |
| SVI VLAN 1 up/down | VLAN 1 absent de la liste des VLAN autorisés sur les trunks, malgré son statut de VLAN natif | Autoriser 1,10,20,30 sur les six extrémités logiques |
| VLAN 1 toujours up/down | Paramètres répercutés sur les membres physiques à vérifier | Harmoniser la liste de VLAN sur les membres et réactiver la SVI ; les trois SVI deviennent up/up. La manipulation déterminante n'a pas été isolée |
| Pings entre PC impossibles | Vérification des ports access après propagation VTP | Affecter les ports aux bons VLAN ; pings intra-VLAN réussis |
| Pings entre différents VLAN impossibles avant le routeur | Aucun équipement L3 desservant les VLAN | Router-on-a-Stick ; routage inter-VLAN validé |

Correction ciblée réellement utilisée pour Po1 sur S2 :

```cisco
configure terminal
interface range fa0/2 - 4
 no shutdown
exit
interface port-channel 1
 no shutdown
end
```

Pour la SVI VLAN 1, après harmonisation des ports physiques actifs et des Port-channel :

```cisco
configure terminal
interface vlan 1
 shutdown
 no shutdown
end
```

En cas d'incident, vérifier avant de reconfigurer : `show etherchannel summary`, `show interfaces status`, `show interfaces trunk`, `show spanning-tree vlan 1`, `show ip interface brief`, `show running-config`. La commande `show running-config interface fa0/2` n'est pas disponible dans toutes les versions de Packet Tracer : utiliser le running-config complet si nécessaire.

### 13.10. Sauvegarde et preuves à joindre

Sur S1, S2, S3 et Dunkerque :

```cisco
copy running-config startup-config
```

Enregistrer le fichier .pkt (Ctrl + S). Exporter le running-config de ces quatre équipements, ainsi que les sorties VTP, EtherChannel, STP, routes, SVI et pings. Ne pas exporter de mots de passe réels ou publier les consignes sans autorisation.

