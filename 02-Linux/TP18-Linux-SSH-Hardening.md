# TP18 — Audit et durcissement du serveur SSH sous Linux

## Contexte

Dans ce laboratoire, j'ai audité la configuration d'un serveur OpenSSH, mis en place une authentification par clé Ed25519, renforcé les paramètres d'accès et analysé les journaux du service. L'objectif était de réduire les risques liés aux tentatives de connexion non autorisées tout en conservant un accès administrable.

**Date :** 30 décembre 2026  
**Environnement :** Ubuntu, OpenSSH, systemd, terminal Bash.  
**Périmètre :** serveur local, TCP/22, tests sur l'adresse de bouclage `127.0.0.1`. Aucun test sur un système tiers.

## 1. Audit de l'exposition du service

```bash
sudo systemctl status ssh
sudo ss -lntp | grep ':22'
```

![État du service SSH](images/tp18-service-ssh.png)

**Constat :** le service est actif (`active (running)`). La validation de configuration préalable au démarrage apparaît en succès. Le service est déclenché par `ssh.socket` ; l'indication `disabled` du service ne signifie donc pas qu'il est arrêté.

![Écoute TCP sur le port 22](images/tp18-port-22.png)

Le port TCP/22 est en écoute sur `0.0.0.0` (IPv4) et `[::]` (IPv6). Une écoute sur toutes les interfaces constitue une surface d'exposition potentielle ; elle ne prouve pas une accessibilité depuis Internet. L'exposition réseau effective et les règles de filtrage n'ont pas été mesurées.

## 2. Audit initial de la configuration

![Paramètres SSH avant durcissement](images/tp18-audit-initial.png)

| Paramètre | Valeur initiale observée | Analyse |
|---|---|---|
| Port | 22 | Port SSH standard |
| MaxAuthTries | 6 | Nombre maximal de tentatives d'authentification par connexion |
| PermitRootLogin | prohibit-password | Connexion directe de root par mot de passe interdite, mais d'autres méthodes peuvent être autorisées |
| PubkeyAuthentication | yes | Authentification par clé publique autorisée |
| KbdInteractiveAuthentication | no | Authentification interactive clavier désactivée |
| PasswordAuthentication | Non affichée | À vérifier |

Le filtre utilisé dans la capture comporte une erreur d'orthographe sur `passwordauthentication`. La valeur initiale de cette directive n'est donc pas établie par la preuve conservée.

**Risque identifié :** une politique autorisant potentiellement l'accès direct au compte root par clé et un nombre de tentatives supérieur à la cible définie pour le laboratoire. L'audit ne démontre ni une compromission ni une authentification par mot de passe initialement autorisée.

## 3. Mise en place de l'authentification par clé

Une paire de clés Ed25519 a été générée pour le compte local. La clé publique a été enregistrée dans le fichier `authorized_keys` du compte ; la clé privée reste côté client.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/tp18_ed25519
ssh -i ~/.ssh/tp18_ed25519 -o IdentitiesOnly=yes "$USER@127.0.0.1"
```

![Connexion SSH par clé Ed25519](images/tp18-connexion-par-cle.png)

**Résultat observé :** la connexion locale aboutit à l'écran d'accueil Ubuntu. Lors du premier accès, l'empreinte de la clé d'hôte est affichée et l'hôte est ajouté au fichier des hôtes connus. Le journal de 21 h 08 confirme une authentification par clé publique Ed25519.

La clé d'hôte identifie le serveur ; elle ne doit pas être confondue avec la clé d'authentification du compte. La comparaison de l'empreinte avec une source locale de confiance a été abordée pendant le laboratoire, mais la preuve de cette comparaison ne figure pas dans ces sept captures.

## 4. Remédiation : durcissement de la politique SSH

Configuration cible définie dans le fichier `/etc/ssh/sshd_config.d/00-tp18-hardening.conf` :

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
MaxAuthTries 3
```

Le contrôle de syntaxe et le rechargement du service ont été réalisés au cours du laboratoire. Pour éviter une perte d'accès lors d'une modification, la bonne pratique consiste à conserver un accès console ou une connexion de secours et à vérifier la connexion par clé avant le rechargement.

```bash
sudo sshd -t
sudo systemctl reload ssh
```

![Paramètres effectifs après durcissement](images/tp18-audit-apres-durcissement.png)

