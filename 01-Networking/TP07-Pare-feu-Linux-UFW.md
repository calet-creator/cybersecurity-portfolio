# Durcissement réseau et contrôle des accès sous Linux avec UFW

![Domaine](https://img.shields.io/badge/Domaine-S%C3%A9curit%C3%A9_r%C3%A9seau-blue)
![Système](https://img.shields.io/badge/Systeme-Ubuntu-E95420)
![Pare-feu](https://img.shields.io/badge/Pare--feu-UFW-green)
![Outil](https://img.shields.io/badge/Outil-Nmap_7.98-orange)
![Périmètre](https://img.shields.io/badge/Perimetre-Laboratoire_autorise-success)

**Domaines :** Sécurité des infrastructures · Administration Linux · Filtrage réseau · Durcissement des systèmes

---

## 1. Synthèse de l'analyse

Cette étude porte sur la configuration et l'analyse du filtrage réseau d'un système Linux à l'aide du pare-feu UFW (Uncomplicated Firewall).

Dans la continuité des travaux de reconnaissance réseau réalisés avec Nmap, l'objectif est d'étudier les mécanismes de contrôle des accès à un service HTTP, d'analyser les politiques de filtrage et d'identifier les limites des tests réalisés depuis une interface de bouclage.

La démarche repose sur la configuration de règles d'autorisation et de refus, complétée par des vérifications techniques avec Nmap et curl.

### Principaux résultats

| Indicateur | Résultat |
|---|---|
| Système analysé | Ubuntu Linux |
| Pare-feu | UFW |
| État du pare-feu | Actif |
| Activation au démarrage | Confirmée |
| Service étudié | HTTP |
| Port étudié | TCP/8080 |
| Politique entrante | Refuser par défaut |
| Politique sortante | Autoriser par défaut |
| Journalisation | Activée — niveau faible |
| Filtrage IPv4 et IPv6 | Règles configurées |
| Accessibilité locale malgré une règle de refus | Confirmée |
| Efficacité du filtrage distant | Non évaluée |

L'analyse met en évidence l'importance de distinguer la configuration d'un pare-feu de son comportement effectif selon l'interface réseau, l'adresse de destination et le point d'origine des communications.

---

## 2. Environnement et périmètre d'analyse

### Architecture du laboratoire

```text
Machine hôte Windows
│
└── Oracle VirtualBox
    │
    └── Ubuntu Linux
        │
        ├── Pare-feu UFW
        ├── Nmap 7.98
        ├── curl
        │
        └── Interface de bouclage
            ├── 127.0.0.1
            └── Service HTTP : TCP/8080
```

### Configuration technique

| Composant | Configuration |
|---|---|
| Système hôte | Windows |
| Hyperviseur | Oracle VirtualBox |
| Système cible | Ubuntu Linux |
| Pare-feu | UFW |
| Outil de reconnaissance | Nmap 7.98 |
| Validation applicative | curl |
| Protocole étudié | TCP |
| Port analysé | 8080 |

### Périmètre autorisé

L'ensemble des manipulations est réalisé sur une machine virtuelle personnelle, dans un environnement contrôlé et autorisé.

- Aucun système tiers ciblé.
- Aucun réseau externe analysé.
- Aucune exploitation de vulnérabilité.
- Modification limitée aux règles de filtrage du laboratoire.

---

## 3. Méthodologie d'analyse

L'analyse suit une démarche comparative visant à confronter la configuration du pare-feu aux résultats des tests de connectivité.

```mermaid
flowchart TD
    A[Vérification du service HTTP] --> B[Scan réseau initial]
    B --> C[Configuration des règles UFW]
    C --> D[Activation du pare-feu]
    D --> E[Vérification des règles actives]
    E --> F[Configuration du refus TCP 8080]
    F --> G[Nouveau scan Nmap]
    G --> H[Analyse des écarts observés]
    H --> I[Recommandations de sécurisation]
```

### Outils et commandes utilisés

| Commande | Fonction |
|---|---|
| `curl` | Vérification du fonctionnement applicatif HTTP |
| `nmap -sT` | Analyse de l'accessibilité des ports TCP |
| `ufw allow` | Configuration d'une règle d'autorisation |
| `ufw enable` | Activation du pare-feu |
| `ufw status numbered` | Consultation des règles numérotées |
| `ufw status verbose` | Consultation détaillée de la configuration |

La commande exacte ayant conduit à la règle de refus finale n'est pas visible dans les captures. Son existence est néanmoins confirmée par l'état détaillé du pare-feu.

---

## 4. Exécution et résultats techniques

### 4.1. Vérification du service HTTP

Le fonctionnement du service HTTP est vérifié depuis la machine locale.

```bash
curl http://127.0.0.1:8080
```

Résultat obtenu :

```text
Laboire personnel TP07
```

La réponse obtenue confirme que le service HTTP est accessible sur l'adresse `127.0.0.1` et le port TCP 8080.

Un premier scan TCP est ensuite effectué.

```bash
nmap -sT -p 8080 127.0.0.11
```

Résultat obtenu :

```text
PORT     STATE  SERVICE
8080/tcp closed http-proxy
```

![Vérification du service HTTP et scan initial](images/tp07-test-initial.png)

#### Analyse de l'écart observé

Le service HTTP répond sur `127.0.0.1`, tandis que le scan Nmap cible `127.0.0.11`.

Bien que ces deux adresses appartiennent à la plage de bouclage IPv4 `127.0.0.0/8`, elles constituent deux adresses de destination distinctes.

Un service configuré pour écouter uniquement sur `127.0.0.1` n'est pas nécessairement accessible sur `127.0.0.11`.

Le résultat `closed` ne permet donc pas de conclure à un blocage par le pare-feu.

Cette observation souligne la nécessité de vérifier systématiquement les paramètres de ciblage avant d'interpréter les résultats d'un scan.

### 4.2. Configuration d'une règle d'autorisation

Une règle d'autorisation est configurée pour le port TCP 8080.

```bash
sudo ufw allow 8080/tcp
```

Résultat obtenu :

```text
Rules updated
Rules updated (v6)
```

La règle est configurée pour IPv4 et IPv6.

Le pare-feu est ensuite activé.

```bash
sudo ufw enable
```

Résultat obtenu :

```text
Firewall is active and enabled on system startup
```

![Configuration de la règle d'autorisation TCP 8080](images/tp07-regle-allow.png)

L'activation du pare-feu est effective et sa configuration est prévue pour être appliquée au démarrage du système.

### 4.3. Vérification des règles actives

La configuration du pare-feu est consultée à l'aide de la commande suivante :

```bash
sudo ufw status numbered
```

Résultat obtenu :

```text
Status: active

     To           Action      From
     --           ------      ----
[ 1] 8080/tcp     ALLOW IN    Anywhere
[ 2] 8080/tcp (v6) ALLOW IN   Anywhere (v6)
```

![Activation du pare-feu et vérification des règles](images/tp07-activation-ufw.png)

| Règle | Protocole | Action | Origine |
|---|---|---|---|
| 1 | IPv4 — TCP/8080 | Autoriser | Toute source IPv4 |
| 2 | IPv6 — TCP/8080 | Autoriser | Toute source IPv6 |

#### Analyse de sécurité

Les règles configurées autorisent les communications entrantes vers le port TCP 8080 sans restriction explicite de l'adresse source.

Dans un environnement de production, une telle autorisation doit être justifiée par un besoin opérationnel.

Lorsque le service est destiné à un ensemble limité d'utilisateurs ou de machines, une restriction par adresse source ou sous-réseau est préférable.

L'existence d'une règle d'autorisation ne signifie toutefois pas que le service est accessible depuis l'extérieur. Son adresse d'écoute, la configuration réseau et les autres mécanismes de filtrage doivent également être pris en compte.

### 4.4. Analyse de la politique de filtrage

La configuration détaillée du pare-feu est consultée après modification des règles.

```bash
sudo ufw status verbose
```

Résultat obtenu :

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To           Action      From
--           ------      ----
8080/tcp     DENY IN     Anywhere
8080/tcp (v6) DENY IN    Anywhere (v6)
```

| Paramètre | Configuration observée |
|---|---|
| État du pare-feu | Actif |
| Journalisation | Activée |
| Niveau de journalisation | Faible |
| Trafic entrant | Refusé par défaut |
| Trafic sortant | Autorisé par défaut |
| Gestion du trafic routé | Désactivée |
| TCP/8080 — IPv4 | Refus entrant |
| TCP/8080 — IPv6 | Refus entrant |

La politique entrante repose sur un principe de refus par défaut : les communications entrantes sont refusées sauf lorsqu'une règle applicable les autorise.

Des règles internes, notamment celles concernant l'interface de bouclage, peuvent cependant être évaluées avant les règles utilisateur.

### 4.5. Vérification du comportement après configuration du refus

Un nouveau scan TCP est réalisé sur l'adresse exacte utilisée par le service HTTP.

```bash
nmap -sT -p 8080 127.0.0.1
```

Résultat obtenu :

```text
PORT     STATE SERVICE
8080/tcp open  http-proxy
```

![Règle de refus UFW et résultat du scan local](images/tp07-regle-deny.png)

| Indicateur | Résultat |
|---|---|
| Pare-feu | Actif |
| Règle utilisateur | DENY IN |
| Adresse ciblée | 127.0.0.1 |
| Port | TCP/8080 |
| État observé | Open |
| Durée du scan | 0,06 seconde |

#### Analyse du comportement observé

Malgré la présence d'une règle de refus entrant sur le port TCP 8080, le scan Nmap indique que le port reste ouvert depuis l'adresse de bouclage.

Ce comportement est cohérent avec la configuration standard d'UFW, qui autorise normalement les communications locales sur l'interface `lo` avant l'évaluation des règles utilisateur.

Le trafic de bouclage permet notamment aux applications d'un même système de communiquer entre elles.

Le résultat observé ne constitue donc pas une preuve de dysfonctionnement du pare-feu ni de contournement de ses protections.

Une consultation des règles internes d'UFW et un test depuis une seconde machine seraient nécessaires pour confirmer précisément le mécanisme de filtrage appliqué.

Par ailleurs, l'appellation `http-proxy` affichée par Nmap correspond à une association habituelle du port 8080. En l'absence de détection de version, elle ne confirme pas la présence d'un serveur proxy.

---

## 5. Corrélation des résultats et analyse de sécurité

### 5.1. Synthèse des observations

| Test | Destination | Résultat |
|---|---|---|
| Vérification HTTP avec curl | 127.0.0.1:8080 | Service accessible |
| Premier scan Nmap | 127.0.0.11:8080 | Port fermé |
| Configuration ALLOW IN | TCP/8080 | Règle présente |
| Configuration DENY IN | TCP/8080 | Règle présente |
| Scan Nmap après refus | 127.0.0.1:8080 | Port ouvert |

Les résultats démontrent qu'une analyse de filtrage doit prendre en compte plusieurs paramètres :

- L'adresse IP de destination.
- L'interface réseau utilisée.
- L'adresse d'écoute du service.
- L'ordre d'évaluation des règles du pare-feu.
- L'origine locale ou distante des communications.

Les deux scans Nmap ne constituent pas une comparaison stricte avant/après, car ils ciblent des adresses différentes.

### 5.2. Distinction entre trafic local et trafic distant

```mermaid
flowchart TD
    A[Demande de connexion TCP 8080] --> B{Origine du trafic}
    B -->|Machine locale| C[Interface de bouclage]
    B -->|Machine distante| D[Interface réseau]
    C --> E[Règles internes de bouclage]
    E --> F[Service local accessible]
    D --> G[Évaluation du filtrage entrant]
    G --> H[Résultat à vérifier expérimentalement]
```

Ce schéma représente le fonctionnement attendu d'une configuration UFW standard. Seule l'accessibilité locale a été directement observée dans ce laboratoire.

### 5.3. Constats de sécurité

#### CONSTAT-01 — Autorisation initiale sans restriction de source

| Attribut | Évaluation |
|---|---|
| Catégorie | Contrôle des accès réseau |
| Classification | Informationnelle |
| Statut | Confirmé |

**Constat :** les règles initiales autorisent les communications entrantes sur le port TCP 8080 depuis toute adresse source IPv4 ou IPv6.

**Impact potentiel :** si un service écoute sur une interface accessible depuis un réseau, cette configuration peut augmenter sa surface d'exposition.

**Recommandation :** limiter les autorisations aux adresses sources et aux interfaces nécessaires.

#### CONSTAT-02 — Accessibilité locale malgré une règle de refus

| Attribut | Évaluation |
|---|---|
| Catégorie | Filtrage réseau |
| Classification | Informationnelle |
| Statut | Observation confirmée |

**Constat :** le port TCP 8080 reste accessible depuis `127.0.0.1` malgré la présence d'une règle utilisateur `DENY IN`.

**Interprétation :** le comportement est compatible avec les règles internes de gestion du trafic de bouclage d'UFW.

**Recommandation :** distinguer les tests locaux des tests distants lors de la validation d'une politique de filtrage.

#### CONSTAT-03 — Politique entrante restrictive

| Attribut | Évaluation |
|---|---|
| Catégorie | Durcissement des systèmes |
| Classification | Mesure favorable |
| Statut | Configuration confirmée |

**Constat :** la politique entrante par défaut est configurée sur `deny`.

**Intérêt :** cette approche contribue à limiter les communications entrantes non explicitement autorisées.

**Recommandation :** maintenir une politique restrictive et documenter les exceptions nécessaires au fonctionnement des services.

#### CONSTAT-04 — Écart dans le ciblage initial

| Attribut | Évaluation |
|---|---|
| Catégorie | Fiabilité des tests |
| Classification | Point de vigilance méthodologique |
| Statut | Identifié |

**Constat :** le premier scan cible `127.0.0.11`, alors que la vérification applicative cible `127.0.0.1`.

**Impact :** une différence d'adresse de destination peut conduire à une interprétation incorrecte de l'état d'un port.

**Recommandation :** conserver des paramètres de ciblage identiques lors des tests comparatifs et vérifier les adresses d'écoute avec les outils système.

---

## 6. Recommandations de sécurisation

| Identifiant | Recommandation | Priorité indicative |
|---|---|---|
| REC-01 | Maintenir une politique entrante restrictive | Haute |
| REC-02 | Limiter les autorisations aux sources nécessaires | Haute |
| REC-03 | Vérifier les interfaces d'écoute des services | Haute |
| REC-04 | Contrôler les règles IPv4 et IPv6 | Haute |
| REC-05 | Valider le filtrage depuis une machine distante autorisée | Haute |
| REC-06 | Examiner régulièrement les journaux du pare-feu | Moyenne |
| REC-07 | Supprimer les règles et services inutilisés | Moyenne |
| REC-08 | Documenter les modifications de configuration | Moyenne |

Ces recommandations constituent des mesures générales de durcissement et de contrôle de configuration. Elles ne correspondent pas à des vulnérabilités confirmées.

### Vérifications techniques complémentaires proposées

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show raw
ss -tlnp
```

Ces commandes permettent notamment d'examiner les règles du pare-feu et de vérifier les services en écoute.

L'analyse des événements UFW pourrait également être approfondie avec les journaux système, selon la configuration de journalisation disponible.

Ces vérifications complémentaires ne sont pas présentées comme ayant déjà été réalisées.

---

## 7. Limites et perspectives d'amélioration

L'ensemble des tests réseau documentés a été réalisé depuis la machine locale.

Cette approche permet d'observer le comportement du trafic de bouclage, mais ne permet pas de confirmer l'efficacité du filtrage depuis un réseau distant.

### État de validation

- [x] Vérification du fonctionnement du service HTTP.
- [x] Configuration d'une règle d'autorisation.
- [x] Activation du pare-feu UFW.
- [x] Vérification des règles IPv4 et IPv6.
- [x] Observation d'une règle de refus.
- [x] Analyse de la politique de filtrage par défaut.
- [x] Vérification de l'accessibilité locale avec Nmap.
- [x] Identification d'un écart de ciblage.


### Perspectives d'évolution

Les prochaines étapes consistent à mettre en place un environnement réseau isolé comprenant deux machines virtuelles afin de distinguer les communications locales des communications distantes.

Cette extension permettrait de comparer les états des ports avant et après l'application des règles de filtrage, en conservant une adresse de destination identique.

L'analyse pourrait également être enrichie par une capture Wireshark et une étude des événements enregistrés par le pare-feu.

---

## 8. Conclusion

Cette étude met en évidence la nécessité de confronter la configuration d'un pare-feu à des observations techniques réalisées dans un périmètre clairement défini.

La configuration d'UFW a permis d'étudier les règles d'autorisation et de refus, les politiques de filtrage par défaut et la gestion des communications IPv4 et IPv6.

Les résultats obtenus avec Nmap démontrent également qu'une règle de refus entrant ne suffit pas à conclure qu'un service est inaccessible dans tous les contextes réseau.

L'identification d'un écart de ciblage et l'analyse du comportement du trafic de bouclage soulignent l'importance de la rigueur méthodologique lors d'un audit de configuration.

Cette démarche constitue une base pour les activités de durcissement des systèmes Linux, de contrôle des accès réseau, de diagnostic des incidents et de sécurisation des infrastructures.

---

## Références techniques complémentaires

- [Ubuntu — Configuration du pare-feu](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Ubuntu — Manuel UFW](https://manpages.ubuntu.com/manpages/noble/man8/ufw.8.html)
- [Ubuntu — Manuel de configuration UFW](https://manpages.ubuntu.com/manpages/noble/man8/ufw-framework.8.html)
- [Nmap — Guide de référence](https://nmap.org/book/man.html)
- [Nmap — Principes du scan de ports](https://nmap.org/book/man-port-scanning-basics.html)
- [Linux — Manuel de la commande ss](https://man7.org/linux/man-pages/man8/ss.8.html)
- [RFC 1122 — Exigences relatives aux communications des hôtes Internet](https://www.rfc-editor.org/rfc/rfc1122.html)

---



Sécurité des infrastructures · Administration systèmes et réseaux · Sécurité offensive et défensive