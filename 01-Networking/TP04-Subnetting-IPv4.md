# TP04 – Calcul de sous-réseaux IPv4 (Subnetting)

## 1. Introduction

Dans le cadre de ma formation en Bachelor 3 Cybersécurité, j'ai réalisé un travail pratique consacré à l'adressage IPv4 et au calcul de sous-réseaux.

Le subnetting constitue une compétence fondamentale dans l'administration des réseaux, la segmentation des infrastructures informatiques et la sécurisation des systèmes d'information.

Ce TP s'inscrit également dans ma préparation aux connaissances techniques requises pour la certification Cisco CCNA.

## 2. Objectifs du TP

- Comprendre la structure d'une adresse IPv4.
- Comprendre la notation CIDR.
- Calculer le nombre de bits réseau et de bits hôtes.
- Déterminer le masque de sous-réseau.
- Calculer le nombre total d'adresses IP.
- Identifier l'adresse réseau et l'adresse de broadcast.
- Déterminer la plage d'adresses IP utilisables.
- Calculer la capacité d'adressage d'un sous-réseau.
- Réaliser les calculs manuellement et en autonomie.

## 3. Environnement de travail

| Élément | Description |
|---|---|
| Système hôte | Windows |
| Environnement de laboratoire | Ubuntu sous VirtualBox |
| Éditeur de texte | Visual Studio Code |
| Documentation | Markdown |
| Gestion de versions | Git et GitHub |
| Méthode de calcul | Calcul manuel |

## 4. Rappels théoriques

### 4.1. Adressage IPv4

Une adresse IPv4 est composée de 32 bits répartis en quatre octets de 8 bits.

Chaque octet peut prendre une valeur décimale comprise entre 0 et 255.

Une adresse IPv4 comporte deux parties :

- La partie réseau, qui identifie le réseau auquel appartient une machine.
- La partie hôte, qui identifie une interface au sein de ce réseau.

### 4.2. Notation CIDR

La notation CIDR (Classless Inter-Domain Routing) permet d'indiquer le nombre de bits réservés à la partie réseau.

Par exemple, une adresse IPv4 avec un préfixe /26 possède :

- 26 bits réseau.
- 6 bits hôtes.
- 64 adresses IP au total.
- 62 adresses IP utilisables.

### 4.3. Adresse réseau

L'adresse réseau correspond à la première adresse d'un sous-réseau. Elle permet d'identifier ce dernier et ne peut pas être attribuée à une machine dans les sous-réseaux étudiés.

### 4.4. Adresse de broadcast

L'adresse de broadcast correspond à la dernière adresse du sous-réseau. Elle permet la diffusion de messages à l'ensemble des hôtes du sous-réseau.

### 4.5. Adresses IP utilisables

Les adresses IP utilisables sont comprises entre l'adresse réseau et l'adresse de broadcast, en excluant ces deux adresses réservées.

## 5. Méthodologie de calcul

Pour chaque exercice, j'ai appliqué la méthodologie suivante.

| Étape | Élément recherché | Formule ou méthode |
|---|---|---|
| 1 | Bits hôtes | 32 − CIDR |
| 2 | Nombre total d'adresses | 2 puissance bits hôtes |
| 3 | Dernier octet du masque | 256 − nombre total d'adresses |
| 4 | Nombre d'hôtes utilisables | Nombre total d'adresses − 2 |
| 5 | Adresse réseau | Première adresse du bloc contenant l'IP |
| 6 | Broadcast | Adresse réseau + taille du bloc − 1 |
| 7 | Première IP utilisable | Adresse réseau + 1 |
| 8 | Dernière IP utilisable | Broadcast − 1 |

La méthode de calcul du dernier octet du masque présentée ici s'applique aux préfixes étudiés dans ce TP, compris entre /24 et /28.

## 6. Tableau de correspondance CIDR

| CIDR | Bits hôtes | Masque de sous-réseau | Total d'adresses | Hôtes utilisables |
|---|---:|---|---:|---:|
| /24 | 8 | 255.255.255.0 | 256 | 254 |
| /25 | 7 | 255.255.255.128 | 128 | 126 |
| /26 | 6 | 255.255.255.192 | 64 | 62 |
| /27 | 5 | 255.255.255.224 | 32 | 30 |
| /28 | 4 | 255.255.255.240 | 16 | 14 |

## 7. Résultats des cinq exercices

Le tableau suivant présente les résultats corrigés des cinq exercices de subnetting.

