
# TP09 – Filtrage réseau avec les ACL étendues Cisco

## 1. Contexte du projet

Ce laboratoire s'inscrit dans une démarche d'apprentissage de la sécurité des infrastructures réseau et de préparation à la certification Cisco CCNA.

L'objectif est de mettre en place une infrastructure composée de deux réseaux locaux interconnectés, puis de préparer une politique de filtrage des communications à l'aide des listes de contrôle d'accès étendues (ACL).

La première étape consiste à vérifier l'accessibilité des services réseau avant l'application des restrictions de sécurité.

## 2. Objectifs techniques

- Mettre en place une infrastructure réseau sous Cisco Packet Tracer.
- Interconnecter deux réseaux locaux à l'aide d'un routeur Cisco.
- Intégrer un serveur web dans l'infrastructure.
- Vérifier l'accessibilité du service HTTP depuis un poste client.
- Préparer le filtrage des communications avec des ACL étendues.
- Comprendre le contrôle des flux réseau selon les protocoles et les ports.

## 3. Environnement technique

| Équipement | Modèle | Quantité |
|---|---|---:|
| Routeur R1 | Cisco 2911 | 1 |
| Switches SW1 et SW2 | Cisco 2960-24TT | 2 |
| Postes clients | PC-PT | 3 |
| Serveur web | Server-PT | 1 |

**Logiciel utilisé :** Cisco Packet Tracer.

## 4. Architecture réseau

L'infrastructure repose sur deux réseaux locaux interconnectés par le routeur R1.

Le premier switch, SW1, relie les postes clients PC1 et PC2. Le second switch, SW2, relie le poste PC3 et le serveur web Server0.

Le routeur assure l'interconnexion entre les deux parties de l'infrastructure.

![Topologie réseau du laboratoire](images/tp09-topologie.png)

*Figure 1 – Architecture réseau réalisée sous Cisco Packet Tracer.*

Les indicateurs verts visibles sur la topologie montrent que les liaisons réseau sont actives.

## 5. Vérification de l'accès au serveur web

Avant la mise en place d'une politique de filtrage, un test de communication applicative est effectué depuis le poste PC1.

Le navigateur intégré à Cisco Packet Tracer permet d'accéder au serveur web à l'adresse suivante :

`http://192.168.20.100`

![Accès HTTP au serveur depuis PC1](images/tp09-acces-http.png)

*Figure 2 – Accès au serveur web depuis le poste PC1.*

L'affichage de la page web par défaut de Cisco Packet Tracer confirme que le serveur répond aux requêtes HTTP du poste client.

Ce test permet de valider :

- L'accessibilité du serveur depuis PC1.
- Le fonctionnement du service HTTP.
- La communication entre les deux parties de l'infrastructure.
- L'existence d'un état de référence avant l'application du filtrage.

## 6. Politique de sécurité envisagée

Les ACL étendues permettent de contrôler les communications réseau selon plusieurs critères :

- L'adresse IP source.
- L'adresse IP de destination.
- Le protocole utilisé.
- Les ports source et destination pour TCP et UDP.

La politique de sécurité envisagée consiste à restreindre certains accès au serveur web tout en maintenant les communications autorisées.

| Source | Destination | Protocole | Action prévue |
|---|---|---|---|
| PC1 | Serveur web | HTTP – TCP 80 | Refuser |
| PC1 | Serveur web | HTTPS – TCP 443 | Autoriser |
| PC1 | Serveur web | ICMP | Refuser |
| PC2 | Serveur web | IP | Autoriser |

Cette politique constitue la prochaine étape du laboratoire. Son application et sa validation restent à documenter.

## 7. Résultats obtenus

| Test | Résultat |
|---|---|
| Mise en place de la topologie | Validé |
| État des liaisons réseau | Actives |
| Accès HTTP depuis PC1 | Validé |
| Disponibilité du service HTTP | Validée |
| Configuration des ACL étendues | Non documentée |
| Filtrage HTTP, HTTPS et ICMP | Non validé |

## 8. Analyse de sécurité

La vérification de la connectivité initiale constitue une étape essentielle avant le déploiement d'une politique de sécurité réseau.

Elle permet de disposer d'un état de référence et de faciliter le diagnostic en cas de problème après l'application des règles de filtrage.

Les ACL étendues représentent un mécanisme de contrôle granulaire des flux réseau. Elles contribuent à limiter les communications non autorisées et à réduire la surface d'exposition des services internes.

Cependant, leur efficacité doit être confirmée par des tests de communication après leur application.

## 9. Compétences mobilisées

- Conception d'une topologie réseau.
- Manipulation d'équipements Cisco.
- Utilisation de Cisco Packet Tracer.
- Vérification de la connectivité réseau.
- Validation d'un service applicatif HTTP.
- Analyse des besoins de filtrage réseau.
- Documentation technique d'une infrastructure.

## 10. Conclusion

Ce laboratoire a permis de mettre en place une infrastructure réseau composée de deux réseaux locaux interconnectés et d'un serveur web.

Le test réalisé depuis PC1 confirme l'accessibilité du service HTTP à travers l'infrastructure.

Cette première phase constitue une base pour la mise en œuvre des ACL étendues Cisco et la sécurisation des communications réseau.

La prochaine étape consistera à appliquer les règles de filtrage, à vérifier leur comportement et à analyser les résultats obtenus.

---


