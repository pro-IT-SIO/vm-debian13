# 🖥️ Créer une VM Debian 13 avec VMware Workstation

> Pas-à-pas complet, capture par capture : 13 étapes, chaque choix expliqué.

![BTS SIO](https://img.shields.io/badge/BTS%20SIO-SISR-15131f) ![VMware](https://img.shields.io/badge/VMware%20Workstation-25H2-ffc933) ![Debian](https://img.shields.io/badge/Debian-13.7-d9261f)

📄 **Fiche complète (PDF)** : [`docs/atelier-vm-debian13.pdf`](docs/atelier-vm-debian13.pdf)

## 🎯 Objectif
Créer une machine virtuelle prête à recevoir Debian 13, avec l'assistant de VMware Workstation Pro en **mode personnalisé** pour choisir et justifier chaque réglage.

## 🛠️ Environnement
| | |
|---|---|
| Logiciel | VMware Workstation Pro 25H2 (hyperviseur de type 2) |
| Système invité | Debian 13.7, 64 bits, ISO `debian-13.7.0-amd64-DVD` |
| Contexte | TP BTS SIO SISR, H3 Hitema, décembre 2026 |
| Compétences | 5.2 Déployer un service · 6.1 Mettre en place son environnement d'apprentissage |

## ✅ Prérequis
- VMware Workstation installé sur le PC
- ISO Debian 13 téléchargée depuis debian.org
- Assez de RAM, de cœurs et de disque sur le PC hôte
- Un dossier dédié pour les fichiers de la VM

## 🧭 Les 13 étapes
| N° | Étape | Mon choix | Pourquoi |
|---|---|---|---|
| 1 | Type de configuration | Personnalisée (avancée) | Voir et choisir chaque paramètre |
| 2 | Compatibilité matérielle | Workstation 25H2 | Version installée, la plus récente |
| 3 | Système à installer | ISO `debian-13.7.0-amd64-DVD` | VMware détecte Debian 13 64 bits |
| 4 | Nom et dossier | Install Debian 13, dossier dédié | Tous les fichiers `.vmx` / `.vmdk` au même endroit |
| 5 | Processeur | 2 × 2 = 4 cœurs | Fluide sans pénaliser l'hôte |
| 6 | Mémoire | 4 Go (4096 Mo) | Double du recommandé (2 Go) |
| 7 | Réseau | NAT | Internet sans IP sur le réseau de l'école |
| 8 | Contrôleur | LSI Logic | Recommandé pour Debian, sans pilote |
| 9 | Type de disque | SCSI | Va avec LSI Logic |
| 10 | Disque | Nouveau disque virtuel | VM vierge |
| 11 | Taille | 100 Go, fichier unique, non pré-alloué | Marge future, le fichier grossit à l'usage |
| 12 | Fichier | `Install Debian 13.vmdk` | Même nom que la VM |
| 13 | Résumé | Démarrage auto après création | La VM boote sur l'ISO |

## 📋 Fiche technique de la VM
**4 cœurs · 4 Go RAM · disque 100 Go SCSI · réseau NAT · Debian 13 64 bits · Workstation 25H2**

## 💡 À retenir
- VMware Workstation est un hyperviseur de **type 2** (application sur Windows).
- Les ressources de la VM sont prises sur l'hôte : il faut les doser.
- En NAT, la VM a Internet sans être visible sur le réseau réel.

## ➡️ Suite
Installer Debian 13 : langue, partitionnement, comptes utilisateurs, mises à jour.

## 👥 Équipe
| Membre | Rôle |
|---|---|
| [@Anismk077](https://github.com/Anismk077) | Anis Marzouk |
| [@Lugane14](https://github.com/Lugane14) | Lugane Luciathe |

Contributions détaillées : onglet **Insights → Contributors**.

---
Projet de l'organisation [pro-IT-SIO](https://github.com/pro-IT-SIO) · BTS SIO 2026-2027
