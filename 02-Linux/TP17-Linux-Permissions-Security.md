# TP17 — Audit et sécurisation des permissions Linux

## Contexte

Dans ce laboratoire, j'ai réalisé un audit local des droits d'accès sur Ubuntu à partir d'un scénario d'entreprise fictif. L'objectif était de détecter un accès excessif à un fichier confidentiel, de corriger les permissions selon le principe du moindre privilège et de contrôler les accès après remédiation.


**Environnement :** Ubuntu, terminal Bash, comptes de test locaux.  
**Périmètre :** répertoire de laboratoire `/opt/tp17`, fichier fictif `confidentiel.txt`, inventaire de permissions spéciales dans `/usr/bin` et `/usr/sbin`.

## 1. Politique d'accès et identités du laboratoire

| Identité | Rôle | Accès attendu au fichier |
|---|---|---|
| `root` | Administrateur | Lecture et écriture |
| `tp17analyste` | Analyste sécurité | Lecture uniquement, via le groupe `tp17securite` |
| `tp17employe` | Employé standard | Aucun accès par défaut |

### Vérification des identités

```bash
id tp17analyste
id tp17employe
getent group tp17securite
```

![Identités et groupes](images/01-users-groups.png)

**Constat :** l'analyste possède l'UID 1001 et appartient au groupe `tp17securite` (GID 1003). L'employé possède l'UID 1002 et n'appartient pas à ce groupe. Cela permet de distinguer les accès légitimes et non légitimes.

## 2. Vulnérabilité constatée

Le fichier confidentiel fictif était initialement détenu par `root:root` avec des permissions `0666` (`-rw-rw-rw-`).

```bash
sudo -u tp17employe cat /opt/tp17/confidentiel.txt
```

![Lecture non autorisée avant remédiation](images/02-vulnerabilite.png)

**Résultat observé :** le compte employé lit le contenu « document confidentiel fictif ».

**Analyse du risque :** la confidentialité est compromise. Les droits d'écriture excessifs permettent aussi potentiellement de modifier le fichier, ce qui menace son intégrité. La modification n'a pas été testée dans les captures conservées.

## 3. Remédiation

La configuration appliquée attribue le fichier à `root:tp17securite` et limite ses droits à `0640`.

```bash
sudo chown root:tp17securite /opt/tp17/confidentiel.txt
sudo chmod 640 /opt/tp17/confidentiel.txt
ls -l /opt/tp17
```

| Identité | Avant (0666) | Après (0640) |
|---|---|---|
| Propriétaire | Lecture / écriture | Lecture / écriture |
| Groupe | Lecture / écriture | Lecture |
| Autres | Lecture / écriture | Aucun droit |

### Test d'accès légitime

```bash
sudo -u tp17analyste cat /opt/tp17/confidentiel.txt
```

