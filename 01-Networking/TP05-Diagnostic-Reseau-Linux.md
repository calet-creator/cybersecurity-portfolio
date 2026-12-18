# TP05 — Diagnostic réseau sous Linux

## 1. Introduction

Dans le cadre de mon laboratoire personnel de cybersécurité, en complément de ma formation en Bachelor Cybersécurité à l'ESGI Paris, j'ai réalisé un diagnostic réseau sous Linux afin d'approfondir ma compréhension des interfaces réseau, de l'adressage IP, du routage et des services réseau locaux.

Ce laboratoire s'inscrit dans une démarche de développement de compétences pratiques en administration systèmes et réseaux, en diagnostic d'incidents et en cybersécurité.

Il constitue également une application des connaissances acquises lors des précédents travaux pratiques consacrés à l'analyse du trafic DNS et ICMP et au subnetting IPv4.

## 2. Objectifs du TP

- Identifier les interfaces réseau d'un système Linux.
- Analyser la configuration IPv4 et IPv6.
- Déterminer les caractéristiques d'un sous-réseau.
- Identifier la passerelle par défaut.
- Comprendre et interpréter une table de routage.
- Vérifier le fonctionnement de l'interface loopback.
- Identifier les sockets TCP et UDP.
- Analyser la surface d'exposition réseau d'un système.
- Appliquer une méthodologie de diagnostic réseau.

## 3. Environnement technique

| Composant | Configuration |
|---|---|
| Système hôte | Windows |
| Hyperviseur | Oracle VirtualBox |
| Système invité | Ubuntu Linux |
| Mode réseau | NAT |
| Interface réseau | enp0s3 |
| Adresse IPv4 | 10.0.2.15/24 |
| Passerelle par défaut | 10.0.2.2 |
| Attribution IP | DHCP |
| Outils utilisés | ip, ping, ss |
| Documentation | Markdown, Git, GitHub |

### Périmètre et confidentialité

L'ensemble des manipulations a été réalisé dans mon propre environnement virtualisé, dans un cadre pédagogique et autorisé.

Les adresses MAC et IPv6 de l'interface réseau virtuelle ont été volontairement anonymisées avant publication afin de respecter les bonnes pratiques de sécurité et de confidentialité.

Les adresses IPv4 privées ont été conservées pour permettre la compréhension des résultats techniques.

## 4. Analyse des interfaces réseau

### 4.1. Commande utilisée

```bash
ip addr
```

La commande `ip addr` permet d'afficher les interfaces réseau disponibles sur un système Linux ainsi que leurs caractéristiques :

- État des interfaces.
- Adresses IPv4 et IPv6.
- Adresses MAC.
- Préfixes réseau.
- Adresses de broadcast.
- MTU (Maximum Transmission Unit).

### 4.2. Capture d'écran

![Configuration des interfaces réseau](images/tp05-ip-addr.png)

*Figure 1 — Analyse des interfaces réseau sous Ubuntu. Les adresses MAC et IPv6 de l'interface virtuelle ont été anonymisées.*

### 4.3. Résultats obtenus

| Paramètre | Valeur |
|---|---|
| Interface réseau virtuelle | enp0s3 |
| État | UP |
| Adresse MAC | Anonymisée |
| Adresse IPv4 | 10.0.2.15 |
| Préfixe CIDR | /24 |
| Adresse de broadcast | 10.0.2.255 |
| MTU | 1500 octets |
| Attribution IPv4 | Dynamique |
| Adresse IPv6 ULA | Anonymisée |
| Adresse IPv6 link-local | Anonymisée |

### 4.4. Interprétation

L'interface `enp0s3` correspond à la carte réseau virtuelle utilisée par Ubuntu pour communiquer avec son environnement réseau.

Son état `UP` indique qu'elle est activée.

L'adresse IPv4 10.0.2.15 est une adresse privée attribuée dynamiquement dans l'environnement NAT de VirtualBox.

La présence d'adresses IPv6 de type ULA (Unique Local Address) et link-local indique également une configuration IPv6 sur cette interface.

### 4.5. Interface loopback

L'interface `lo` possède les caractéristiques suivantes :

| Paramètre | Valeur |
|---|---|
| Interface | lo |
| Adresse IPv4 | 127.0.0.1/8 |
| Adresse IPv6 | ::1/128 |
| MTU | 65536 octets |

L'interface loopback permet au système de communiquer avec lui-même sans utiliser une interface réseau externe.

Elle est notamment utilisée par les applications et services locaux.

## 5. Analyse du sous-réseau IPv4

À partir de l'adresse IPv4 10.0.2.15/24, les caractéristiques du sous-réseau peuvent être déterminées en appliquant les principes du subnetting.

### 5.1. Résultats des calculs