| Adresse IP/CIDR | Masque | Adresse réseau | Broadcast | Première IP utilisable | Dernière IP utilisable | Hôtes |
|---|---|---|---|---|---|---:|
| 192.168.1.34/24 | 255.255.255.0 | 192.168.1.0 | 192.168.1.255 | 192.168.1.1 | 192.168.1.254 | 254 |
| 192.168.1.70/26 | 255.255.255.192 | 192.168.1.64 | 192.168.1.127 | 192.168.1.65 | 192.168.1.126 | 62 |
| 192.168.1.140/25 | 255.255.255.128 | 192.168.1.128 | 192.168.1.255 | 192.168.1.129 | 192.168.1.254 | 126 |
| 192.168.1.45/28 | 255.255.255.240 | 192.168.1.32 | 192.168.1.47 | 192.168.1.33 | 192.168.1.46 | 14 |
| 10.0.2.15/27 | 255.255.255.224 | 10.0.2.0 | 10.0.2.31 | 10.0.2.1 | 10.0.2.30 | 30 |

## 8. Détail des calculs

### Exercice 1 – 192.168.1.34/24

- Bits hôtes : 32 − 24 = 8.
- Nombre total d'adresses : 2⁸ = 256.
- Dernier octet du masque : 256 − 256 = 0.
- Bloc contenant l'adresse IP : 0 à 255.
- Broadcast : 0 + 256 − 1 = 255.
- Première IP utilisable : 0 + 1 = 1.
- Dernière IP utilisable : 255 − 1 = 254.
- Nombre d'hôtes utilisables : 256 − 2 = 254.

### Exercice 2 – 192.168.1.70/26

- Bits hôtes : 32 − 26 = 6.
- Nombre total d'adresses : 2⁶ = 64.
- Dernier octet du masque : 256 − 64 = 192.
- Bloc contenant l'adresse IP : 64 à 127.
- Broadcast : 64 + 64 − 1 = 127.
- Première IP utilisable : 64 + 1 = 65.
- Dernière IP utilisable : 127 − 1 = 126.
- Nombre d'hôtes utilisables : 64 − 2 = 62.

### Exercice 3 – 192.168.1.140/25

- Bits hôtes : 32 − 25 = 7.
- Nombre total d'adresses : 2⁷ = 128.
- Dernier octet du masque : 256 − 128 = 128.
- Bloc contenant l'adresse IP : 128 à 255.
- Broadcast : 128 + 128 − 1 = 255.
- Première IP utilisable : 128 + 1 = 129.
- Dernière IP utilisable : 255 − 1 = 254.
- Nombre d'hôtes utilisables : 128 − 2 = 126.

### Exercice 4 – 192.168.1.45/28

- Bits hôtes : 32 − 28 = 4.
- Nombre total d'adresses : 2⁴ = 16.
- Dernier octet du masque : 256 − 16 = 240.
- Bloc contenant l'adresse IP : 32 à 47.
- Broadcast : 32 + 16 − 1 = 47.
- Première IP utilisable : 32 + 1 = 33.
- Dernière IP utilisable : 47 − 1 = 46.
- Nombre d'hôtes utilisables : 16 − 2 = 14.

### Exercice 5 – 10.0.2.15/27

- Bits hôtes : 32 − 27 = 5.
- Nombre total d'adresses : 2⁵ = 32.
- Dernier octet du masque : 256 − 32 = 224.
- Bloc contenant l'adresse IP : 0 à 31.
- Broadcast : 0 + 32 − 1 = 31.
- Première IP utilisable : 0 + 1 = 1.
- Dernière IP utilisable : 31 − 1 = 30.
- Nombre d'hôtes utilisables : 32 − 2 = 30.

## 9. Exercice de validation en autonomie

Afin de vérifier ma compréhension du subnetting, j'ai réalisé un exercice supplémentaire en autonomie, avec une fiche méthodologique autorisée.

**Adresse IP étudiée : 192.168.20.150/26**

### Résultats obtenus

| Élément | Résultat | Validation |
|---|---|---|
| Bits hôtes | 6 | Correct |
| Nombre total d'adresses | 64 | Correct |
| Masque de sous-réseau | 255.255.255.192 | Correct |
| Nombre d'hôtes utilisables | 62 | Correct |
| Adresse réseau | 192.168.20.128 | Correct |
| Adresse de broadcast | 192.168.20.191 | Correct |
| Première IP utilisable | 192.168.20.129 | Correct |
| Dernière IP utilisable | 192.168.20.190 | Correct |

**Résultat final : 8/8 (100 %).**

