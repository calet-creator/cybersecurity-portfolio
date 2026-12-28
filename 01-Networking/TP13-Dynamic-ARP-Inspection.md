
# TP13 — Dynamic ARP Inspection (DAI)

| Informations | Détails |
|---|---|

| Domaine | Network Security / Blue Team |
| Environnement | Cisco Packet Tracer |
| Certification préparée | CCNA 200-301 |
| Statut | Validation pratique partielle |

---

## 1. Contexte et objectifs

Ce laboratoire porte sur la sécurisation des réseaux locaux contre les associations IP/MAC non conformes à l'aide de Dynamic ARP Inspection (DAI).

Il s'inscrit dans la continuité des laboratoires précédents consacrés aux VLAN, à Port Security et à DHCP Snooping.

### Objectifs

- Comprendre les risques liés à ARP Spoofing.
- Configurer Dynamic ARP Inspection sur un commutateur Cisco.
- Exploiter la table DHCP Snooping Binding.
- Configurer les interfaces Trusted et Untrusted.
- Vérifier le comportement du filtrage ARP.
- Analyser les trames réseau et les anomalies observées.

Tous les tests sont réalisés dans un laboratoire simulé et autorisé.

---

## 2. Environnement technique

### Logiciels utilisés

| Logiciel | Utilisation |
|---|---|
| Cisco Packet Tracer | Simulation réseau |
| Cisco IOS simulé | Configuration du commutateur |
| Visual Studio Code | Documentation technique |
| Git et GitHub | Gestion des versions et portfolio |

### Équipements

| Équipement | Modèle | Fonction |
|---|---|---|
| SW1 | Cisco 2960-24TT | Commutation et sécurité |
| PC1 | PC-PT | Client DHCP légitime |
| PC2 | PC-PT | Client DHCP légitime |
| SRV DHCP | Server-PT | Serveur DHCP légitime |
| PC-ROGUE | PC-PT | Poste de test non enregistré |

### Topologie réseau

![Topologie du laboratoire](images/tp13-topologie.png)

Le laboratoire repose sur un commutateur central reliant quatre équipements appartenant au VLAN 10.

---

## 3. Plan d'adressage

**Réseau :** 192.168.10.0/24

**Masque :** 255.255.255.0

| Équipement | Adresse IPv4 | Attribution | Interface |
|---|---|---|---|
| PC1 | 192.168.10.100 | DHCP | Fa0/1 |
| PC2 | 192.168.10.101 | DHCP | Fa0/2 |
| SRV DHCP | 192.168.10.2 | Statique | Fa0/3 |
| PC-ROGUE | 192.168.10.250 | Statique prévue | Fa0/4 |

Aucune passerelle n'est nécessaire pour les communications locales étudiées.

---

## 4. Principe de Dynamic ARP Inspection

ARP permet de déterminer l'adresse MAC associée à une adresse IPv4 sur un réseau local.

L'absence d'authentification native du protocole ARP expose les équipements à des risques d'usurpation d'identité réseau, notamment ARP Spoofing et ARP Poisoning.

Dynamic ARP Inspection contrôle les messages ARP reçus sur les interfaces Untrusted en exploitant notamment la table DHCP Snooping Binding.

Les interfaces Trusted ne sont pas soumises à cette inspection.

Les équipements utilisant des adresses statiques peuvent nécessiter des ACL ARP adaptées.

DAI complète les mécanismes de sécurité tels que Port Security et DHCP Snooping dans une stratégie de défense en profondeur.

---

## 5. Configuration Cisco

### 5.1. Configuration du VLAN 10

Configuration de référence correspondant à la topologie :

```cisco
enable
configure terminal

vlan 10
exit

interface range fastEthernet 0/1 - 4
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

end
```

Vérification :

```cisco
show vlan brief
```

![Verification du VLAN 10](images/tp13-vlan-verification.png)

Les interfaces Fa0/1 à Fa0/4 appartiennent au VLAN 10, dont le statut est actif.

### 5.2. DHCP Snooping

Configuration de référence reprise du TP12 :

```cisco
configure terminal

ip dhcp snooping
ip dhcp snooping vlan 10

interface fastEthernet 0/3
 ip dhcp snooping trust
exit

interface range fastEthernet 0/1 - 2
 ip dhcp snooping limit rate 10
exit

end
```

Vérification de la table Binding :

```cisco
show ip dhcp snooping binding
```

![Table DHCP Snooping Binding](images/tp13-dhcp-binding.png)