| Paramètre | Résultat |
|---|---|
| Adresse IPv4 | 10.0.2.15 |
| Préfixe CIDR | /24 |
| Masque de sous-réseau | 255.255.255.0 |
| Adresse réseau | 10.0.2.0 |
| Adresse de broadcast | 10.0.2.255 |
| Première adresse utilisable | 10.0.2.1 |
| Dernière adresse utilisable | 10.0.2.254 |
| Nombre de bits réseau | 24 |
| Nombre de bits hôtes | 8 |
| Nombre total d'adresses | 256 |
| Nombre d'adresses utilisables | 254 |

### 5.2. Méthode de calcul

Une adresse IPv4 est composée de 32 bits.

Nombre de bits hôtes :

```text
32 - 24 = 8 bits
```

Nombre total d'adresses :

```text
2^8 = 256 adresses
```

Nombre d'adresses utilisables :

```text
256 - 2 = 254 adresses
```

Les deux adresses réservées correspondent à l'adresse réseau et à l'adresse de broadcast.

### 5.3. Interprétation

La machine virtuelle appartient au sous-réseau 10.0.2.0/24.

Son adresse IPv4 et celle de sa passerelle appartiennent au même sous-réseau.

Cette analyse constitue une application pratique des connaissances développées lors du TP04 consacré au subnetting IPv4.

## 6. Analyse de la table de routage

### 6.1. Commandes utilisées

```bash
ip -br addr
```

Cette commande affiche une version synthétique de la configuration des interfaces réseau.

```bash
ip route
```

Cette commande permet de consulter la table de routage IPv4 du système et d'identifier les chemins utilisés pour transmettre les paquets réseau.

### 6.2. Capture d'écran

![Table de routage et test ICMP](images/tp05-routage-ping.png)

*Figure 2 — Configuration IP, table de routage et test de connectivité locale. Les adresses IPv6 de l'interface virtuelle ont été anonymisées.*

### 6.3. Résultats obtenus

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100

