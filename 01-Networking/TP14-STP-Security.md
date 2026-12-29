
# TP14 — STP Security : BPDU Guard et Root Guard

## 1. Contexte et objectifs

Ce laboratoire porte sur la sécurisation d'une infrastructure Ethernet Cisco contre les modifications non autorisées de la topologie Spanning Tree Protocol (STP).

Les objectifs sont les suivants :

- Observer l'impact d'un commutateur non autorisé sur l'élection du Root Bridge.
- Sécuriser les ports d'accès avec PortFast et BPDU Guard.
- Diagnostiquer et restaurer une interface en état err-disabled.
- Configurer Root Guard et analyser son comportement.
- Vérifier la disponibilité des communications légitimes.

**Domaine :** sécurité réseau — Layer 2 Security  
**Environnement :** Cisco Packet Tracer  


## 2. Environnement technique

### Topologie réseau

![Topologie du laboratoire](images/tp14-topologie.png)

L'infrastructure repose sur trois commutateurs interconnectés en triangle, deux postes utilisateurs et un commutateur non autorisé utilisé pour les tests de sécurité.

### Équipements

| Équipement | Modèle | Fonction |
|---|---|---|
| SW1 | Cisco 2960-24TT | Root Bridge légitime |
| SW2 | Cisco 2960-24TT | Commutateur d'accès |
| SW3 | Cisco 2960-24TT | Commutateur d'accès |
| SW-ROGUE | Cisco 2960-24TT | Commutateur non autorisé simulé |
| PC1 | PC-PT | Poste utilisateur |
| PC2 | PC-PT | Poste utilisateur |

### Plan d'adressage

| Équipement | Adresse IPv4 | Masque | VLAN |
|---|---|---|---|
| PC1 | 192.168.10.10 | /24 | 10 |
| PC2 | 192.168.10.20 | /24 | 10 |

### Priorités STP

| Commutateur | Priorité |
|---|---:|
| SW1 | 4096 |
| SW2 | 8192 |
| SW3 | 12288 (prévue) |
| SW-ROGUE | 0 |

## 3. Validation de la connectivité initiale

Les liaisons inter-switches transportent le VLAN 10. Les postes utilisateurs sont connectés à des interfaces en mode access.

Un test ICMP est effectué vers PC2 :

```bash
ping 192.168.10.20
```

![Test de connectivité initial](images/tp14-ping-initial.png)

Résultat :

- 4 paquets envoyés.
- 4 paquets reçus.
- 0 % de perte.

La connectivité initiale est opérationnelle.

## 4. Simulation d'un changement non autorisé de Root Bridge

SW-ROGUE est configuré avec une priorité STP inférieure à celle de SW1.

```cisco
spanning-tree vlan 10 priority 0
```

Après son introduction dans le réseau, les informations STP sont examinées :

```cisco
show spanning-tree vlan 10
```

### Observation sur SW1

![Modification du Root Bridge sur SW1](images/tp14-sw1-root-change.png)

| Indicateur | Valeur observée |
|---|---|
| Priorité effective du Root Bridge | 10 |
| Adresse MAC du Root Bridge | 0001.9665.3ABE |
| Priorité effective de SW1 | 4106 |
| Root Port | Fa0/1 |
| Coût du chemin | 38 |

SW1 perd son rôle de Root Bridge.

### Observation sur SW-ROGUE

![SW-ROGUE élu Root Bridge](images/tp14-rogue-root-bridge.png)

La sortie STP confirme :

```text
This bridge is the root
```

SW-ROGUE devient le nouveau Root Bridge du VLAN 10.

**Résultat :** la modification non autorisée de l'élection STP est démontrée. Cette situation présente un risque pour la stabilité et la disponibilité du réseau.

Aucune interception de trafic n'a été démontrée.

## 5. Sécurisation des ports avec PortFast et BPDU Guard

### Configuration

Les interfaces Fa0/3 et Fa0/4 de SW2 sont configurées en mode access dans le VLAN 10, avec PortFast et BPDU Guard.

```cisco
interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

![Configuration BPDU Guard](images/tp14-bpduguard-config.png)

### Vérification de PortFast

```cisco
show spanning-tree interface fa0/3 detail
```

![Vérification PortFast](images/tp14-portfast.png)

La sortie confirme que Fa0/3 est en mode PortFast et en état Designated Forwarding.

Le Root Bridge indiqué correspond de nouveau à SW1.

### Observation de la désactivation du port

L'état de Fa0/4 est examiné :

```cisco
show interfaces fa0/4
```

![Interface Fa0/4 en état err-disabled](images/tp14-bpduguard-errdisabled.png)

Résultat observé :

```text
FastEthernet0/4 is down,
line protocol is down (err-disabled)
```

L'interface Fa0/4 est désactivée.

Ce comportement est cohérent avec le fonctionnement attendu de BPDU Guard. Toutefois, les journaux confirmant explicitement la cause de la désactivation ne sont pas disponibles.

### Vérification des communications légitimes

![Tests de connectivité PC1](images/tp14-bpduguard-ping.png)

| Indicateur | Test 1 | Test 2 |
|---|---:|---:|
| Paquets envoyés | 4 | 4 |
| Paquets reçus | 4 | 4 |
| Perte | 0 % | 0 % |
| Latence moyenne | 9 ms | 0 ms |

Les communications légitimes sont opérationnelles lors des deux tests ICMP.

Ces mesures ne permettent pas d'exclure une interruption transitoire entre les tests.

## 6. Récupération de l'interface err-disabled

Après suppression de la cause de la désactivation, la procédure de récupération manuelle consiste à réinitialiser l'interface.

```cisco
interface fastEthernet 0/4
 shutdown
 no shutdown
