# Reconnaissance réseau et analyse de la surface d'exposition avec Nmap

![Domaine](https://img.shields.io/badge/Domaine-Sécurité_réseau-blue)
![Système](https://img.shields.io/badge/Système-Ubuntu-E95420)
![Outil](https://img.shields.io/badge/Outil-Nmap_7.98-green)
![Périmètre](https://img.shields.io/badge/Périmètre-Laboratoire_autorisé-success)


**Domaines :** Sécurité réseau · Reconnaissance · Durcissement des systèmes

---

## 1. Synthèse de l'analyse

Cette étude porte sur l'analyse de la surface d'exposition locale d'un système Linux à l'aide de Nmap.

La démarche repose sur une comparaison de l'état des ports TCP avant et après l'activation d'un service HTTP, complétée par une identification des versions et une corrélation avec les sockets du système.

### Principaux résultats

| Indicateur | Résultat |
|---|---|
| Cible analysée | 127.0.0.1 |
| Ports étudiés | TCP 8000, 8080 et 8081 |
| Technique de reconnaissance | Scan par connexion TCP |
| Port 8080 avant activation | Fermé |
| Port 8080 après activation | Ouvert |
| Service identifié | HTTP |
| Technologie détectée | SimpleHTTPServer 0.6 |
| Environnement d'exécution détecté | Python 3.14.4 |
| Processus associé | python3 |
| Exposition observée | Interface de bouclage uniquement |
| Vulnérabilité confirmée | Aucune |

L'analyse confirme que l'activation d'un service applicatif modifie la surface d'exposition locale d'un système.

La corrélation des résultats obtenus avec Nmap, ss et curl permet de caractériser le service actif, d'identifier le processus associé et de vérifier son accessibilité locale.

---

## 2. Environnement et périmètre d'analyse

### Architecture du laboratoire

```text
Machine hôte Windows
│
└── Oracle VirtualBox
    │
    └── Ubuntu Linux — x86-64
        │
        ├── Nmap 7.98
        ├── Python 3
        ├── curl
        └── ss
             │
             └── Interface de bouclage : 127.0.0.1
                  └── Service HTTP : TCP/8080
```

### Configuration technique

| Composant | Configuration |
|---|---|
| Système hôte | Windows |
| Hyperviseur | Oracle VirtualBox |
| Système cible | Ubuntu Linux |
| Architecture | x86_64-pc-linux-gnu |
| Outil de reconnaissance | Nmap 7.98 |
| Analyse des sockets | ss |
| Validation applicative | curl |

### Règles d'engagement

Les opérations de reconnaissance sont exclusivement réalisées sur une machine virtuelle personnelle, dans un environnement contrôlé et autorisé.

- Cible : 127.0.0.1.
- Protocole analysé : TCP.
- Aucun système tiers ciblé.
- Aucune exploitation de vulnérabilité.
- Aucune modification d'une infrastructure externe.

---

## 3. Méthodologie d'analyse

L'analyse suit une démarche comparative permettant d'établir un état de référence, d'observer une modification de la surface d'exposition et de vérifier la cohérence des résultats à l'aide de plusieurs outils complémentaires.

```mermaid
flowchart TD
    A[Validation de l'environnement] --> B[Scan initial des ports]
    B --> C[Activation du service HTTP]
    C --> D[Validation applicative avec curl]
    D --> E[Identification des sockets avec ss]
    E --> F[Détection des services et versions avec Nmap]
    F --> G[Corrélation des résultats]
    G --> H[Analyse de sécurité]
    H --> I[Recommandations de sécurisation]
```

### Outils et techniques utilisés

| Commande ou option | Utilisation |
|---|---|
| nmap --version | Vérification de l'environnement |
| -sT | Scan par connexion TCP |
| -sV | Identification des services et de leurs versions |
| -p | Définition des ports à analyser |
| ss -tlnp | Inventaire des sockets TCP en écoute |
| curl | Vérification du fonctionnement HTTP |

---

## 4. Exécution et résultats techniques

### 4.1. Vérification de l'environnement

```bash
nmap --version
```

![Vérification de la version de Nmap](images/tp06-nmap-version.webp)

**Résultat :** Nmap 7.98, compilé pour une plateforme Linux x86-64, avec notamment le support de libpcap, OpenSSL et IPv6.

L'environnement de reconnaissance est opérationnel.

### 4.2. Reconnaissance préliminaire du port 8000

Une première analyse réalisée le 15 décembre 2026 sur le port TCP 8000 a permis d'identifier un service HTTP actif.

```bash
nmap -sT -sV -p 8000 127.0.0.1
```

**Résultat obtenu :**

```text
PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.14.4)
```

![Reconnaissance préliminaire du port 8000](images/tp06-scan-preliminaire.webp)

**Analyse :** le service HTTP est accessible depuis le point de scan local. La détection de version fournit des informations sur la technologie utilisée.

Cette expérimentation constitue une observation préliminaire distincte de l'analyse comparative du port 8080 réalisée le 23 décembre 2026.

### 4.3. Établissement de l'état de référence

Avant l'activation du serveur HTTP, un scan des ports TCP 8080 et 8081 est effectué afin d'établir un état initial.

```bash
nmap -sT -p 8080,8081 127.0.0.1
```

**Résultat obtenu :**

```text
PORT     STATE  SERVICE
8080/tcp closed http-proxy
8081/tcp closed blackice-icecap
```

![État initial des ports TCP](images/tp06-scan-initial.webp)

| Port | État initial |
|---|---|
| TCP/8080 | Fermé |
| TCP/8081 | Fermé |

**Analyse :** aucun service TCP n'accepte de connexion sur les deux ports à l'adresse ciblée au moment du scan.

Les appellations `http-proxy` et `blackice-icecap` correspondent aux associations de numéros de ports utilisées par Nmap. En l'absence de service accessible, elles ne constituent pas une identification effective des applications.

Cette distinction permet d'éviter les erreurs d'interprétation lors d'un inventaire réseau ou d'un audit de sécurité.

### 4.4. Validation applicative et identification du processus

Après la mise en place d'un serveur HTTP Python sur le port 8080, son fonctionnement est vérifié à l'aide de curl.

```bash
curl http://127.0.0.1:8080
```

**Résultat obtenu :**

```text
Lab personnel de