| Adresse MAC | Adresse IPv4 | VLAN | Interface |
|---|---|---|---|
| 00:03:E4:28:E1:C3 | 192.168.10.100 | 10 | Fa0/1 |
| 00:40:0B:92:CA:40 | 192.168.10.101 | 10 | Fa0/2 |

Deux associations DHCP sont présentes, avec une durée de bail de 86400 secondes.

Le PC-ROGUE ne possède aucune association dans cette table.

### 5.3. Activation de Dynamic ARP Inspection

```cisco
configure terminal

interface fastEthernet 0/3
 ip arp inspection trust
exit

ip arp inspection vlan 10

end
```

### Politique de confiance

| Interface | Équipement | Statut |
|---|---|---|
| Fa0/1 | PC1 | Untrusted |
| Fa0/2 | PC2 | Untrusted |
| Fa0/3 | SRV DHCP | Trusted |
| Fa0/4 | PC-ROGUE | Untrusted |

Le port du serveur DHCP est déclaré Trusted dans le cadre de ce laboratoire maîtrisé.

### 5.4. Vérification de DAI

```cisco
show ip arp inspection
show ip arp inspection interfaces
```

![Configuration et interfaces DAI](images/tp13-dai-configuration.png)

Résultats observés :

- VLAN : 10.
- Configuration : Enabled.
- Operation : Active.
- Fa0/3 : Trusted.
- Fa0/1, Fa0/2 et Fa0/4 : Untrusted.

Les vérifications supplémentaires Source MAC, Destination MAC et IP Address sont désactivées.

La configuration DAI est conforme au scénario prévu.

---

## 6. Tests de sécurité

### 6.1. Configuration du PC-ROGUE

Le PC-ROGUE représente un équipement dont l'association IP/MAC est absente de la table DHCP Snooping Binding.

| Paramètre | Valeur |
|---|---|
| Adresse IPv4 | 192.168.10.250 |
| Masque | 255.255.255.0 |
| Passerelle | 0.0.0.0 |
| Interface | Fa0/4 |
| Association DHCP | Absente |

```cmd
ipconfig
```

![Adressage du PC-ROGUE](images/tp13-rogue-adressage.png)

### 6.2. Test de connectivité

```cmd
arp -d
ping 192.168.10.2
arp -a
```

**Résultat attendu :**

Rejet des nouvelles requêtes ARP non conformes provenant du PC-ROGUE.

**Résultat observé :**

![Ping et cache ARP](images/tp13-rogue-ping.png)

| Indicateur | Résultat |
|---|---|
| Paquets envoyés | 4 |
| Paquets reçus | 4 |
| Paquets perdus | 0 |
| Taux de perte | 0 % |

Une association ARP dynamique vers le serveur est également visible :

| Adresse IPv4 | Adresse MAC |
|---|---|
| 192.168.10.2 | 00d0.bc38.16d2 |

Le ping réussi et l'association ARP observée ne permettent pas de démontrer le blocage attendu.

Ce scénario teste une association absente de la table DHCP et ne constitue pas une reproduction complète d'une attaque MITM.

---

## 7. Analyse réseau en mode Simulation

Afin d'identifier l'origine du comportement inattendu, une analyse des échanges ARP a été réalisée en mode Simulation.

### 7.1. Méthodologie

1. Suppression du cache ARP du PC-ROGUE.
2. Vérification de l'absence d'entrées ARP.
3. Lancement d'un ping vers le serveur DHCP.
4. Observation des événements réseau.
5. Analyse des informations PDU sur SW1.

![Panneau de simulation](images/tp13-arp-simulation.png)

### 7.2. Analyse de la PDU

![Analyse PDU sur SW1](images/tp13-analyse-pdu.png)

| Champ | Valeur observée |
|---|---|
| Source | PC-ROGUE |
| Adresse MAC source | 00D0.9724.C69A |
| Adresse MAC destination | FFFF.FFFF.FFFF |
| Adresse IP source ARP | 192.168.10.250 |
| Adresse IP destination ARP | 192.168.10.250 |
| Port entrant | Fa0/4 |
| Ports sortants | Fa0/1, Fa0/2, Fa0/3 |

La trame provient bien d'une interface Untrusted.

Les adresses IP source et destination étant identiques, cette trame est compatible avec une annonce ARP gratuite (Gratuitous ARP).

Elle ne correspond pas directement à une requête de résolution de l'adresse 192.168.10.2.

### 7.3. Observation de la diffusion

![Diffusion de la trame ARP](images/tp13-diffusion-arp.png)

Le commutateur diffuse la trame vers les autres équipements du VLAN 10.