10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
```

### 6.4. Interprétation de la table de routage

| Élément | Signification |
|---|---|
| default | Route par défaut |
| via 10.0.2.2 | Adresse de la passerelle |
| dev enp0s3 | Interface réseau utilisée |
| proto dhcp | Route obtenue via DHCP |
| proto kernel | Route installée par le noyau |
| src 10.0.2.15 | Adresse source privilégiée |
| metric 100 | Métrique de la route |
| scope link | Réseau directement accessible |

Deux routes principales sont observées :

**Route locale :**

```text
10.0.2.0/24
```

Les communications destinées à ce sous-réseau peuvent être transmises directement via l'interface `enp0s3`.

**Route par défaut :**

```text
default via 10.0.2.2
```

En l'absence de route plus spécifique, les communications destinées à d'autres réseaux sont transmises à la passerelle par défaut.

## 7. Test de connectivité locale avec ICMP

### 7.1. Commande utilisée

```bash
ping -c 4 127.0.0.1
```

La commande `ping` utilise le protocole ICMP (Internet Control Message Protocol) pour vérifier l'accessibilité d'une destination IP.

L'option `-c 4` limite le nombre de requêtes envoyées à quatre.

### 7.2. Résultats obtenus

| Indicateur | Résultat |
|---|---|
| Destination | 127.0.0.1 |
| Paquets transmis | 4 |
| Paquets reçus | 4 |
| Perte de paquets | 0 % |
| TTL | 64 |
| Temps de réponse minimal observé | 0,050 ms |
| Temps de réponse maximal observé | 0,072 ms |
| Temps de réponse moyen calculé | 0,065 ms |

Temps de réponse individuels observés :

```text
icmp_seq=1 : 0.050 ms
icmp_seq=2 : 0.071 ms
icmp_seq=3 : 0.068 ms
icmp_seq=4 : 0.072 ms
```

### 7.3. Interprétation

Les quatre requêtes ICMP Echo Request ont reçu une réponse ICMP Echo Reply.

Aucune perte de paquets n'a été observée.

Ce résultat confirme le fonctionnement de la communication IP locale via l'interface loopback.

Cependant, ce test ne permet pas à lui seul de confirmer :

- L'accessibilité de la passerelle par défaut.
- Le fonctionnement de la résolution DNS.
- La connectivité Internet.
- L'accessibilité des autres équipements réseau.

Des tests complémentaires sont nécessaires pour valider ces éléments.

## 8. Analyse des ports et des sockets réseau

### 8.1. Commande utilisée

```bash
ss -tuln
```

La commande `ss` (Socket Statistics) permet d'afficher et d'analyser les sockets réseau d'un système Linux.

| Option | Fonction |
|---|---|
| -t | Afficher les sockets TCP |
| -u | Afficher les sockets UDP |
| -l | Afficher les sockets en écoute |
| -n | Afficher les adresses et ports sous forme numérique |

### 8.2. Capture d'écran

![Analyse des sockets réseau](images/tp05-ss-ports.png)

*Figure 3 — Identification des sockets TCP et UDP sous Linux.*

### 8.3. Ports observés

| Port | Protocole | Service généralement associé |
|---|---|---|
| 53 | TCP / UDP | DNS |
| 323 | UDP | Chrony — contrôle de la synchronisation horaire |
| 631 | TCP | IPP / CUPS — impression |
| 5353 | UDP | mDNS — découverte et résolution de noms locale |

Les services mentionnés correspondent aux usages habituels de ces ports.

L'identification exacte des processus associés nécessite une vérification complémentaire.

### 8.4. Analyse des états des sockets

**LISTEN**

Indique qu'une socket TCP est en attente de connexions entrantes.

**UNCONN**

Indique qu'une socket n'est pas connectée à un correspondant spécifique. Cet état est courant pour les sockets UDP.

### 8.5. Analyse des adresses d'écoute

| Adresse | Signification |
|---|---|
| 127.0.0.1 | Adresse loopback IPv4 |
| 127.0.0.53 | Adresse locale généralement utilisée par systemd-resolved |
| 127.0.0.54 | Adresse locale généralement utilisée par le proxy DNS de systemd-resolved |
| 0.0.0.0 | Toutes les interfaces IPv4 locales |
| [::1] | Adresse loopback IPv6 |
| [::] | Toutes les interfaces IPv6 locales |

### 8.6. Analyse de l'exposition réseau

| Port | Adresse d'écoute observée | Portée de l'écoute |
|---|---|---|
| 53 | 127.0.0.53 et 127.0.0.54 | Locale |
| 323 | 127.0.0.1 et ::1 | Locale |
| 631 | 127.0.0.1 et ::1 | Locale |
| 5353 | 0.0.0.0 et :: | Toutes les interfaces correspondantes |

Les services associés aux ports 53, 323 et 631 sont liés à des adresses loopback dans les résultats observés.

Le port UDP 5353 est associé à des adresses d'écoute génériques IPv4 et IPv6.

Ce dernier constitue donc un point de vigilance dans l'analyse de la surface d'exposition réseau.

Une écoute sur toutes les interfaces ne signifie cependant pas qu'un service est directement accessible depuis Internet. Son accessibilité dépend également du pare-feu, du routage et de la configuration de l'environnement virtualisé.

## 9. Analyse de sécurité

L'identification des ports et des services réseau constitue une étape fondamentale dans l'évaluation de la surface d'exposition d'un système informatique.

Un service réseau inutile, obsolète ou mal configuré peut augmenter la surface d'attaque.

### 9.1. Points de vigilance

| Risque potentiel | Conséquence possible |
|---|---|
| Services inutiles | Augmentation de la surface d'attaque |
| Écoute sur toutes les interfaces | Exposition réseau non nécessaire |
| Services non mis à jour | Exploitation de vulnérabilités connues |
| Pare-feu mal configuré | Accès réseau non autorisés |
| Mauvaise configuration réseau | Dysfonctionnements ou exposition involontaire |

### 9.2. Distinction entre exposition et vulnérabilité

La présence d'un port en écoute ne constitue pas automatiquement une vulnérabilité.

Une analyse de sécurité complète nécessite notamment :

- L'identification du service.
- L'identification de sa version.
- L'analyse de sa configuration.
- La vérification de son accessibilité.
- La recherche de vulnérabilités connues.
- L'évaluation du besoin opérationnel.

Aucune vulnérabilité exploitable n'a été démontrée dans le cadre de ce TP.

## 10. Recommandations et vérifications complémentaires

### 10.1. Identifier les processus associés aux ports

```bash
sudo ss -tulnp
```

L'option `-p` permet d'afficher les informations relatives aux processus associés aux sockets.

### 10.2. Identifier les services actifs

```bash
systemctl list-units --type=service --state=running
```

Cette commande permet de consulter les services systemd actuellement en cours d'exécution.

### 10.3. Vérifier la configuration du pare-feu

```bash
sudo ufw status verbose
```

Cette commande permet de consulter l'état et la configuration du pare-feu UFW, lorsqu'il est installé.

### 10.4. Tester la connectivité vers la passerelle

```bash
ping -c 4 10.0.2.2
```

Ce test permet de vérifier si la passerelle répond aux requêtes ICMP.

### 10.5. Vérifier la résolution DNS

```bash
getent hosts example.com
```

Cette commande permet de vérifier la résolution d'un nom d'hôte à travers les mécanismes de résolution configurés sur le système.

### 10.6. Bonnes pratiques de durcissement

- Identifier et désactiver les services inutiles après vérification de leur rôle.
- Maintenir les systèmes et logiciels à jour.
- Limiter l'exposition des services réseau.
- Appliquer le principe du moindre privilège.
- Configurer des règles de filtrage adaptées.
- Documenter les configurations et les modifications réalisées.

Les commandes complémentaires présentées dans cette section constituent des pistes d'approfondissement. Leurs résultats ne sont pas documentés dans les captures disponibles pour ce TP.

## 11. Méthodologie de diagnostic réseau

Ce laboratoire permet de structurer une démarche de diagnostic réseau sous Linux.

| Étape | Action | Outil |
|---|---|---|
| 1 | Identifier les interfaces réseau | ip addr |
| 2 | Vérifier l'adressage IP | ip -br addr |
| 3 | Déterminer le sous-réseau | Calcul CIDR |
| 4 | Identifier la passerelle | ip route |
| 5 | Tester la communication locale | ping 127.0.0.1 |
| 6 | Tester la passerelle | ping |
| 7 | Vérifier la résolution DNS | getent hosts |
| 8 | Identifier les sockets réseau | ss -tuln |
| 9 | Identifier les processus | ss -tulnp |
| 10 | Vérifier le filtrage réseau | ufw status |

Cette méthodologie permet de procéder progressivement, en distinguant les problèmes de configuration locale, de routage, de connectivité, de résolution DNS et de services réseau.

## 12. Applications professionnelles

Les connaissances développées dans ce laboratoire peuvent être mobilisées dans plusieurs domaines de la cybersécurité et de l'informatique :

- Administration systèmes et réseaux.
- Support et diagnostic d'incidents.
- Administration d'infrastructures sécurisées.
- Analyse de la surface d'exposition.
- Durcissement des systèmes Linux.
- Investigation technique en environnement SOC.
- Reconnaissance réseau dans le cadre d'audits autorisés.
- Documentation et reporting technique.

## 13. Compétences développées

| Domaine | Compétence |
|---|---|
| Administration Linux | Utilisation des commandes de diagnostic réseau |
| Réseaux | Analyse des interfaces IPv4 et IPv6 |
| Subnetting | Calcul des caractéristiques d'un sous-réseau |
| Routage | Interprétation d'une table de routage |
| TCP/IP | Compréhension des sockets TCP et UDP |
| ICMP | Vérification de la communication IP locale |
| Sécurité réseau | Analyse des adresses d'écoute |
| Cybersécurité | Identification de la surface d'exposition potentielle |
| Virtualisation | Analyse d'un environnement VirtualBox en NAT |
| Confidentialité | Anonymisation des informations d'identification réseau |
| Documentation | Rédaction de rapports techniques avec preuves visuelles |

## 14. Bilan du TP

| Objectif | Résultat |
|---|---|
| Identification des interfaces réseau | Validé |
| Analyse de la configuration IPv4 et IPv6 | Validé |
| Calcul des caractéristiques du sous-réseau | Validé par les calculs présentés |
| Identification de la passerelle | Validé |
| Interprétation de la table de routage | Validé |
| Test ICMP loopback | Validé |
| Identification des sockets TCP et UDP | Validé |
| Test de connectivité vers la passerelle | Non documenté |
| Vérification de la résolution DNS | Non documenté |
| Identification exacte des processus | À approfondir |

Les résultats observés permettent de confirmer le fonctionnement de la communication IP locale et d'analyser la configuration réseau ainsi que les sockets de la machine virtuelle.

Des vérifications complémentaires restent nécessaires pour établir un diagnostic complet de la connectivité externe et de l'exposition effective des services.

## 15. Conclusion

Ce laboratoire m'a permis d'approfondir ma compréhension du fonctionnement réseau d'un système Linux et de mettre en pratique une méthodologie de diagnostic.

L'utilisation des commandes `ip`, `ping` et `ss` m'a permis d'analyser les interfaces réseau, l'adressage IP, la table de routage, la communication locale et les sockets TCP et UDP.

L'analyse des adresses d'écoute m'a également permis de mieux comprendre la distinction entre un service local et un service potentiellement exposé sur le réseau.

Une attention particulière a été portée à la confidentialité des informations techniques lors de la publication des captures d'écran.

Ce TP constitue une base pour la poursuite de mes travaux en administration sécurisée, en reconnaissance réseau, en analyse de vulnérabilités et en sécurité opérationnelle.

## 16. Références techniques complémentaires

- [Documentation Linux — ip](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Documentation Linux — ss](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Documentation Linux — ping](https://man7.org/linux/man-pages/man8/ping.8.html)
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4193 — Unique Local IPv6 Unicast Addresses](https://www.rfc-editor.org/rfc/rfc4193)

---

**Auteur :** Christian Alet

**Formation :** Bachelor 3 Cybersécurité — ESGI Paris

**Projet :** Laboratoire personnel de cybersécurité

**Date :** Décembre 2026