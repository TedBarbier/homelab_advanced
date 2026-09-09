# 🏠 HomeLab v2 - Infrastructure Réseau & Virtualisation

Ce projet est la **suite** du [HomeLab v1](#) (Raspberry Pi 4 + NAS Synology, cf. ancien README) : ajout d'un **pare-feu dédié**, d'un **switch manageable**, d'un **cluster Proxmox à 2 nœuds** et d'une **segmentation VLAN complète**.

L'objectif reste éducatif (cybersécurité / génie logiciel) : construire un réseau segmenté, documenté et maintenable, en gardant la sobriété de ressources comme fil rouge. Contrairement à la v1, pas de volet domotique ici : le Raspberry Pi change de rôle plutôt que d'être mis de côté.

---

## 🔧 Infrastructure matérielle

| Composant | Rôle principal | Détails |
| :--- | :--- | :--- |
| **FW4C (Intel J3710, 4 ports)** | Pare-feu / Routeur | OPNsense |
| **TP-Link TL-SG1016DE** | Switch manageable | 16 ports, 802.1Q VLAN |
| **2x Lenovo ThinkCentre M920Q** | Cluster de virtualisation | i5-9500T, 16 Go RAM, SSD 256 Go |
| **Synology DS223** | Stockage / NAS | 2x 6 To (Firewolf) |
| **Raspberry Pi 4** | Quorum cluster / Services légers | 8 Go RAM, 64 Go |

---

## 🌐 Architecture réseau

```mermaid
flowchart TD
    Internet[🌐 Internet] --> FW

    subgraph FW_Node [🔥 OPNsense - FW4C]
        FW[Routage / Firewall]
        WG[WireGuard VPN]
    end

    FW -->|Trunk 802.1Q<br/>VLANs 10/20/30/40/50/60/70| SW[🔌 TL-SG1016DE]

    SW -->|Tagged 10/20/70| PVE1[ThinkCentre #1<br/>Proxmox]
    SW -->|Tagged 10/20/70| PVE2[ThinkCentre #2<br/>Proxmox]
    SW -->|Untagged VLAN 20/70| NAS[Synology DS223<br/>2x6To]
    SW -->|Untagged VLAN 20| Pi[Raspberry Pi 4<br/>QDevice + Technitium DNS]

    PVE1 <-. Corosync + migration .-> PVE2
    Pi -. QDevice quorum optionnel .-> PVE1
    Pi -. QDevice quorum optionnel .-> PVE2
```

**Point d'attention cluster Proxmox :** un cluster à 2 nœuds n'a pas de quorum stable seul (risque de split-brain). Deux options :
- Ajouter un **QDevice Corosync sur le Raspberry Pi** (service léger, coexiste sans souci avec Technitium DNS) → quorum garanti, HA automatique possible.
- Sans QDevice : cluster utile pour la gestion centralisée et la migration à chaud manuelle, mais **pas de failover automatique** fiable.

Ce a quoi j'ai decide d'utiliser le raspberry pi pour faire l'arbitrage.

---

## 🗂️ Plan VLAN (proposition)

| VLAN | Nom | Usage | Réseau | Accès Internet |
| :--- | :--- | :--- | :--- | :--- |
| **10** | MGMT | Admin switch, OPNsense, Proxmox, NAS admin | 10.0.10.0/24 | Non |
| **20** | SERVEURS | VMs Proxmox, services internes, partages NAS, DNS (Technitium) | 10.0.20.0/24 | Oui (sortant filtré) |
| **40** | PERSO | PC / téléphones personnels | 10.0.40.0/24 | Oui |
| **50** | GUEST | Invités | 10.0.50.0/24 | Oui, isolé du reste |
| **60** | DMZ | Services exposés publiquement | 10.0.60.0/24 | Oui, bidirectionnel restreint |
| **70** | STORAGE | Migration Proxmox, sauvegardes NAS | 10.0.70.0/24 | Non |

**Sur le DMZ (VLAN 60) :** tu n'as pas encore de service précis à y mettre, donc je le laisse **vide/réservé** pour l'instant plutôt que de le peupler artificiellement. Candidats naturels le jour où tu héberges quelque chose d'accessible depuis internet : un reverse proxy (Traefik/Nginx Proxy Manager), ou une appli self-hébergée type Vaultwarden. Le **WireGuard** lui n'a pas besoin de DMZ : il tourne directement sur OPNsense, qui décide ensuite via les règles de firewall à quels VLAN chaque client VPN a accès (typiquement MGMT + SERVEURS pour toi en tant qu'admin).

**Règles de filtrage inter-VLAN (principe) :** tout est bloqué par défaut entre VLAN, on ouvre au cas par cas (ex : PERSO → SERVEURS pour accéder à un service précis, jamais l'inverse).

---

## 🔌 Plan de câblage

| Câble | Depuis | Vers | Type de port |
| :--- | :--- | :--- | :--- |
| 1 | Box FAI / ONT | OPNsense - Port WAN | Accès |
| 2 | OPNsense - Port LAN | Switch - Port 1 (trunk) | Trunk (tagged, tous VLAN) |
| 3 | Switch - Port 2 | ThinkCentre #1 | Trunk (tagged 10/20/70) |
| 4 | Switch - Port 3 | ThinkCentre #2 | Trunk (tagged 10/20/70) |
| 5 | Switch - Port 4 | Synology DS223 | Access (untagged VLAN 20, + VLAN 70 si tagué) |
| 6 | Switch - Port 5 | Raspberry Pi 4 | Access (untagged VLAN 20) |
| 7 | Switch - Port 6 | Ton PC | Access (untagged VLAN 40) |
| 8 | Switch - Port 7 | OPNsense - Port 3 (libre) | Réservé : futur AP Wi-Fi trunké (VLAN 40/50) |
| — | OPNsense - Port 4 | — | Libre (WAN secondaire / lab) |

Notes :
- Le trunk unique (câble 2) porte tous les VLAN vers le switch ; chaque port ensuite est configuré en *access* (untagged, un seul VLAN) ou en *trunk* (tagged, plusieurs VLAN) selon le besoin de l'appareil.
- Les ThinkCentre passent par un port trunk parce que Proxmox gère lui-même la répartition VLAN par VM/bridge (bridge VLAN-aware), plutôt que de tirer un câble par VLAN.
- Le DS223 n'a qu'un seul port GbE physique : s'il doit servir plusieurs VLAN (ex: partages SERVEURS + trafic STORAGE), il faut le passer en trunk tagué aussi et faire du tagging côté DSM (ou accepter qu'il reste sur un seul VLAN et router via le firewall pour le reste, au prix d'un peu de latence).
- Port 6 et le 4ème port OPNsense sont laissés en réserve pour une borne Wi-Fi (SSID PERSO + SSID GUEST sur le même AP, séparés par VLAN) — pas encore acheté.
- Le Pi (Technitium DNS) est sur SERVEURS, mais doit répondre aux requêtes DNS de tous les VLAN : prévoir une règle firewall ouvrant le port 53 depuis chaque VLAN vers son IP, sans ouvrir le reste du VLAN SERVEURS.

---

## 🧰 Services prévus

| Service | Rôle | Hébergé sur | VLAN |
| :--- | :--- | :--- | :--- |
| OPNsense | Firewall / Routage / VLAN | FW4C | Toutes (interfaces) |
| WireGuard | VPN accès distant | OPNsense | Tunnel dédié |
| Proxmox (cluster) | Virtualisation | 2x ThinkCentre | MGMT / SERVEURS / STORAGE |
| DSM (Synology) | Stockage / sauvegardes | DS223 | SERVEURS / STORAGE |
| Technitium DNS Server | DNS filtrant | Raspberry Pi 4 | SERVEURS |
| QDevice Corosync | Quorum du cluster Proxmox | Raspberry Pi 4 | SERVEURS |

*(Le Pi4 n'a plus de rôle domotique dans ce logement — pas d'objets connectés, location — donc il devient un petit nœud de service : quorum du cluster + DNS filtrant, libérant le NAS de ce rôle.)*

---

## 🗓️ Roadmap & Suivi

- [x] Réception et inventaire du matériel (FW4C, switch, 2x M920Q, DS223, Pi4)
- [ ] Installation OPNsense + configuration WAN/LAN de base
- [ ] Configuration VLAN sur le switch (802.1Q)
- [ ] Câblage physique selon le plan ci-dessus
- [ ] Installation Proxmox sur les 2 ThinkCentre + cluster
- [ ] Décision QDevice (Pi4) pour le quorum
- [ ] Migration NAS Synology (données depuis la v1)
- [ ] Configuration WireGuard sur OPNsense
- [ ] Règles de filtrage inter-VLAN
- [ ] Monitoring (CPU/RAM/Temp, ex: Uptime Kuma ou Grafana/Prometheus léger)
- [ ] Décision service(s) DMZ (si besoin d'exposer quelque chose publiquement)

---

## 🛠️ Stack Technique

- **Firewall / Routage :** OPNsense
- **Switch :** TP-Link TL-SG1016DE (802.1Q)
- **Virtualisation :** Proxmox VE (cluster 2 nœuds)
- **Stockage :** Synology DSM (DS223)
- **VPN :** WireGuard
- **DNS filtrant :** Technitium DNS Server

---

## ✍️ Auteur

**@TedBarbier**
Étudiant en double diplôme cybersécurité / génie logiciel. Ce homelab v2 sert de terrain pour la segmentation réseau, la haute disponibilité et l'administration système au quotidien.