```

Vérification :

```cisco
show interfaces status
```

![Récupération de Fa0/4](images/tp14-port-recovery.png)

| Interface | État observé | VLAN / Mode |
|---|---|---|
| Fa0/1 | connected | trunk |
| Fa0/2 | connected | trunk |
| Fa0/3 | connected | 10 |
| Fa0/4 | notconnect | 10 |

Fa0/4 n'est plus en état err-disabled.

L'état notconnect indique l'absence de liaison physique active sur cette interface.

**Résultat :** la sortie de l'état err-disabled est confirmée.

## 7. Configuration et test de Root Guard

### Configuration

BPDU Guard et PortFast sont retirés de Fa0/4 afin d'étudier Root Guard indépendamment.

```cisco
interface fastEthernet 0/4
 no spanning-tree bpduguard enable
 no spanning-tree portfast
 spanning-tree guard root
```

![Configuration Root Guard](images/tp14-rootguard-config.png)

La configuration confirme :

- Root Guard actif sur Fa0/4.
- PortFast et BPDU Guard maintenus sur Fa0/3.

### Vérification des états STP

```cisco
show spanning-tree vlan 10
show spanning-tree inconsistentports
show interfaces status
```

![Vérification Root Guard](images/tp14-rootguard-verification.png)

| Indicateur | Résultat observé |
|---|---|
| Root Bridge | SW1 |
| Priorité effective | 4106 |
| Adresse MAC du Root Bridge | 00D0.58A0.22A0 |
| Root Port de SW2 | Fa0/1 |
| Rôle de Fa0/4 | Designated |
| État STP de Fa0/4 | Forwarding |
| État physique | connected |
| Ports inconsistent | 0 |

SW1 conserve son rôle de Root Bridge au moment de la vérification.

Cependant, Fa0/4 reste en état Forwarding et aucun port root-inconsistent n'est détecté.

### Seconde vérification

![État STP après le test](images/tp14-rootguard-recovery.png)

La seconde vérification confirme le maintien de SW1 comme Root Bridge et l'absence de port inconsistent.

**Résultat :** la configuration de Root Guard est validée, mais son déclenchement et sa récupération automatique ne sont pas démontrés.

## 8. Analyse technique et limites

Les tests ont permis d'observer une modification effective du Root Bridge en présence d'un commutateur non autorisé.

La configuration des protections STP est confirmée. L'état err-disabled de Fa0/4 et sa restauration sont également observés.

Deux limites subsistent :

- Absence de journal système confirmant BPDU Guard comme cause exacte de l'état err-disabled.
- Absence de preuve du déclenchement de Root Guard en présence d'une BPDU supérieure.

Concernant Root Guard, plusieurs hypothèses restent à vérifier :

- Priorité de SW-ROGUE au moment du test.
- Réception effective d'une BPDU supérieure sur Fa0/4.
- Moment de réalisation des captures.
- Comportement de l'implémentation STP dans Packet Tracer.

Aucune limitation du simulateur n'est formellement démontrée.

Un test complémentaire devra reproduire les conditions de réception d'une BPDU supérieure et vérifier le passage en état root-inconsistent avant d'observer la récupération automatique.

## 9. Bilan technique

| Test | Statut |
|---|---|
| Construction de la topologie | Validé |
| Configuration VLAN et trunks sur SW2 | Validé |
| Connectivité initiale | Validé |
| Modification du Root Bridge | Validé |
| Élection de SW-ROGUE | Validé |
| Configuration PortFast | Validé |
| Configuration BPDU Guard | Validé |
| Désactivation de Fa0/4 | Observée |
| Attribution formelle à BPDU Guard | À confirmer |
| Connectivité légitime lors des tests | Validé |
| Sortie de l'état err-disabled | Validé |
| Configuration Root Guard | Validé |
| Maintien du Root Bridge légitime | Observé |


**Statut global : validation partielle.**

## 10. Compétences développées

- Administration des commutateurs Cisco.
- Analyse des topologies STP.
- Identification d'un changement non autorisé de Root Bridge.
- Configuration des protections de couche 2.
- Diagnostic et récupération d'interfaces err-disabled.
- Vérification de la disponibilité réseau.
- Analyse critique des résultats expérimentaux.
- Documentation technique des configurations et incidents.

## 11. Conclusion

Ce laboratoire a permis d'observer les risques associés à l'introduction d'un commutateur non autorisé dans une infrastructure Ethernet.

PortFast, BPDU Guard et Root Guard ont été configurés afin d'étudier la sécurisation de la topologie STP.

Les résultats démontrent plusieurs étapes de configuration, de diagnostic et de récupération réseau. La validation comportementale complète de Root Guard reste à réaliser.

Ce projet contribue au développement de compétences en administration réseau, sécurisation des infrastructures et diagnostic d'incidents de couche 2.

---

Projet personnel réalisé dans un environnement de laboratoire simulé et autorisé, dans le cadre d'un parcours de formation en cybersécurité.
