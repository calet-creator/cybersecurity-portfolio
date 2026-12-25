
# TP10 — VLAN, Trunk 802.1Q et routage inter-VLAN

## 1. Contexte

Dans le cadre de ma formation en Bachelor 3 Cybersécurité,
j'ai réalisé un laboratoire réseau sous Cisco Packet Tracer
afin d'approfondir mes connaissances en segmentation réseau,
configuration des VLAN et communication inter-VLAN.

Ce laboratoire s'inscrit également dans ma préparation
aux compétences réseau de la certification Cisco CCNA.

## 2. Objectifs

- Comprendre le fonctionnement des VLAN.
- Segmenter un réseau local en plusieurs réseaux logiques.
- Configurer des ports en mode Access.
- Configurer une liaison Trunk 802.1Q.
- Étudier le routage inter-VLAN avec un routeur Cisco.
- Diagnostiquer les problèmes de connectivité.
- Sauvegarder la configuration des équipements réseau.

## 3. Environnement technique

| Équipement | Modèle | Quantité |
|---|---|---|
| Routeur | Cisco 2911 | 1 |
| Switch | Cisco Catalyst 2960-24TT | 2 |
| Ordinateur | PC-PT | 3 |
| Serveur | Server-PT | 1 |

**Logiciel utilisé :** Cisco Packet Tracer

**Environnement :** laboratoire réseau simulé et autorisé.

## 4. Topologie réseau

![Topologie réseau](images/tp10-topologie.png)

L'architecture est composée de deux switches interconnectés,
d'un routeur, de trois postes clients et d'un serveur.

Le routeur doit permettre la communication entre les
différents VLAN grâce au routage inter-VLAN.

Sur cette capture, la liaison entre le routeur et SW1
apparaît inactive, tandis que les autres liaisons
apparaissent actives.

## 5. Plan d'adressage prévu

| Équipement | VLAN | Adresse IP | Masque |
|---|---|---|---|
| PC1 | 10 | 192.168.10.10 | /24 |
| PC2 | 20 | 192.168.20.10 | /24 |
| PC3 | 10 | 192.168.10.20 | /24 |
| Server0 | 30 | 192.168.30.100 | /24 |

### Segmentation logique

| VLAN | Nom | Réseau prévu |
|---|---|---|
| 10 | IT | 192.168.10.0/24 |
| 20 | RH | 192.168.20.0/24 |
| 30 | SERVEURS | 192.168.30.0/24 |

Cette segmentation permet de séparer les différents
services d'une entreprise et de limiter les domaines
de broadcast.

Le plan d'adressage correspond aux objectifs du laboratoire.
Les captures ne permettent pas de vérifier individuellement
la configuration IP de chaque équipement.

## 6. Création des VLAN

Les VLAN 10, 20 et 30 ont été créés sur les deux switches.

Commandes Cisco IOS correspondant à cette configuration :

```cisco
enable
configure terminal

vlan 10
name IT
exit

vlan 20
name RH
exit

vlan 30
name SERVEURS
exit

end
show vlan brief
```

### Vérification sur SW1

![VLAN SW1](images/tp10-vlan-sw1.png)

La commande `show vlan brief` confirme :

- VLAN 10 IT : actif.
- VLAN 20 RH : actif.
- VLAN 30 SERVEURS : actif.
- Interface Fa0/1 affectée au VLAN 10.
- Interface Fa0/2 affectée au VLAN 20.

### Vérification sur SW2

![VLAN SW2](images/tp10-vlan-sw2.png)

Les trois VLAN sont présents et actifs sur SW2.

Cependant, au moment de cette capture, les interfaces
sont encore affectées au VLAN 1 par défaut.

L'affectation finale des ports Access de SW2 nécessite
donc une vérification complémentaire.

## 7. Configuration des ports Access

Un port Access permet généralement de connecter un
équipement terminal à un VLAN de données.

Exemple de configuration correspondant aux affectations
observées sur SW1 :

```cisco
configure terminal

interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

end
```

Commande de vérification :

```cisco
show vlan brief
```

## 8. Configuration du Trunk 802.1Q

Une liaison Trunk permet de transporter le trafic de
plusieurs VLAN sur une même liaison physique.

Configuration correspondant au trunk observé sur SW1 :

```cisco
configure terminal

interface gigabitEthernet 0/2
switchport mode trunk
switchport trunk allowed vlan 10,20,30
exit

end
show interfaces trunk
```

### Vérification du Trunk

![Vérification du Trunk](images/tp10-trunk-sw1.png)

Les résultats observés sur SW1 sont les suivants :

| Paramètre | Valeur |
|---|---|
| Interface | Gi0/2 |
| Mode | on |
| Encapsulation | 802.1Q |
| Statut | trunking |
| VLAN natif | 1 |
| VLAN autorisés | 10, 20, 30 |
| VLAN actifs | 10, 20, 30 |

Les trois VLAN apparaissent également dans l'état
Spanning Tree Forwarding sur cette interface.

La configuration du trunk sur SW1 est donc confirmée.

## 9. Tests de connectivité

Des tests ICMP ont été réalisés avec la commande ping.

![Tests de connectivité](images/tp10-tests-ping.png)

### Test 1 — Destination 192.168.10.20

```bash
ping 192.168.10.20
```

Résultats :

- Paquets envoyés : 4
- Paquets reçus : 4
- Paquets perdus : 0
- Taux de perte : 0 %

**Statut : réussi.**

La destination répond correctement aux requêtes ICMP.

### Test 2 — Destination 192.168.20.10

```bash
ping 192.168.20.10
```

Résultats :

