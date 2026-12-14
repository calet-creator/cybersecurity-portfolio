# TP03 — Analyse de trafic réseau DNS et ICMP avec Wireshark

## 1. Présentation du projet

- **Formation :** Bachelor 3 Cybersécurité
- **Programme :** Semaine 1 — Jour 2
- **Domaine :** Réseaux et analyse de trafic
- **Niveau :** Débutant
- **Environnement :** Laboratoire personnel autorisé
- **Outils :** Ubuntu, VirtualBox, Wireshark

## 2. Objectifs

Ce travail pratique a pour objectif de comprendre le fonctionnement des protocoles DNS et ICMP à travers la capture et l'analyse de paquets réseau.

Les objectifs sont les suivants :

- Identifier la configuration réseau d'une machine Linux.
- Vérifier la connectivité avec une passerelle.
- Installer et utiliser Wireshark sous Linux.
- Capturer et filtrer le trafic réseau.
- Analyser les requêtes et réponses ICMP.
- Comprendre le mécanisme de résolution DNS.
- Identifier les enregistrements DNS de type A et AAAA.
- Mettre en relation les protocoles observés avec le modèle OSI.

## 3. Environnement technique

| Composant | Configuration |
|---|---|
| Système hôte | Windows |
| Hyperviseur | Oracle VirtualBox |
| Machine virtuelle | Ubuntu |
| Interface réseau | enp0s3 |
| Adresse IPv4 | 10.0.2.15/24 |
| Masque de sous-réseau | 255.255.255.0 |
| Passerelle par défaut | 10.0.2.2 |
| Réseau | 10.0.2.0/24 |
| Attribution IP | DHCP |
| Résolveur DNS local | 127.0.0.53 |
| Serveur DNS réseau observé | 192.168.1.1 |
| Analyseur réseau | Wireshark |

La configuration observée est cohérente avec le mode NAT de VirtualBox.

## 4. Identification de la configuration réseau

Les commandes suivantes ont été exécutées dans le terminal Ubuntu :

```bash
ip -br addr
ip route
```