### Analyse du sous-réseau

Le préfixe /26 permet de découper un réseau /24 en quatre sous-réseaux de 64 adresses.

| Sous-réseau | Adresse réseau | Broadcast |
|---|---|---|
| 1 | 192.168.20.0 | 192.168.20.63 |
| 2 | 192.168.20.64 | 192.168.20.127 |
| 3 | 192.168.20.128 | 192.168.20.191 |
| 4 | 192.168.20.192 | 192.168.20.255 |

L'adresse 192.168.20.150 appartient au troisième sous-réseau.

Ce sous-réseau dispose de 62 adresses utilisables, comprises entre 192.168.20.129 et 192.168.20.190.

## 10. Difficultés rencontrées et solutions apportées

Lors des premiers exercices, j'ai rencontré plusieurs difficultés :

- Confusion entre le nombre de bits hôtes et le nombre total d'adresses.
- Confusion entre le masque de sous-réseau et le nombre d'hôtes utilisables.
- Difficulté à identifier les limites des blocs d'adresses.
- Difficulté à déterminer les adresses de broadcast.

Pour résoudre ces difficultés, j'ai adopté une méthodologie progressive consistant à effectuer chaque calcul dans un ordre précis.

La réalisation d'un exercice accompagné, suivie d'un nouvel exercice en autonomie, m'a permis de corriger mes erreurs et de consolider mes connaissances.

| Évaluation | Résultat |
|---|---:|
| Premier exercice en autonomie | 0/8 |
| Exercice accompagné | 8/8 |
| Exercice final en autonomie | 8/8 |

Cette progression démontre ma capacité à identifier mes erreurs, à adapter ma méthode de travail et à appliquer les connaissances acquises.

## 11. Application du subnetting en cybersécurité

Le subnetting joue un rôle important dans la conception et la sécurisation des infrastructures réseau.

Ses principales applications sont :

- Segmentation des infrastructures informatiques.
- Organisation des plans d'adressage IP.
- Séparation des réseaux utilisateurs, serveurs et invités.
- Réduction de la taille des domaines de broadcast lorsqu'il est associé à une segmentation de niveau 2.
- Optimisation de l'utilisation des adresses IPv4.
- Définition des règles de filtrage réseau.
- Identification des plages d'adresses lors des audits de sécurité autorisés.
- Mise en place de politiques de contrôle des communications inter-réseaux.

Le découpage en sous-réseaux ne constitue cependant pas, à lui seul, une mesure de sécurité suffisante. Il doit être associé à des mécanismes tels que les VLAN, les pare-feu et les listes de contrôle d'accès (ACL).

Ces mécanismes permettent notamment de limiter les communications non autorisées et les déplacements latéraux au sein d'une infrastructure.

## 12. Compétences développées

- Adressage IPv4.
- Notation CIDR.
- Calcul des masques de sous-réseaux.
- Calcul des capacités d'adressage.
- Identification des adresses réseau et broadcast.
- Détermination des plages IP utilisables.
- Compréhension des principes de segmentation réseau.
- Résolution de problèmes techniques.
- Documentation technique au format Markdown.

## 13. Conclusion

Ce travail pratique m'a permis de développer mes connaissances en adressage IPv4 et de maîtriser les calculs de sous-réseaux pour les préfixes étudiés.

Grâce à une méthodologie structurée et à plusieurs exercices progressifs, j'ai appris à déterminer les masques de sous-réseaux, les adresses réseau, les adresses de broadcast ainsi que les plages d'adresses IP utilisables.

L'exercice final, réussi en autonomie avec un score de 100 %, valide ma compréhension des notions abordées dans ce TP.

Ces compétences constituent une base pour la poursuite de mon apprentissage en administration réseau, en cybersécurité et dans le cadre de ma préparation au CCNA.

Les prochaines étapes de mon apprentissage porteront notamment sur les VLAN, le routage inter-VLAN, les préfixes inférieurs à /24 et le VLSM (Variable Length Subnet Mask).

## 14. Références techniques complémentaires

- RFC 791 — Internet Protocol : https://www.rfc-editor.org/rfc/rfc791
- RFC 950 — Internet Standard Subnetting Procedure : https://www.rfc-editor.org/rfc/rfc950
- RFC 4632 — Classless Inter-domain Routing (CIDR) : https://www.rfc-editor.org/rfc/rfc4632

---

**Domaine :** Réseaux et cybersécurité

**Niveau :** Bachelor 3 Cybersécurité

**Statut :** TP terminé et validé par un exercice en autonomie.