
# TP12 — Sécurisation DHCP avec DHCP Snooping

**Formation :** Bachelor 3 Cybersécurité — Préparation CCNA  
**Date :** 27 décembre 2026  
**Environnement :** Cisco Packet Tracer  
**Quiz :** 8/10

---

## 1. Contexte

Dans un réseau local, DHCP permet aux postes de recevoir automatiquement leur configuration IPv4.

Un serveur DHCP non autorisé peut distribuer une configuration incorrecte, notamment une passerelle ou un DNS inadapté.

Ce laboratoire étudie la protection offerte par DHCP Snooping sur un commutateur Cisco.

Tous les tests sont réalisés dans un environnement simulé et autorisé.

## 2. Objectifs

- Configurer un réseau local segmenté par VLAN.
- Mettre en place un service DHCP légitime.
- Diagnostiquer un échec d'attribution IPv4.
- Distinguer les interfaces Trusted et Untrusted.
- Activer DHCP Snooping.
- Limiter le débit des messages DHCP.
- Vérifier la table de liaison DHCP.
- Tester le refus d'une attribution provenant du serveur non autorisé.

## 3. Environnement et topologie

| Équipement | Rôle | Interface SW1 prévue |
|---|---|---|
| SW1 Cisco 2960-24TT | Commutation et filtrage DHCP | — |
| PC1 | Client DHCP | Fa0/1 |
| PC2 | Client DHCP | Fa0/2 |
| SRV DHCP | Serveur légitime | Fa0/3 |
| SRV ROGUE | Serveur non autorisé | Fa0/4 |

### Topologie du laboratoire

![Topologie du laboratoire](images/01-topologie.png)

Les quatre liens apparaissent actifs sur la capture. Le port Fa0/1 est également confirmé par la table Binding.

## 4. Plan d'adressage

| Élément | Configuration prévue |
|---|---|
| VLAN | 10 — USERS |
| Réseau | 192.168.10.0/24 |
| Masque | 255.255.255.0 |
| Serveur légitime | 192.168.10.2 |
| Serveur Rogue | 192.168.10.3 |
| Plage légitime | 192.168.10.100 à 192.168.10.149 |
| Plage Rogue prévue | 192.168.10.200 à 192.168.10.229 |

Aucun routeur n'est nécessaire pour les communications au sein de ce VLAN.

Les plages ci-dessus correspondent au plan du laboratoire ; les captures ne montrent pas les écrans de configuration des pools.

## 5. Rappels théoriques

### 5.1. DHCP et DORA

Le protocole DHCP (Dynamic Host Configuration Protocol) permet d'attribuer automatiquement une configuration réseau aux clients.

Le processus DORA comporte quatre étapes :

1. **Discover** : le client recherche un serveur DHCP.
2. **Offer** : le serveur propose une configuration.
3. **Request** : le client demande le bail proposé.
4. **Acknowledgment (ACK)** : le serveur confirme le bail.

DHCP utilise le protocole UDP :

- Port 67 : serveur DHCP.
- Port 68 : client DHCP.

### 5.2. APIPA

Une adresse dans le réseau `169.254.0.0/16` peut être attribuée automatiquement lorsqu'un client ne reçoit pas de bail DHCP.

Cette adresse ne permet pas de communiquer directement avec le serveur du réseau `192.168.10.0/24` dans ce laboratoire.

### 5.3. DHCP Snooping

DHCP Snooping est un mécanisme de sécurité de niveau 2.

Le commutateur inspecte les messages DHCP et filtre les réponses serveur reçues sur les ports non fiables.

Les interfaces Trusted sont réservées aux chemins autorisés vers les serveurs DHCP.

La table Binding associe notamment :

- L'adresse MAC.
- L'adresse IP.
- La durée du bail.
- Le VLAN.
- L'interface physique.

## 6. Configuration du VLAN

### 6.1. Création du VLAN 10

Configuration de référence utilisée pour le laboratoire :

```cisco
enable
configure terminal

vlan 10
 name USERS
exit

interface range fa0/1 - 4
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

end
```

