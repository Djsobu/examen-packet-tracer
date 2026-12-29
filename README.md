# Examen pratique : création et sécurisation d'une infrastructure réseau

Infrastructure réseau réalisée avec Cisco Packet Tracer : un routeur, deux switches et quatre postes, segmentée en deux VLANs, sécurisée au niveau de l'accès au routeur et filtrée par une ACL.

## Topologie

![Topologie](screenshots/01-topologie.png)

| Équipement | Interface | Connecté à | Adresse IP |
|---|---|---|---|
| Router1 (2911) | Gig0/0 | Switch0 Fa0/1 | 192.168.1.1/24 |
| Router1 (2911) | Gig0/1 | Switch1 Fa0/1 | 192.168.2.1/24 |
| PC1 | Fa0 | Switch0 Fa0/2 | 192.168.1.2/24 (passerelle 192.168.1.1) |
| PC2 | Fa0 | Switch0 Fa0/3 | 192.168.1.3/24 (passerelle 192.168.1.1) |
| PC3 | Fa0 | Switch1 Fa0/2 | 192.168.2.2/24 (passerelle 192.168.2.1) |
| PC4 | Fa0 | Switch1 Fa0/3 | 192.168.2.3/24 (passerelle 192.168.2.1) |

| VLAN | Nom | Switch | Ports | Réseau |
|---|---|---|---|---|
| 10 | Administration | Switch0 | Fa0/1 à Fa0/3 | 192.168.1.0/24 |
| 20 | Finance | Switch1 | Fa0/1 à Fa0/3 | 192.168.2.0/24 |

Le routage inter-VLAN passe par les deux interfaces physiques du routeur, chacune reliée au VLAN de son switch.

## Structure du dépôt

```
.
├── README.md
├── configs/          Commandes de configuration (routeur, switches) et de vérification
├── docs/             Rapport Word et analyse/réflexion sur la sécurité
├── packet-tracer/    Fichier .pkt du projet
└── screenshots/      Captures de preuve
```

> Les mots de passe des fichiers de `configs/` sont remplacés par des marqueurs (`<MOT_DE_PASSE_...>`). Aucun mot de passe réel n'est publié dans ce dépôt.

## 1. Configuration de base et connectivité

Interfaces du routeur configurées et actives :

![Interfaces du routeur](screenshots/02-interfaces-routeur.png)

Configuration IP d'un poste (PC1) :

![Configuration IP de PC1](screenshots/03-configuration-ip-pc1.png)

Tests de connectivité (avant l'ACL) :

![Ping PC1 vers PC2](screenshots/04-ping-pc1-pc2.png)
![Ping PC1 vers l'autre réseau](screenshots/05-ping-pc1-vers-autre-reseau.png)
![Ping depuis PC3](screenshots/06-ping-pc3.png)

Le TTL de 127 pour les pings entre réseaux confirme que les paquets traversent le routeur.

## 2. Analyse de l'infrastructure

Voir [docs/analyse-securite.md](docs/analyse-securite.md). Le rapport complet est aussi disponible en [Word](docs/Rapport_Examen_Pratique_Securisation_Reseau.docx).

## 3. Sécurisation de l'accès au routeur

Politique de mots de passe (longueur minimale de 12 caractères) :

![Politique de mots de passe](screenshots/07-politique-mots-de-passe.png)

`enable secret`, console et VTY (mots de passe hachés ou chiffrés) :

![Mots de passe](screenshots/08-mots-de-passe-lignes.png)

Profil administrateur (privilège 15) :

![Utilisateur admin](screenshots/09-utilisateur-admin.png)

## 4. VLANs et routage inter-VLAN

![VLAN 10 sur Switch0](screenshots/10-vlan10-switch0.png)
![VLAN 20 sur Switch1](screenshots/11-vlan20-switch1.png)

Routage inter-VLAN fonctionnel avant l'application de l'ACL :

![Routage inter-VLAN](screenshots/12-routage-inter-vlan.png)

## 5. ACL

L'ACL `BLOCK_VLAN10_VLAN20` bloque le trafic IP dans les deux sens entre les VLANs 10 et 20 et autorise le reste. Elle est appliquée en entrée sur les deux interfaces du routeur.

![ACL](screenshots/13-acl-show-access-lists.png)
![Application de l'ACL](screenshots/14-acl-application-interfaces.png)

Tests : les pings entre VLANs échouent, les pings au sein d'un même VLAN réussissent.

![PC1 vers le VLAN 20 : trafic bloqué](screenshots/15-test-acl-pc1-bloque.png)
![PC1 vers PC2 : trafic autorisé](screenshots/15-test-acl-pc1-autorise.png)
![Test depuis PC3](screenshots/16-test-acl-pc3.png)

## 6. Réflexion sur la sécurité

Voir [docs/analyse-securite.md](docs/analyse-securite.md).

## Reproduire le projet

1. Ouvrir le fichier `.pkt` du dossier `packet-tracer/` avec Cisco Packet Tracer, ou recréer la topologie du tableau ci-dessus.
2. Appliquer les commandes de `configs/` sur chaque équipement en remplaçant les marqueurs de mots de passe par vos propres valeurs.
3. Vérifier avec les commandes de `configs/verification.txt`.