- Paquets envoyés : 4
- Paquets reçus : 0
- Paquets perdus : 4
- Taux de perte : 100 %

**Statut : échec au moment de la capture.**

### Test 3 — Destination 192.168.30.100

```bash
ping 192.168.30.100
```

Un message `Request timed out` apparaît sur la capture.

**Statut : aucune réponse observée.**

Les statistiques finales de ce test ne sont pas visibles.

### Synthèse des tests

| Destination | Résultat observé |
|---|---|
| 192.168.10.20 | Réussi |
| 192.168.20.10 | Échec |
| 192.168.30.100 | Délai dépassé |

Ces résultats montrent qu'une communication IP est
fonctionnelle vers la première destination.

Cependant, ils ne suffisent pas à démontrer le bon
fonctionnement du routage inter-VLAN.

## 10. Routage inter-VLAN

La méthode étudiée dans ce laboratoire est le
Router-on-a-Stick.

Cette architecture repose sur l'utilisation de
sous-interfaces logiques sur une interface physique
du routeur.

Chaque sous-interface est associée à un VLAN grâce
à l'encapsulation IEEE 802.1Q.

### Passerelles prévues

| VLAN | Passerelle |
|---|---|
| 10 | 192.168.10.1 |
| 20 | 192.168.20.1 |
| 30 | 192.168.30.1 |

La validation complète de cette partie nécessite
des captures supplémentaires montrant les
sous-interfaces du routeur et des pings inter-VLAN réussis.

## 11. Difficultés rencontrées et dépannage

Durant ce laboratoire, plusieurs difficultés ont
été rencontrées :

- Erreurs de syntaxe dans Cisco IOS.
- Échec initial des tests de connectivité.
- Absence de résultat avec `show interfaces trunk`.
- Risque de décalage entre les interfaces configurées
  et les interfaces sélectionnées par le câblage automatique.

Pour diagnostiquer ces problèmes, j'ai étudié les
commandes suivantes :

```cisco
show interfaces status
show vlan brief
show interfaces trunk
show cdp neighbors
```

Cette démarche permet de vérifier :

- L'état des interfaces physiques.
- L'affectation des ports aux VLAN.
- Le fonctionnement des liaisons Trunk.
- L'identification des équipements voisins.

Les problèmes de connectivité ont ensuite été résolus
selon mon bilan de fin de séance.

Les captures disponibles documentent principalement
les étapes intermédiaires du dépannage.

## 12. Sauvegarde de la configuration

La configuration du routeur R1 a été sauvegardée
à l'aide de la commande suivante :

```cisco
copy running-config startup-config
```

![Sauvegarde de la configuration](images/tp10-sauvegarde-r1.png)

Le message `[OK]` confirme la réussite de
l'opération de sauvegarde.

Cette opération permet de conserver la configuration
du routeur après un redémarrage.

Elle ne constitue toutefois pas, à elle seule,
une validation du routage inter-VLAN.

## 13. Intérêt pour la cybersécurité

La segmentation réseau constitue une mesure importante
dans la sécurisation des infrastructures informatiques.

Elle permet notamment de :

- Séparer les services d'une entreprise.
- Isoler logiquement les ressources sensibles.
- Limiter les domaines de broadcast.
- Faciliter la mise en place de politiques de filtrage.
- Améliorer l'organisation et l'administration du réseau.

La segmentation doit être complétée par des mécanismes
de contrôle d'accès, tels que les ACL ou les pare-feu,
afin de contrôler les communications entre les VLAN.

Un VLAN seul ne garantit pas une isolation de sécurité
complète lorsque le routage inter-VLAN est activé.

## 14. Bilan du laboratoire

| Objectif | Statut |
|---|---|
| Création de la topologie | Validé |
| Création des VLAN sur SW1 | Validé |
| Création des VLAN sur SW2 | Validé |
| Affectation des ports Access sur SW1 | Validé |
| Affectation finale des ports sur SW2 | À documenter |
| Trunk 802.1Q sur SW1 | Validé |
| Trunk sur SW2 | À documenter |
| Connectivité vers 192.168.10.20 | Validé |
| Routage inter-VLAN | À documenter |
| Sauvegarde de R1 | Validé |
| Filtrage par ACL | Non documenté |

## 15. Évaluation théorique

- Résultat initial du quiz : 8/10.
- Dernier résultat du quiz : 9/10.
- Progression : de 80 % à 90 %.

Les notions de ports Access et Trunk ont fait
l'objet d'une révision complémentaire.

## 16. Compétences travaillées

- Administration réseau Cisco.
- Configuration des VLAN.
- Segmentation des réseaux locaux.
- Configuration des ports Access et Trunk.
- Encapsulation IEEE 802.1Q.
- Principes du routage inter-VLAN.
- Diagnostic des incidents réseau.
- Utilisation des commandes Cisco IOS.
- Tests de connectivité ICMP.
- Documentation technique.

## 17. Conclusion

Ce laboratoire m'a permis d'approfondir mes connaissances
en segmentation réseau et en configuration des
équipements Cisco.

Les difficultés rencontrées ont également renforcé
ma compréhension du dépannage réseau et de
l'importance des commandes de vérification.

Cette expérience constitue une étape supplémentaire
dans mon apprentissage de la cybersécurité,
de l'administration des infrastructures réseau
et de la préparation au CCNA.

## 18. Prochaine étape

TP11 — Port Security et sécurisation des switches Cisco.

Objectifs :

- Limiter les adresses MAC autorisées.
- Configurer l'apprentissage Sticky MAC.
- Gérer les violations de sécurité.
- Désactiver les interfaces inutilisées.

---