Les croix rouges visibles sur PC1 et PC2 ne constituent pas une preuve de rejet par DAI, puisqu'elles apparaissent sur les équipements destinataires.

Aucun rejet par SW1 n'est démontré par cette capture.

---

## 8. Diagnostic de l'anomalie

### 8.1. Statistiques DAI

```cisco
show ip arp inspection statistics
```

![Statistiques Dynamic ARP Inspection](images/tp13-dai-statistiques.png)

| Compteur | Valeur |
|---|---:|
| Forwarded | 0 |
| Dropped | 0 |
| DHCP Drops | 0 |
| ACL Drops | 0 |
| DHCP Permits | 0 |
| ACL Permits | 0 |
| Source MAC Failures | 0 |
| Destination MAC Failures | 0 |
| IP Validation Failures | 0 |

Malgré les échanges ARP observés, aucun compteur d'inspection n'a augmenté.

### 8.2. Vérifications réalisées

| Hypothèse | Résultat |
|---|---|
| Mauvaise affectation VLAN | Ports correctement affectés |
| DAI désactivé | Enabled / Active |
| Mauvaise politique de confiance | Conforme |
| Table DHCP Binding vide | Deux associations présentes |
| Association DHCP du PC-ROGUE | Absente |
| Ancienne entrée ARP | Cache vidé avant le test en simulation |
| Mauvais câblage | Fa0/4 confirmé par la PDU |
| Limitation de Packet Tracer | Hypothèse plausible |

### 8.3. Interprétation

Une limitation de l'implémentation de Dynamic ARP Inspection ou de ses compteurs dans Cisco Packet Tracer pourrait expliquer l'écart entre le comportement théorique et les résultats observés.

Cette hypothèse reste non confirmée.

Une reproduction sur un équipement physique ou dans un environnement d'émulation plus complet serait nécessaire pour approfondir le diagnostic.

L'analyse de la requête ARP visant directement le serveur et un test comparatif avec et sans DAI restent également à réaliser.

---

## 9. Bilan technique

| Objectif | Résultat |
|---|---|
| Configuration du VLAN 10 | Validée |
| DHCP Snooping Binding | Validé |
| Activation de DAI | Validée |
| Interfaces Trusted et Untrusted | Validées |
| Analyse du cache ARP | Réalisée |
| Analyse des trames et PDU | Réalisée |
| Diagnostic de l'anomalie | Réalisé |
| Blocage du PC-ROGUE | Non démontré |
| Incrémentation des compteurs DAI | Non observée |
| Connectivité légitime après DAI | Non documentée |
| Limitation du simulateur | Hypothèse non confirmée |

**Statut global : validation pratique partielle.**

La configuration du mécanisme de sécurité est confirmée, mais son efficacité réelle n'a pas été démontrée.

---

## 10. Compétences développées

### Réseaux et sécurité

- Configuration de commutateurs Cisco.
- Segmentation réseau avec les VLAN.
- Exploitation de DHCP Snooping Binding.
- Configuration de Dynamic ARP Inspection.
- Gestion des interfaces Trusted et Untrusted.
- Analyse des associations IP/MAC.

### Blue Team et dépannage

- Analyse des trames Ethernet et ARP.
- Analyse des informations PDU.
- Consultation des statistiques de sécurité.
- Formulation et vérification d'hypothèses.
- Diagnostic des écarts entre théorie et pratique.
- Documentation transparente des résultats.

### Préparation CCNA

- Network Access.
- Security Fundamentals.
- Layer 2 Security.
- DHCP Snooping.
- Dynamic ARP Inspection.
- Port Security.

---

## 11. Conclusion

Ce laboratoire a permis de configurer Dynamic ARP Inspection et d'étudier son rôle dans la sécurisation des réseaux locaux.

Les vérifications confirment l'activation de DAI sur le VLAN 10 ainsi que la présence de deux associations DHCP légitimes.

Cependant, le blocage du PC-ROGUE n'a pas été démontré et les compteurs d'inspection sont restés à zéro.

La démarche de dépannage a permis d'écarter plusieurs erreurs de configuration courantes et d'identifier une limitation potentielle du simulateur.

Ce TP souligne l'importance de distinguer l'activation d'un mécanisme de sécurité de la validation effective de son fonctionnement.

---

## Ressources

- [Cisco Networking Academy](https://www.netacad.com/)
- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)
- [Documentation Cisco](https://www.cisco.com/)
- [RFC 826 - Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)

---



---

`Cisco` `CCNA` `Cybersecurity` `Blue Team` `DAI` `ARP`
`DHCP Snooping` `Network Security` `Troubleshooting`