### 6.2. Commandes de vérification

```cisco
show vlan brief
show interfaces status
```

Ces commandes permettent de vérifier l'appartenance des interfaces au VLAN et leur état opérationnel.

## 7. Dépannage de l'attribution DHCP

### 7.1. Problème initial

PC1 présentait initialement l'adresse automatique suivante :

```text
169.254.255.195
```

Le ping vers le serveur DHCP échouait avec le message :

```text
Request timed out.
```

Cette adresse APIPA indiquait un échec d'attribution DHCP.

### 7.2. Diagnostic

Les éléments à vérifier étaient :

- La configuration IPv4 du serveur DHCP.
- L'activation du service DHCP.
- La configuration du pool d'adresses.
- L'appartenance des interfaces au VLAN 10.
- L'état des connexions physiques.

Après vérification de la configuration, une adresse `192.168.10.1` a été obtenue et le ping a fonctionné.

Cette adresse ne correspondait toutefois pas à la plage prévue.

Un pool par défaut était une hypothèse, non une cause démontrée.

### 7.3. Vérification de l'adressage

La configuration a ensuite permis d'observer l'adresse `192.168.10.100` avec un masque /24.

```bash
ipconfig
```

![Configuration IPv4](images/02-adressage.png)

| Paramètre | Valeur observée |
|---|---|
| Adresse IPv4 | 192.168.10.100 |
| Masque | 255.255.255.0 |
| Passerelle | 0.0.0.0 |

### 7.4. Test de connectivité

```bash
ping 192.168.10.2
```

![Test de connectivité](images/03-ping.png)

Résultats :

| Indicateur | Valeur |
|---|---|
| Paquets envoyés | 4 |
| Paquets reçus | 4 |
| Paquets perdus | 0 |
| Taux de perte | 0 % |
| Temps moyen | 1 ms |

La connectivité locale vers le serveur DHCP est confirmée.

PC2 a également présenté un échec DHCP pendant le dépannage ; sa résolution n'est pas démontrée par les captures fournies.

## 8. Activation de DHCP Snooping

### 8.1. Configuration du commutateur SW1

```cisco
enable
configure terminal

ip dhcp snooping
ip dhcp snooping vlan 10

interface fa0/3
 ip dhcp snooping trust
exit

interface range fa0/1 - 2
 ip dhcp snooping limit rate 10
exit

end
```

### 8.2. Rôle des interfaces

| Interface | Équipement | Statut attendu |
|---|---|---|
| Fa0/1 | PC1 | Untrusted |
| Fa0/2 | PC2 | Untrusted |
| Fa0/3 | Serveur DHCP légitime | Trusted |
| Fa0/4 | Serveur DHCP Rogue | Untrusted |

Le port du serveur légitime est déclaré fiable.

Les ports clients restent non fiables et limités à dix messages DHCP par seconde.

Le port du serveur Rogue doit rester non fiable, conformément au comportement par défaut.

### 8.3. Vérification

```cisco
show ip dhcp snooping
```

![Vérification DHCP Snooping](images/04-snooping.png)

La capture confirme :

- L'activation globale de DHCP Snooping.
- L'activation sur le VLAN 10.
- Le statut Trusted de Fa0/3.
- Le statut Untrusted de Fa0/1 et Fa0/2.
- La limitation à 10 paquets DHCP par seconde sur les ports clients.
- L'activation de l'insertion de l'Option 82 à ce stade.

## 9. Dépannage de la table Binding

### 9.1. Problème rencontré

La commande suivante indiquait initialement zéro entrée :

```cisco
show ip dhcp snooping binding
```

Résultat initial :

```text
Total number of bindings: 0
```

Un bail obtenu avant l'activation du filtrage ou un problème de compatibilité de l'Option 82 peuvent expliquer ce symptôme.

### 9.2. Procédure de dépannage

La procédure proposée consistait à désactiver l'insertion de l'Option 82 dans ce laboratoire :

```cisco
configure terminal
no ip dhcp snooping information option
end
```

Puis à renouveler le bail DHCP du client :