| Paramètre | Avant | Après (observé) |
|---|---|---|
| MaxAuthTries | 6 | 3 |
| PermitRootLogin | prohibit-password | no |
| PubkeyAuthentication | yes | yes |
| KbdInteractiveAuthentication | no | no |
| PasswordAuthentication | Non affichée | Non affichée |

**Résultat observé :** la connexion directe de root est interdite par la configuration effective et le nombre maximal de tentatives est réduit à trois. L'authentification par clé publique demeure autorisée. La directive `PasswordAuthentication` n'apparaît pas dans cette capture en raison du même filtre mal orthographié ; un test fonctionnel complète toutefois cette vérification.

## 5. Test négatif après remédiation

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive "$USER@127.0.0.1"
```

![Refus de connexion sans clé publique](images/tp18-authentification-refusee.png)

**Résultat observé :**

```text
Permission denied (publickey).
```

La connexion échoue lorsque le client désactive volontairement l'authentification par clé publique. Le serveur annonce la méthode `publickey` dans le refus. Cela démontre que les méthodes par mot de passe et clavier interactif ne permettent pas cette connexion locale dans les conditions du test.

Il reste à conserver une capture d'une nouvelle connexion par clé *après* le dernier rechargement, afin de confirmer simultanément la sécurité de la politique et la continuité d'accès.

## 6. Analyse des journaux de sécurité

```bash
sudo journalctl -u ssh.service --since "2 hours ago" --no-pager
```

![Journaux OpenSSH](images/tp18-journaux-ssh.png)

| Événement observé | Heure locale | Interprétation |
|---|---|---|
| Started ssh.service | 20:50:03 | Démarrage du service |
| Accepted publickey | 21:08:23 | Authentification réussie par clé Ed25519 depuis 127.0.0.1 |
| session opened | 21:08:23 | Ouverture de session utilisateur |
| Received SIGHUP; restarting / Reloaded ssh.service | 21:24:02 | Rechargement de la configuration |
| Reloaded ssh.service | 21:29:34 | Nouveau rechargement du service |

L'analyse permet de corréler les opérations de configuration et les événements de connexion. Le succès de 21 h 08 précède les rechargements : il établit le fonctionnement initial de la clé, mais ne constitue pas un test positif final.

Ces journaux sont ceux d'un laboratoire local. Ils ne démontrent pas une attaque réelle ou une compromission.

## 7. Synthèse des contrôles

| Contrôle | Résultat | Statut |
|---|---|---|
| Service OpenSSH | Actif | Validé |
| Écoute TCP/22 | IPv4 et IPv6 | Observée |
| Audit des paramètres initiaux | Valeurs principales identifiées | Partiel |
| Authentification par clé Ed25519 | Connexion réussie avant durcissement | Validé pour l'état initial |
| Interdiction de root | PermitRootLogin no | Configuration vérifiée |
| Limitation des tentatives | MaxAuthTries 3 | Configuration vérifiée |
| Connexion sans clé | Permission denied (publickey) | Refus validé |
| PasswordAuthentication | Non affichée dans le filtre | Contrôle d'affichage à compléter |
| Connexion par clé après dernier rechargement | Pas de capture conservée | À documenter |
| Journalisation | Démarrage, authentification et rechargements observés | Validé |

## 8. Vérifications complémentaires

Pour compléter les preuves de remédiation :

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|maxauthtries) '
ssh -i ~/.ssh/tp18_ed25519 -o IdentitiesOnly=yes "$USER@127.0.0.1"
```

Autres points à examiner dans un contexte d'entreprise : restriction des accès réseau au serveur, gestion du cycle de vie des clés, surveillance des échecs d'authentification et installation des mises à jour de sécurité. L'écran d'accueil Ubuntu signale des mises à jour disponibles ; leur installation n'est pas documentée ici.

## Bilan technique

Ce laboratoire démontre une démarche d'audit, de remédiation et de validation de la sécurité d'un accès distant sous Linux. La réduction des tentatives autorisées, l'interdiction de connexion directe de root et le refus effectif d'une connexion sans clé contribuent à limiter les risques d'accès non autorisé. La validation finale de la connexion par clé et l'affichage complet des paramètres restent à documenter.

**Compétences mobilisées :** audit de service réseau, authentification par clé publique Ed25519, durcissement OpenSSH, contrôle des paramètres effectifs, tests de contrôle d'accès et analyse des journaux Linux.
