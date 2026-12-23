# Filtrage réseau et contrôle des accès avec les ACL Cisco

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9)
![Network Security](https://img.shields.io/badge/Network-Security-blue)
![ACL](https://img.shields.io/badge/Access_Control-ACL-green)
![Packet Tracer](https://img.shields.io/badge/Lab-Packet_Tracer-orange)

**Domaines :** sécurité des infrastructures, administration réseau, contrôle des accès, troubleshooting.

## 1. Synthèse

Ce laboratoire porte sur la mise en œuvre d'une politique de filtrage réseau au sein d'une infrastructure Cisco simulée.

L'objectif consiste à contrôler les communications entre deux sous-réseaux IPv4 à l'aide d'une liste de contrôle d'accès standard (ACL), tout en maintenant la disponibilité des communications autorisées.

L'expérimentation repose sur une comparaison des communications avant et après application du filtrage, complétée par une procédure de retrait et de réactivation de la règle de sécurité.

### Résultats principaux

- Configuration d'une infrastructure composée de deux réseaux IPv4.
- Mise en service des interfaces du routeur Cisco.
- Diagnostic et résolution d'un problème de liaison réseau.
- Validation du routage inter-réseaux.
- Mise en œuvre d'un filtrage sélectif par adresse IP source.
- Vérification des compteurs de correspondance de l'ACL.
- Validation du rétablissement de la connectivité après retrait du filtrage.
- Réactivation et sauvegarde de la configuration de sécurité.

## 2. Environnement technique

| Composant | Description |
|---|---|
| Système hôte | Windows |
| Virtualisation | Oracle VirtualBox |
| Système invité | Ubuntu |
| Simulateur | Cisco Packet Tracer |
| Routeur | Cisco 2911 |
| Commutateurs | 2 Cisco 2960-24TT |
| Terminaux | 3 PC-PT |
| Protocoles | IPv4, Ethernet, ARP, ICMP |
| Mécanisme de sécurité | ACL standard IPv4 |
| Interface d'administration | Cisco IOS CLI |

### 2.1. Topologie réseau

![Topologie initiale de l'infrastructure](images/tp08-topologie.png)

*Figure 1 — Infrastructure simulée avant mise en service complète des interfaces.*

L'infrastructure est constituée de deux réseaux locaux interconnectés par un routeur Cisco 2911.

```mermaid
flowchart TD
    R1["R1 - Cisco 2911"]
    SW1["SW1 - Cisco 2960"]
    SW2["SW2 - Cisco 2960"]
    PC1["PC1 - 192.168.10.10"]
    PC2["PC2 - 192.168.10.20"]
    PC3["PC3 - 192.168.20.10"]

    R1 ---|"G0/0 - 192.168.10.1"| SW1
    R1 ---|"G0/1 - 192.168.20.1"| SW2
    SW1 --- PC1
    SW1 --- PC2
    SW2 --- PC3
```

### 2.2. Plan d'adressage IPv4

| Équipement | Interface | Adresse IPv4 | Préfixe | Passerelle |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | /24 | — |
| R1 | G0/1 | 192.168.20.1 | /24 | — |
| PC1 | FastEthernet0 | 192.168.10.10 | /24 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.10.20 | /24 | 192.168.10.1 |
| PC3 | FastEthernet0 | 192.168.20.10 | /24 | 192.168.20.1 |

Les deux sous-réseaux disposent chacun de 254 adresses IPv4 utilisables.

## 3. Mise en service et diagnostic réseau

### 3.1. Configuration du routeur

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
end
```

La configuration permet au routeur d'assurer l'interconnexion des réseaux 192.168.10.0/24 et 192.168.20.0/24.

### 3.2. Diagnostic d'un incident de connectivité

Lors de la mise en service, la commande suivante a permis d'identifier une anomalie :

```cisco
show ip interface brief
```

| Interface | État initial | Diagnostic |
|---|---|---|
| G0/0 | up/up | Interface opérationnelle |
| G0/1 | down/down | Liaison inactive |
| G0/2 | administratively down/down | Interface inutilisée |

L'interface G0/1 disposait d'une adresse IPv4 correctement configurée, mais sa liaison physique était inactive.

La vérification du câblage et des interfaces utilisées a permis de rétablir la connexion entre R1 et SW2. Les deux interfaces nécessaires au routage sont ensuite devenues opérationnelles.

La cause précise du défaut initial de liaison n'a pas été documentée.

Cette intervention illustre une démarche de troubleshooting consistant à vérifier l'état des couches basses du modèle OSI avant d'analyser le routage IP.

### 3.3. Vérification du routage

```cisco
show ip route
```

![Table de routage IPv4 du routeur Cisco](images/tp08-routage.png)

*Figure 2 — Vérification des routes directement connectées.*

| Type | Destination | Interface |
|---|---|---|
| C — Connected | 192.168.10.0/24 | G0/0 |
| L — Local | 192.168.10.1/32 | G0/0 |
| C — Connected | 192.168.20.0/24 | G0/1 |
| L — Local | 192.168.20.1/32 | G0/1 |

Les routes directement connectées permettent la communication entre les deux réseaux sans configuration d'un protocole de routage dynamique.

L'absence de route par défaut est cohérente avec le périmètre du laboratoire, qui ne nécessite aucun accès à un réseau externe.

## 4. Mise en œuvre de la politique de sécurité

### 4.1. Définition des exigences

La politique de filtrage repose sur les exigences suivantes :

| Source | Destination | Action |
|---|---|---|
| PC1 | Réseau 192.168.20.0/24 | Refuser |
| PC2 | Réseau 192.168.20.0/24 | Autoriser |
| PC1 | PC2 | Maintenir la communication |

L'objectif est de restreindre les communications d'un poste spécifique sans interrompre celles des autres équipements autorisés.

### 4.2. Configuration de l'ACL

```cisco
configure terminal

access-list 10 deny host 192.168.10.10
access-list 10 permit any

interface gigabitEthernet 0/1
ip access-group 10 out
exit
end
```

L'ACL standard numéro 10 analyse l'adresse IPv4 source des paquets.

| Règle | Critère | Action |
|---|---|---|
| 10 | Source : 192.168.10.10 | Refuser |
| 20 | Toute autre source | Autoriser |

Les règles sont évaluées dans l'ordre, jusqu'à la première correspondance.

La règle `permit any` évite que le refus implicite situé à la fin de l'ACL bloque les autres communications.

### 4.3. Positionnement du filtrage

L'ACL est appliquée en sortie de l'interface G0/1, à proximité du réseau de destination.

```mermaid
flowchart LR
    PC1["PC1"] --> R1["Routeur R1"]
    PC2["PC2"] --> R1
    R1 --> ACL{"ACL 10 - G0/1 OUT"}
    ACL -->|"Source PC1"| DENY["Trafic refusé"]
    ACL -->|"Autres sources"| PC3["Réseau B"]

    style DENY fill:#b91c1c,color:#fff
    style PC3 fill:#15803d,color:#fff
```

Ce positionnement limite le filtrage aux paquets transitant vers le réseau B, sans perturber directement les communications locales entre PC1 et PC2.

## 5. Validation de l'efficacité du filtrage

### 5.1. Comparaison avant et après application

Depuis PC1 :

```bash
ping 192.168.20.10
```

![Comparaison des communications avant et après application de l'ACL](images/tp08-filtrage-pc1.png)

*Figure 3 — Évolution de la connectivité ICMP après application du filtrage.*

| Indicateur | Avant ACL | Après ACL |
|---|---:|---:|
| Paquets envoyés | 4 | 4 |
| Réponses ICMP reçues de PC3 | 3 | 0 |
| Paquets perdus | 1 | 4 |
| Taux de perte | 25 % | 100 % |
| Connectivité | Fonctionnelle | Bloquée |

Le premier paquet perdu avant filtrage peut être lié à la résolution ARP. Cette hypothèse n'a toutefois pas été vérifiée par une capture de trafic.

Après application de l'ACL, le routeur 192.168.10.1 retourne des messages ICMP indiquant que la destination est inaccessible.

La communication entre PC1 et PC3 est interrompue conformément à la politique définie.

### 5.2. Matrice de validation

| Test | Avant ACL | Après ACL | Conformité |
|---|---|---|---|
| PC1 vers PC3 | Réussi | Échec | Conforme |
| PC2 vers PC3 | Réussi | Réussi | Conforme |
| PC1 vers PC2 | Réussi | Réussi | Conforme |

Les résultats de PC2 vers PC3 et de PC1 vers PC2 ont été confirmés lors de l'expérimentation, mais ne disposent pas de captures dédiées dans les preuves présentées.

Les trois scénarios testés respectent la politique de filtrage attendue.

### 5.3. Analyse des compteurs ACL

```cisco
show access-lists
```

![Compteurs de correspondance de l'ACL standard](images/tp08-acl-compteurs.png)

*Figure 4 — Vérification des règles et des compteurs de correspondance.*

Résultat observé :

```text
Standard IP access list 10
    10 deny host 192.168.10.10 (4 match(es))
    20 permit any
```

La règle de refus présente quatre correspondances, ce qui est cohérent avec les quatre requêtes ICMP bloquées lors du test depuis PC1.

Aucun compteur de correspondance n'est affiché pour la règle d'autorisation sur cette capture.

Les compteurs ACL constituent un indicateur complémentaire permettant de vérifier qu'une règle de sécurité est effectivement sollicitée.

## 6. Réversibilité de la configuration

### 6.1. Retrait temporaire du filtrage

Une procédure de retour arrière a été réalisée afin de vérifier la possibilité de rétablir les communications sans supprimer définitivement les règles.

```cisco
configure terminal
interface gigabitEthernet 0/1
no ip access-group 10 out
end
```

![Retrait temporaire de l'ACL](images/tp08-retrait-acl.png)

*Figure 5 — Désassociation de l'ACL de l'interface réseau.*

Cette opération retire l'application du filtrage sur l'interface, tout en conservant l'ACL dans la configuration du routeur.

### 6.2. Vérification du rétablissement

```bash
ping 192.168.20.10
```

![Rétablissement de la connectivité après retrait de l'ACL](images/tp08-retablissement.png)

*Figure 6 — Rétablissement de la communication ICMP.*

| Indicateur | Résultat |
|---|---|
| Paquets envoyés | 4 |
| Paquets reçus | 4 |
| Taux de perte | 0 % |
| Temps de réponse moyen | 11 ms |
| Connectivité | Rétablie |

Le rétablissement de la communication après retrait de l'ACL confirme le caractère réversible de la modification et renforce l'attribution du blocage au mécanisme de filtrage.

### 6.3. Réactivation de la protection

```cisco
configure terminal
interface gigabitEthernet 0/1
ip access-group 10 out
end
```

![Réactivation de l'ACL standard](images/tp08-reactivation-acl.png)

*Figure 7 — Réapplication de la politique de filtrage.*

La configuration de sécurité est réappliquée après validation de la procédure de retour arrière.

Un dernier test ICMP documenté après réactivation permettrait de compléter la validation du cycle de changement.

### 6.4. Sauvegarde de la configuration

```cisco
copy running-config startup-config
```

![Sauvegarde de la configuration Cisco IOS](images/tp08-sauvegarde.png)

*Figure 8 — Confirmation de la sauvegarde de la configuration.*

Le message `[OK]` confirme la réussite de la copie de la configuration active vers la configuration de démarrage.

Cette opération permet de conserver la configuration de sécurité lors d'un redémarrage du routeur.

## 7. Analyse de sécurité

### 7.1. Synthèse des constats

| Référence | Constat | Niveau |
|---|---|---|
| OBS-01 | Communication inter-réseaux initialement autorisée | Information |
| OBS-02 | Filtrage sélectif de PC1 opérationnel | Contrôle validé |
| OBS-03 | Maintien des communications autorisées lors des tests | Contrôle validé |
| OBS-04 | Rétablissement de la connectivité après retrait de l'ACL | Contrôle validé |
| OBS-05 | Sauvegarde de la configuration de sécurité réussie | Contrôle validé |

Ces constats décrivent le comportement de l'infrastructure simulée et ne constituent pas une classification de vulnérabilités.

### 7.2. Apports en matière de sécurité

La mise en œuvre d'une ACL permet de réduire les possibilités de communication entre différentes zones réseau.

Ce mécanisme peut notamment contribuer à :

- Restreindre les accès à des ressources internes.
- Appliquer une politique de segmentation réseau.
- Limiter certains déplacements latéraux.
- Isoler des équipements selon des exigences de sécurité.
- Contrôler les communications entre sous-réseaux.

Une ACL standard reste cependant un mécanisme de filtrage limité à l'adresse IPv4 source. Elle ne constitue pas, à elle seule, une solution complète de protection réseau.

### 7.3. Recommandations

Dans une infrastructure de production, il serait pertinent de :

- Définir les flux autorisés selon le principe du moindre privilège.
- Utiliser des ACL étendues pour contrôler les destinations, protocoles et ports.
- Documenter les règles et leurs justifications métier.
- Mettre en place une journalisation adaptée aux capacités des équipements.
- Vérifier les communications dans les deux sens.
- Prévoir une procédure de retour arrière avant chaque modification.
- Réaliser des tests de non-régression après application des règles.
- Compléter le filtrage par des mécanismes de sécurité adaptés à l'architecture.

## 8. Périmètre et limites

L'expérimentation a été réalisée exclusivement dans un environnement simulé et contrôlé.

### Contrôles réalisés

- [x] Configuration de l'adressage IPv4.
- [x] Diagnostic d'une liaison inactive.
- [x] Vérification du routage.
- [x] Tests de connectivité initiale.
- [x] Configuration d'une ACL standard.
- [x] Validation du filtrage sélectif.
- [x] Analyse du compteur de refus.
- [x] Retrait temporaire de l'ACL.
- [x] Vérification du rétablissement de la connectivité.
- [x] Réapplication de l'ACL.
- [x] Sauvegarde de la configuration IOS.

### Axes de validation complémentaires

- [ ] Capture du dernier test ICMP après réactivation.
- [ ] Analyse des paquets en mode Simulation.
- [ ] Filtrage par protocole et port avec une ACL étendue.
- [ ] Validation des communications dans le sens inverse.
- [ ] Analyse des mécanismes de journalisation.
- [ ] Vérification d'une politique de filtrage IPv6.

Les résultats obtenus dans Cisco Packet Tracer ne permettent pas de conclure à l'efficacité d'une politique équivalente dans toutes les conditions d'une infrastructure réelle.

## 9. Compétences techniques mobilisées

| Domaine | Compétences |
|---|---|
| Administration réseau | Configuration Cisco IOS et interfaces Ethernet |
| Adressage | IPv4, CIDR, sous-réseaux et passerelles |
| Routage | Interprétation des routes connectées et locales |
| Sécurité réseau | ACL standard, contrôle des accès et segmentation |
| Diagnostic | Troubleshooting des interfaces et tests ICMP |
| Validation | Comparaison avant/après et analyse des compteurs |
| Gestion des changements | Retour arrière, réactivation et sauvegarde |
| Documentation | Analyse technique et conservation des preuves |

## 10. Conclusion

Ce laboratoire démontre la mise en œuvre d'un contrôle d'accès réseau sélectif à l'aide d'une ACL standard Cisco.

Les résultats obtenus confirment le blocage des communications de PC1 vers le réseau distant, tout en maintenant les autres communications testées.

L'expérimentation a également permis de mettre en pratique une démarche de diagnostic réseau, de validation des règles de sécurité et de gestion réversible des modifications.

Ces compétences constituent une base pour l'administration sécurisée des infrastructures réseau, la préparation au CCNA et l'étude de mécanismes de filtrage plus avancés.

## 11. Références techniques complémentaires

- [Cisco — Documentation technique](https://www.cisco.com/c/en/us/support/index.html)
- [Cisco Networking Academy](https://www.netacad.com/)
- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 4632 — Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632)

---

**Auteur :** Christian Alet

**Projet :** Cybersecurity Portfolio — Laboratoire personnel

**Date :** Décembre 2026

**Catégorie :** Network Security | Cisco IOS | Access Control | Network Troubleshooting# Filtrage réseau et contrôle des accès avec les ACL Cisco

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9)
![Network Security](https://img.shields.io/badge/Network-Security-blue)
![ACL](https://img.shields.io/badge/Access_Control-ACL-green)
![Packet Tracer](https://img.shields.io/badge/Lab-Packet_Tracer-orange)

**Domaines :** sécurité des infrastructures, administration réseau, contrôle des accès, troubleshooting.

## 1. Synthèse

Ce laboratoire porte sur la mise en œuvre d'une politique de filtrage réseau au sein d'une infrastructure Cisco simulée.

L'objectif consiste à contrôler les communications entre deux sous-réseaux IPv4 à l'aide d'une liste de contrôle d'accès standard (ACL), tout en maintenant la disponibilité des communications autorisées.

L'expérimentation repose sur une comparaison des communications avant et après application du filtrage, complétée par une procédure de retrait et de réactivation de la règle de sécurité.

### Résultats principaux

- Configuration d'une infrastructure composée de deux réseaux IPv4.
- Mise en service des interfaces du routeur Cisco.
- Diagnostic et résolution d'un problème de liaison réseau.
- Validation du routage inter-réseaux.
- Mise en œuvre d'un filtrage sélectif par adresse IP source.
- Vérification des compteurs de correspondance de l'ACL.
- Validation du rétablissement de la connectivité après retrait du filtrage.
- Réactivation et sauvegarde de la configuration de sécurité.

## 2. Environnement technique

| Composant | Description |
|---|---|
| Système hôte | Windows |
| Virtualisation | Oracle VirtualBox |
| Système invité | Ubuntu |
| Simulateur | Cisco Packet Tracer |
| Routeur | Cisco 2911 |
| Commutateurs | 2 Cisco 2960-24TT |
| Terminaux | 3 PC-PT |
| Protocoles | IPv4, Ethernet, ARP, ICMP |
| Mécanisme de sécurité | ACL standard IPv4 |
| Interface d'administration | Cisco IOS CLI |

### 2.1. Topologie réseau

![Topologie initiale de l'infrastructure](images/tp08-topologie.png)

*Figure 1 — Infrastructure simulée avant mise en service complète des interfaces.*

L'infrastructure est constituée de deux réseaux locaux interconnectés par un routeur Cisco 2911.

```mermaid
flowchart TD
    R1["R1 - Cisco 2911"]
    SW1["SW1 - Cisco 2960"]
    SW2["SW2 - Cisco 2960"]
    PC1["PC1 - 192.168.10.10"]
    PC2["PC2 - 192.168.10.20"]
    PC3["PC3 - 192.168.20.10"]

    R1 ---|"G0/0 - 192.168.10.1"| SW1
    R1 ---|"G0/1 - 192.168.20.1"| SW2
    SW1 --- PC1
    SW1 --- PC2
    SW2 --- PC3
```

### 2.2. Plan d'adressage IPv4

| Équipement | Interface | Adresse IPv4 | Préfixe | Passerelle |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | /24 | — |
| R1 | G0/1 | 192.168.20.1 | /24 | — |
| PC1 | FastEthernet0 | 192.168.10.10 | /24 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.10.20 | /24 | 192.168.10.1 |
| PC3 | FastEthernet0 | 192.168.20.10 | /24 | 192.168.20.1 |

Les deux sous-réseaux disposent chacun de 254 adresses IPv4 utilisables.

## 3. Mise en service et diagnostic réseau

### 3.1. Configuration du routeur

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
end
```

La configuration permet au routeur d'assurer l'interconnexion des réseaux 192.168.10.0/24 et 192.168.20.0/24.

### 3.2. Diagnostic d'un incident de connectivité

Lors de la mise en service, la commande suivante a permis d'identifier une anomalie :

```cisco
show ip interface brief
```

| Interface | État initial | Diagnostic |
|---|---|---|
| G0/0 | up/up | Interface opérationnelle |
| G0/1 | down/down | Liaison inactive |
| G0/2 | administratively down/down | Interface inutilisée |

L'interface G0/1 disposait d'une adresse IPv4 correctement configurée, mais sa liaison physique était inactive.

La vérification du câblage et des interfaces utilisées a permis de rétablir la connexion entre R1 et SW2. Les deux interfaces nécessaires au routage sont ensuite devenues opérationnelles.

La cause précise du défaut initial de liaison n'a pas été documentée.

Cette intervention illustre une démarche de troubleshooting consistant à vérifier l'état des couches basses du modèle OSI avant d'analyser le routage IP.

### 3.3. Vérification du routage

```cisco
show ip route
```

![Table de routage IPv4 du routeur Cisco](images/tp08-routage.png)

*Figure 2 — Vérification des routes directement connectées.*

| Type | Destination | Interface |
|---|---|---|
| C — Connected | 192.168.10.0/24 | G0/0 |
| L — Local | 192.168.10.1/32 | G0/0 |
| C — Connected | 192.168.20.0/24 | G0/1 |
| L — Local | 192.168.20.1/32 | G0/1 |

Les routes directement connectées permettent la communication entre les deux réseaux sans configuration d'un protocole de routage dynamique.

L'absence de route par défaut est cohérente avec le périmètre du laboratoire, qui ne nécessite aucun accès à un réseau externe.

## 4. Mise en œuvre de la politique de sécurité

### 4.1. Définition des exigences

La politique de filtrage repose sur les exigences suivantes :

| Source | Destination | Action |
|---|---|---|
| PC1 | Réseau 192.168.20.0/24 | Refuser |
| PC2 | Réseau 192.168.20.0/24 | Autoriser |
| PC1 | PC2 | Maintenir la communication |

L'objectif est de restreindre les communications d'un poste spécifique sans interrompre celles des autres équipements autorisés.

### 4.2. Configuration de l'ACL

```cisco
configure terminal

access-list 10 deny host 192.168.10.10
access-list 10 permit any

interface gigabitEthernet 0/1
ip access-group 10 out
exit
end
```

L'ACL standard numéro 10 analyse l'adresse IPv4 source des paquets.

| Règle | Critère | Action |
|---|---|---|
| 10 | Source : 192.168.10.10 | Refuser |
| 20 | Toute autre source | Autoriser |

Les règles sont évaluées dans l'ordre, jusqu'à la première correspondance.

La règle `permit any` évite que le refus implicite situé à la fin de l'ACL bloque les autres communications.

### 4.3. Positionnement du filtrage

L'ACL est appliquée en sortie de l'interface G0/1, à proximité du réseau de destination.

```mermaid
flowchart LR
    PC1["PC1"] --> R1["Routeur R1"]
    PC2["PC2"] --> R1
    R1 --> ACL{"ACL 10 - G0/1 OUT"}
    ACL -->|"Source PC1"| DENY["Trafic refusé"]
    ACL -->|"Autres sources"| PC3["Réseau B"]

    style DENY fill:#b91c1c,color:#fff
    style PC3 fill:#15803d,color:#fff
```

Ce positionnement limite le filtrage aux paquets transitant vers le réseau B, sans perturber directement les communications locales entre PC1 et PC2.

## 5. Validation de l'efficacité du filtrage

### 5.1. Comparaison avant et après application

Depuis PC1 :

```bash
ping 192.168.20.10
```

![Comparaison des communications avant et après application de l'ACL](images/tp08-filtrage-pc1.png)

*Figure 3 — Évolution de la connectivité ICMP après application du filtrage.*

| Indicateur | Avant ACL | Après ACL |
|---|---:|---:|
| Paquets envoyés | 4 | 4 |
| Réponses ICMP reçues de PC3 | 3 | 0 |
| Paquets perdus | 1 | 4 |
| Taux de perte | 25 % | 100 % |
| Connectivité | Fonctionnelle | Bloquée |

Le premier paquet perdu avant filtrage peut être lié à la résolution ARP. Cette hypothèse n'a toutefois pas été vérifiée par une capture de trafic.

Après application de l'ACL, le routeur 192.168.10.1 retourne des messages ICMP indiquant que la destination est inaccessible.

La communication entre PC1 et PC3 est interrompue conformément à la politique définie.

### 5.2. Matrice de validation

| Test | Avant ACL | Après ACL | Conformité |
|---|---|---|---|
| PC1 vers PC3 | Réussi | Échec | Conforme |
| PC2 vers PC3 | Réussi | Réussi | Conforme |
| PC1 vers PC2 | Réussi | Réussi | Conforme |

Les résultats de PC2 vers PC3 et de PC1 vers PC2 ont été confirmés lors de l'expérimentation, mais ne disposent pas de captures dédiées dans les preuves présentées.

Les trois scénarios testés respectent la politique de filtrage attendue.

### 5.3. Analyse des compteurs ACL

```cisco
show access-lists
```

![Compteurs de correspondance de l'ACL standard](images/tp08-acl-compteurs.png)

*Figure 4 — Vérification des règles et des compteurs de correspondance.*

Résultat observé :

```text
Standard IP access list 10
    10 deny host 192.168.10.10 (4 match(es))
    20 permit any
```

La règle de refus présente quatre correspondances, ce qui est cohérent avec les quatre requêtes ICMP bloquées lors du test depuis PC1.

Aucun compteur de correspondance n'est affiché pour la règle d'autorisation sur cette capture.

Les compteurs ACL constituent un indicateur complémentaire permettant de vérifier qu'une règle de sécurité est effectivement sollicitée.

## 6. Réversibilité de la configuration

### 6.1. Retrait temporaire du filtrage

Une procédure de retour arrière a été réalisée afin de vérifier la possibilité de rétablir les communications sans supprimer définitivement les règles.

```cisco
configure terminal
interface gigabitEthernet 0/1
no ip access-group 10 out
end
```

![Retrait temporaire de l'ACL](images/tp08-retrait-acl.png)

*Figure 5 — Désassociation de l'ACL de l'interface réseau.*

Cette opération retire l'application du filtrage sur l'interface, tout en conservant l'ACL dans la configuration du routeur.

### 6.2. Vérification du rétablissement

```bash
ping 192.168.20.10
```

![Rétablissement de la connectivité après retrait de l'ACL](images/tp08-retablissement.png)

*Figure 6 — Rétablissement de la communication ICMP.*

| Indicateur | Résultat |
|---|---|
| Paquets envoyés | 4 |
| Paquets reçus | 4 |
| Taux de perte | 0 % |
| Temps de réponse moyen | 11 ms |
| Connectivité | Rétablie |

Le rétablissement de la communication après retrait de l'ACL confirme le caractère réversible de la modification et renforce l'attribution du blocage au mécanisme de filtrage.

### 6.3. Réactivation de la protection

```cisco
configure terminal
interface gigabitEthernet 0/1
ip access-group 10 out
end
```

![Réactivation de l'ACL standard](images/tp08-reactivation-acl.png)

*Figure 7 — Réapplication de la politique de filtrage.*

La configuration de sécurité est réappliquée après validation de la procédure de retour arrière.

Un dernier test ICMP documenté après réactivation permettrait de compléter la validation du cycle de changement.

### 6.4. Sauvegarde de la configuration

```cisco
copy running-config startup-config
```

![Sauvegarde de la configuration Cisco IOS](images/tp08-sauvegarde.png)

*Figure 8 — Confirmation de la sauvegarde de la configuration.*

Le message `[OK]` confirme la réussite de la copie de la configuration active vers la configuration de démarrage.

Cette opération permet de conserver la configuration de sécurité lors d'un redémarrage du routeur.

## 7. Analyse de sécurité

### 7.1. Synthèse des constats

| Référence | Constat | Niveau |
|---|---|---|
| OBS-01 | Communication inter-réseaux initialement autorisée | Information |
| OBS-02 | Filtrage sélectif de PC1 opérationnel | Contrôle validé |
| OBS-03 | Maintien des communications autorisées lors des tests | Contrôle validé |
| OBS-04 | Rétablissement de la connectivité après retrait de l'ACL | Contrôle validé |
| OBS-05 | Sauvegarde de la configuration de sécurité réussie | Contrôle validé |

Ces constats décrivent le comportement de l'infrastructure simulée et ne constituent pas une classification de vulnérabilités.

### 7.2. Apports en matière de sécurité

La mise en œuvre d'une ACL permet de réduire les possibilités de communication entre différentes zones réseau.

Ce mécanisme peut notamment contribuer à :

- Restreindre les accès à des ressources internes.
- Appliquer une politique de segmentation réseau.
- Limiter certains déplacements latéraux.
- Isoler des équipements selon des exigences de sécurité.
- Contrôler les communications entre sous-réseaux.

Une ACL standard reste cependant un mécanisme de filtrage limité à l'adresse IPv4 source. Elle ne constitue pas, à elle seule, une solution complète de protection réseau.

### 7.3. Recommandations

Dans une infrastructure de production, il serait pertinent de :

- Définir les flux autorisés selon le principe du moindre privilège.
- Utiliser des ACL étendues pour contrôler les destinations, protocoles et ports.
- Documenter les règles et leurs justifications métier.
- Mettre en place une journalisation adaptée aux capacités des équipements.
- Vérifier les communications dans les deux sens.
- Prévoir une procédure de retour arrière avant chaque modification.
- Réaliser des tests de non-régression après application des règles.
- Compléter le filtrage par des mécanismes de sécurité adaptés à l'architecture.

## 8. Périmètre et limites

L'expérimentation a été réalisée exclusivement dans un environnement simulé et contrôlé.

### Contrôles réalisés

- [x] Configuration de l'adressage IPv4.
- [x] Diagnostic d'une liaison inactive.
- [x] Vérification du routage.
- [x] Tests de connectivité initiale.
- [x] Configuration d'une ACL standard.
- [x] Validation du filtrage sélectif.
- [x] Analyse du compteur de refus.
- [x] Retrait temporaire de l'ACL.
- [x] Vérification du rétablissement de la connectivité.
- [x] Réapplication de l'ACL.
- [x] Sauvegarde de la configuration IOS.

### Axes de validation complémentaires

- [ ] Capture du dernier test ICMP après réactivation.
- [ ] Analyse des paquets en mode Simulation.
- [ ] Filtrage par protocole et port avec une ACL étendue.
- [ ] Validation des communications dans le sens inverse.
- [ ] Analyse des mécanismes de journalisation.
- [ ] Vérification d'une politique de filtrage IPv6.

Les résultats obtenus dans Cisco Packet Tracer ne permettent pas de conclure à l'efficacité d'une politique équivalente dans toutes les conditions d'une infrastructure réelle.

## 9. Compétences techniques mobilisées

| Domaine | Compétences |
|---|---|
| Administration réseau | Configuration Cisco IOS et interfaces Ethernet |
| Adressage | IPv4, CIDR, sous-réseaux et passerelles |
| Routage | Interprétation des routes connectées et locales |
| Sécurité réseau | ACL standard, contrôle des accès et segmentation |
| Diagnostic | Troubleshooting des interfaces et tests ICMP |
| Validation | Comparaison avant/après et analyse des compteurs |
| Gestion des changements | Retour arrière, réactivation et sauvegarde |
| Documentation | Analyse technique et conservation des preuves |

## 10. Conclusion

Ce laboratoire démontre la mise en œuvre d'un contrôle d'accès réseau sélectif à l'aide d'une ACL standard Cisco.

Les résultats obtenus confirment le blocage des communications de PC1 vers le réseau distant, tout en maintenant les autres communications testées.

L'expérimentation a également permis de mettre en pratique une démarche de diagnostic réseau, de validation des règles de sécurité et de gestion réversible des modifications.

Ces compétences constituent une base pour l'administration sécurisée des infrastructures réseau, la préparation au CCNA et l'étude de mécanismes de filtrage plus avancés.

## 11. Références techniques complémentaires

- [Cisco — Documentation technique](https://www.cisco.com/c/en/us/support/index.html)
- [Cisco Networking Academy](https://www.netacad.com/)
- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 4632 — Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632)

---


**Catégorie :** Network Security | Cisco IOS | Access Control | Network Troubleshooting