```bash
ipconfig /release
ipconfig /renew
ipconfig
```

Après dépannage, une entrée a été observée.

La cause exacte de la table initialement vide et l'état final de l'Option 82 ne sont pas établis par les captures.

### 9.3. Résultat final

```cisco
show ip dhcp snooping binding
```

![Table DHCP Snooping Binding](images/tp12dhcp-binding.png)

| Champ | Valeur observée |
|---|---|
| Adresse MAC | 00:03:E4:28:E1:C3 |
| Adresse IPv4 | 192.168.10.101 |
| Durée du bail | 86400 secondes |
| Durée en heures | 24 heures |
| Type | dhcp-snooping |
| VLAN | 10 |
| Interface | FastEthernet0/1 |
| Nombre total de bindings | 1 |

Le commutateur a correctement enregistré une association DHCP entre l'adresse MAC, l'adresse IP, le VLAN et l'interface du client.

## 10. Test du serveur DHCP non autorisé

### 10.1. Objectif

Vérifier le comportement du réseau lorsqu'un serveur DHCP non autorisé tente de fournir une configuration IPv4 à un client.

### 10.2. Conditions du test

Les conditions suivantes ont été confirmées :

- DHCP Snooping activé.
- Serveur DHCP légitime désactivé.
- Serveur DHCP Rogue actif et connecté.
- Client configuré pour obtenir une adresse automatiquement.

### 10.3. Renouvellement du bail

Sur le client :

```bash
ipconfig /release
ipconfig /renew
```

![Échec de renouvellement DHCP](images/tp12echec dhcp.png)

Résultat observé :

```text
DHCP request failed.
```

### 10.4. Analyse du résultat

Le client ne reçoit pas de nouvelle adresse IPv4 après la libération de son bail.

Ce résultat est cohérent avec le filtrage attendu du serveur Rogue sur un port non fiable.

Un test comparatif sans DHCP Snooping et une trace des offres rejetées permettraient d'isoler formellement la cause du refus.

## 11. Bilan et limites

### 11.1. Résultats techniques

| Test | Résultat |
|---|---|
| Création de la topologie | Observée |
| État des connexions physiques | Actif |
| Dépannage APIPA | Réussi |
| Adressage IPv4 | Validé |
| Ping vers le serveur légitime | Réussi |
| Activation DHCP Snooping | Validée |
| Configuration des ports Trusted et Untrusted | Validée |
| Limitation du débit DHCP | Validée |
| Table DHCP Binding | Une entrée observée |
| Renouvellement avec Rogue seul | Échec observé, conditions confirmées |




## 12. Compétences développées et conclusion

### Compétences réseaux

- Configuration de commutateurs Cisco.
- Segmentation réseau avec les VLAN.
- Adressage IPv4.
- Configuration DHCP.
- Diagnostic de connectivité.
- Utilisation des commandes Cisco IOS.

### Compétences cybersécurité

- Sécurisation des réseaux locaux.
- Identification des risques liés aux serveurs DHCP frauduleux.
- Configuration de DHCP Snooping.
- Gestion des interfaces Trusted et Untrusted.
- Analyse d'une table DHCP Binding.
- Limitation du débit des messages DHCP.

### Compétences professionnelles

- Résolution méthodique d'incidents réseau.
- Analyse et interprétation des résultats.
- Documentation technique.
- Constitution d'un portfolio GitHub.
- Préparation à la certification Cisco CCNA.

### Conclusion

Ce TP permet de pratiquer la configuration Cisco, l'analyse d'adressage, le dépannage DHCP et la vérification d'une protection de niveau 2.

Les résultats montrent une configuration DHCP Snooping opérationnelle pour l'apprentissage d'un bail et un refus d'attribution dans le scénario Rogue testé.

Les difficultés rencontrées, notamment l'adressage APIPA et la table Binding initialement vide, ont permis de travailler la méthodologie de dépannage réseau.

La prochaine étape consiste à exploiter la table DHCP Snooping Binding pour Dynamic ARP Inspection et à compléter les tests comparatifs.

---