Résultat de la table de routage :

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
```

Ces commandes ont permis d'identifier l'interface réseau active, l'adresse IPv4 de la machine virtuelle et sa passerelle par défaut.

## 5. Installation et configuration de Wireshark

Wireshark a été installé directement dans la machine virtuelle Ubuntu afin d'observer son trafic réseau avant la traduction d'adresses NAT.

La procédure d'installation proposée était :

```bash
sudo apt update
sudo apt install wireshark -y
sudo usermod -aG wireshark "$USER"
```

Wireshark a ensuite été lancé et l'interface `enp0s3` sélectionnée pour effectuer la capture.

## 6. Analyse du protocole ICMP

### 6.1. Test de connectivité

La commande suivante a été utilisée pour tester la communication avec la passerelle :

```bash
ping -c 4 10.0.2.2
```

### 6.2. Résultats obtenus

| Indicateur | Résultat |
|---|---|
| Requêtes envoyées | 4 |
| Réponses reçues | 4 |
| Perte de paquets | 0 % |
| Temps de réponse moyen | Environ 0,99 ms |
| Connectivité avec la passerelle | Fonctionnelle |

### 6.3. Filtrage Wireshark

Le filtre d'affichage suivant a été utilisé :

```text
icmp
```

Huit paquets ICMP ont été identifiés :

| Paquet | Type de message |
|---|---|
| 165 | Echo Request |
| 166 | Echo Reply |
| 167 | Echo Request |
| 168 | Echo Reply |
| 169 | Echo Request |
| 170 | Echo Reply |
| 171 | Echo Request |
| 172 | Echo Reply |

### 6.4. Analyse détaillée du paquet 165

| Champ | Valeur |
|---|---|
| Adresse source | 10.0.2.15 |
| Adresse destination | 10.0.2.2 |
| Type ICMP | 8 — Echo Request |
| Code | 0 |
| Checksum | 0x18fd |
| État du Checksum | Correct |
| Identifiant (BE) | 11746 |
| Numéro de séquence (BE) | 1 |
| Taille de la trame | 98 octets |
| Paquet de réponse associé | 166 |

### 6.5. Interprétation

La machine virtuelle envoie une requête ICMP Echo Request à sa passerelle, qui retourne une réponse Echo Reply.

ICMP appartient à la couche réseau du modèle OSI. Contrairement à TCP et UDP, il n'utilise pas de ports.

Les résultats obtenus confirment que la communication entre la machine virtuelle et sa passerelle fonctionne correctement.

## 7. Analyse du protocole DNS

### 7.1. Résolution d'un nom de domaine

La commande suivante a été exécutée :

```bash
nslookup example.com
```

Le résolveur DNS local utilisé par Ubuntu était `127.0.0.53`, sur le port 53.

### 7.2. Résultats de la résolution DNS

| Type d'enregistrement | Adresse obtenue |
|---|---|
| A — IPv4 | 104.20.23.154 |
| A — IPv4 | 172.66.147.243 |
| AAAA — IPv6 | 2606:4700:10::6814:179a |
| AAAA — IPv6 | 2606:4700:10::ac42:93f3 |

Ces adresses correspondent aux résultats observés au moment du TP et peuvent évoluer.

### 7.3. Filtrage du trafic DNS

Les filtres Wireshark suivants ont été utilisés :

```text
dns
```

```text
dns.qry.name == "example.com"
```

Sur les 265 paquets capturés, quatre correspondaient au filtre spécifique au domaine étudié.

| Paquet | Description | Transaction ID |
|---|---|---|
| 199 | Requête DNS de type A | 0xef2f |
| 200 | Réponse DNS de type A | 0xef2f |
| 201 | Requête DNS de type AAAA | 0x56ee |
| 202 | Réponse DNS de type AAAA | 0x56ee |

### 7.4. Analyse de la réponse DNS IPv4 — Paquet 200

| Champ | Valeur |
|---|---|
| Adresse source | 192.168.1.1 |
| Adresse destination | 10.0.2.15 |
| Transport | UDP |
| Port source | 53 |
| Port destination | 35689 |
| Transaction ID | 0xef2f |
| Flags | 0x8180 |
| Statut | No error |
| Nombre de réponses | 2 |
| Taille de la trame | 114 octets |
| Temps de réponse | Environ 72,34 ms |

La réponse contient deux enregistrements de type A. Le Transaction ID permet, avec les autres caractéristiques de l'échange, d'associer la requête à sa réponse.

### 7.5. Analyse de la réponse DNS IPv6 — Paquet 202

| Champ | Valeur |
|---|---|
| Adresse source | 192.168.1.1 |
| Adresse destination | 10.0.2.15 |
| Transport | UDP |
| Port source | 53 |
| Port destination | 60533 |
| Transaction ID | 0x56ee |
| Statut | No error |
| Nombre de réponses | 2 |
| Taille de la trame | 138 octets |

La réponse contient deux enregistrements de type AAAA.

L'analyse montre également qu'un échange DNS transporté par IPv4 peut retourner des adresses IPv6.

## 8. Correspondance avec le modèle OSI

| Couche OSI | Protocole observé | Fonction |
|---|---|---|
| 7 — Application | DNS | Résolution de noms |
| 4 — Transport | UDP | Transport des messages DNS |
| 3 — Réseau | IPv4 et ICMP | Adressage et diagnostic réseau |
| 2 — Liaison de données | Ethernet II | Transmission des trames |

## 9. Difficultés rencontrées et solutions

### Identification de l'adresse IP

**Problème :** difficulté à identifier l'adresse IPv4 dans la table de routage.

**Solution :** utilisation de la commande `ip -br addr` et identification du champ `src` dans la commande `ip route`.

### Capture du trafic de la machine virtuelle

**Problème :** Wireshark était initialement installé uniquement sur Windows.

**Solution :** installation de Wireshark directement sur Ubuntu pour observer le trafic de la machine virtuelle.

### Exécution des commandes

**Problème :** le terminal utilisé pour lancer Wireshark était occupé par l'application.

**Solution :** ouverture d'un deuxième terminal pour exécuter les commandes réseau pendant la capture.

### Filtrage des paquets

**Problème :** des paquets NTP et ARP restaient visibles malgré la saisie du filtre.

**Solution :** application effective du filtre avec la touche Entrée, puis utilisation de filtres spécifiques aux protocoles étudiés.

## 10. Intérêt en cybersécurité

Les compétences travaillées dans ce laboratoire sont applicables à plusieurs activités de cybersécurité :

- Analyse de trafic réseau dans un SOC.
- Diagnostic des incidents de connectivité.
- Identification des communications DNS.
- Investigation de communications réseau inhabituelles.
- Analyse des protocoles lors de tests d'intrusion autorisés.
- Compréhension des échanges entre clients et serveurs.

Ce TP porte sur du trafic réseau normal et ne constitue pas une simulation d'attaque.

## 11. Compétences développées

- Administration réseau Linux.
- Utilisation de Wireshark.
- Capture et filtrage de paquets.
- Analyse des protocoles DNS et ICMP.
- Compréhension des enregistrements DNS A et AAAA.
- Identification des ports réseau.
- Application pratique du modèle OSI.
- Diagnostic et résolution de problèmes techniques.
- Documentation technique.

## 12. Confidentialité et cadre légal

Toutes les manipulations ont été réalisées dans un environnement personnel autorisé.

La capture réseau complète n'est pas publiée dans ce dépôt afin d'éviter l'exposition d'informations réseau sans rapport avec le laboratoire.

## 13. Conclusion

Ce travail pratique m'a permis de comprendre concrètement le fonctionnement des protocoles DNS et ICMP en observant les échanges réseau de ma machine virtuelle Ubuntu.

J'ai réussi à vérifier la connectivité avec ma passerelle, à résoudre un nom de domaine, à capturer les paquets correspondants et à interpréter leurs principaux champs.

Ce laboratoire constitue une première expérience pratique en analyse de trafic réseau et une base pour poursuivre mon apprentissage de la cybersécurité offensive et défensive.

## 14. Ressources

- Wireshark : https://www.wireshark.org/
- Ubuntu : https://ubuntu.com/
- VirtualBox : https://www.virtualbox.org/
- RFC 792 — ICMP : https://www.rfc-editor.org/rfc/rfc792
- RFC 1035 — DNS : https://www.rfc-editor.org/rfc/rfc1035
- RFC 3596 — DNS et IPv6 : https://www.rfc-editor.org/rfc/rfc3596

---

*Projet réalisé dans le cadre de ma formation Bachelor 3 Cybersécurité et de la constitution de mon portfolio technique.*