![Permissions corrigées et lecture par l'analyste](images/03-permissions-analyste.png)

**Résultat observé :** les permissions affichées sont `-rw-r-----`, le groupe propriétaire est `tp17securite` et l'analyste peut lire le fichier.

### Test d'accès non autorisé

```bash
sudo -u tp17employe cat /opt/tp17/confidentiel.txt
```

![Accès refusé à l'employé](images/04-acces-employe-refuse.png)

**Résultat observé :** `Permission denied`. La restriction de lecture est démontrée sans bloquer l'accès légitime.

## 4. Inventaire des permissions spéciales

### SUID

```bash
sudo find /usr/bin /usr/sbin -type f -perm -4000
```

![Inventaire SUID](images/05-audit-suid.png)

L'inventaire relève notamment `passwd`, `su`, `mount`, `umount` et `pkexec`. Le bit SUID mérite une surveillance, car un programme exécutable peut utiliser l'identité effective de son propriétaire selon les conditions d'exécution.

La présence de ce bit seule ne démontre pas une vulnérabilité. Un audit plus approfondi doit vérifier le propriétaire, les permissions, le paquet d'origine, la version et le besoin fonctionnel de chaque programme.

### SGID et Sticky Bit

```bash
sudo find /usr/bin /usr/sbin -type f -perm -2000
ls -ld /tmp
```

![Inventaire SGID et Sticky Bit](images/06-audit-sgid-stickybit.png)

L'inventaire SGID retourne notamment `crontab`, `ssh-agent`, `chage` et `unix_chkpwd`. Le répertoire `/tmp` affiche `drwxrwxrwt` : le Sticky Bit est actif et limite la suppression ou le renommage des fichiers par les autres utilisateurs du dossier partagé.

La première tentative de recherche contenait une erreur de syntaxe sur `-type`, corrigée lors de la commande affichée ensuite. Aucune modification de binaire système n'est documentée dans les captures.

## 5. Audit sudo : anomalie de syntaxe

![Tentative d'audit sudo](images/07-audit-sudo-erreur.png)

La tentative avec `sudo -l -u tp17employe` produit le message `'--user' flag must be accompanied by a command`. L'option minuscule `-u` désigne l'identité sous laquelle exécuter une commande, tandis que `-U` (majuscule), associée à `-l`, sert à consulter la politique sudo d'un utilisateur.

**Vérifications à refaire :**

```bash
sudo -l -U tp17analyste
sudo -l -U tp17employe
getent group sudo
```

Le résultat de l'audit sudo n'est pas validé : la capture ne démontre pas l'absence de privilèges administratifs. L'appartenance à un groupe ne suffit pas à vérifier toute la politique sudo.

## 6. Révocation d'un accès individuel (ACL)

```bash
sudo setfacl -x u:tp17employe /opt/tp17/confidentiel.txt
sudo -u tp17employe cat /opt/tp17/confidentiel.txt
```

![Révocation de l'ACL et accès refusé](images/08-revocation-acl.png)

**Résultat observé :** après la commande de révocation, la lecture est refusée à l'employé. Ce test confirme l'absence d'accès en lecture à cet instant.

La phase d'octroi temporaire et son efficacité ne sont pas représentées dans les captures conservées. Pour établir une preuve complète, il reste à documenter la présence de l'entrée ACL avec `getfacl` et l'accès temporaire avant révocation.

## 7. Synthèse des résultats

| Contrôle | Résultat observé | Statut |
|---|---|---|
| Séparation des comptes et des groupes | Seul l'analyste appartient à `tp17securite` | Validé |
| Lecture du fichier en 0666 | Accès de l'employé possible | Vulnérabilité constatée |
| Lecture de l'analyste en 0640 | Accès maintenu | Validé |
| Lecture de l'employé en 0640 | Accès refusé | Validé |
| Inventaire SUID et SGID | Fichiers identifiés | Inventaire réalisé |
| Sticky Bit de `/tmp` | Bit actif | Observé |
| Audit sudo | Erreur d'option | À vérifier |
| ACL après révocation | Accès refusé | Validé pour l'état final |
| ACL avant révocation | Pas de preuve conservée | À documenter |

## Bilan technique

Ce laboratoire démontre la correction d'une exposition locale de données par la gestion de la propriété, des groupes et des permissions Linux. Le passage de `0666` à `0640` maintient l'accès en lecture de l'analyste tout en empêchant celui de l'employé.

L'inventaire SUID et SGID et l'observation du Sticky Bit complètent la démarche de contrôle des privilèges. L'audit sudo reste à finaliser et la preuve de l'octroi temporaire de l'ACL reste à documenter. Aucun résultat de challenge autonome ou test d'écriture n'est revendiqué sans preuve.

**Compétences mobilisées :** audit des droits d'accès, identification d'une mauvaise configuration, remédiation par moindre privilège, tests de contrôle d'accès, inventaire de permissions spéciales et révocation d'une autorisation individuelle.
