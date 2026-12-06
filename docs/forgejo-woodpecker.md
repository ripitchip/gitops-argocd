# Forgejo et Woodpecker

Forgejo (`git.tomlab.fr`) héberge les dépôts privés. L'interface web et OAuth restent en HTTPS ; Git peut aussi utiliser SSH sur `ssh.git.tomlab.fr:2222`. Woodpecker (`ci.tomlab.fr`) s'authentifie auprès de Forgejo. Les deux applications Argo CD sont en synchronisation manuelle pour permettre le bootstrap dans le bon ordre.

## Stockage et Vault

- Sur TrueNAS (`10.0.40.10`), sous `/mnt/data/k8s-cluster/pvc-volumes`, provisionner `forgejo-db` et `woodpecker-db` en `999:999`, et `forgejo-data` en `1000:1000`, avec des droits `0700`. Créer `data` et `config` dans `forgejo-data`, également en `1000:1000` et `0700`. Les exports NFS dédiés doivent préserver ces UID/GID (`no_all_squash`, avec `root_squash`), être en lecture-écriture et être limités aux nœuds du cluster (`10.0.60.0/24`). Vérifier l'écriture avec ces UID depuis les nœuds avant la synchro. Ne pas modifier l'export parent partagé.
- Créer les rôles Vault Kubernetes `forgejo-role` et `woodpecker-role`. Lier chacun au seul service account `vault-auth` de son namespace et à une policy `read` sur son seul chemin `secret/data/forgejo` ou `secret/data/woodpecker`.
- Dans `secret/forgejo`, définir `db-password`, `internal-token`, `secret-key` et `jwt-secret` avec des valeurs uniques. Utiliser les générateurs `forgejo generate secret INTERNAL_TOKEN`, `forgejo generate secret SECRET_KEY` et `forgejo generate secret JWT_SECRET` pour les trois secrets Forgejo. Ne pas commiter les valeurs.

## Dépannage : PostgreSQL refuse le propriétaire de `pgdata`

Si la sonde indique `127.0.0.1:5432 - no response`, consulter `kubectl -n forgejo logs deploy/forgejo-db` (ou ajouter `--previous` après un redémarrage). Avec `data directory ... has wrong ownership`, PostgreSQL s'arrête avant d'écouter : le processus tourne en `999:999` et doit voir `pgdata` appartenir à l'UID `999`.

Sur TrueNAS, vérifier les propriétaires numériques :

```sh
p=/mnt/data/k8s-cluster/pvc-volumes/forgejo-db
ls -ldn "$p" "$p/pgdata"
```

Si les répertoires sont réellement mal attribués, corriger leur propriétaire sur TrueNAS (`chown 999:999 "$p" "$p/pgdata"` si les deux existent et sont concernés). Si TrueNAS affiche déjà `999:999` mais qu'un pod montant le PVC voit un autre UID, vérifier le partage dédié effectivement utilisé, sa configuration **Mapall** et le mappage d'identités NFSv4. Ne pas modifier l'export parent partagé, ni supprimer `pgdata` ou le PVC. Une fois la base `Ready`, vérifier que la synchronisation Argo CD passe à la vague Forgejo.

## Bootstrap

1. Vérifier les DNS et la résolution de `git.tomlab.fr` et `ci.tomlab.fr` depuis le cluster. Synchroniser `forgejo`, vérifier les deux Deployments et le certificat TLS.
2. Créer le premier compte admin via la CLI Forgejo, depuis un terminal privé : `kubectl -n forgejo exec -it deploy/forgejo -- forgejo admin user create --admin --username <identifiant> --email <email> --random-password`. Récupérer le mot de passe dans ce terminal et le changer après connexion.
3. Dans les paramètres Forgejo, créer une application OAuth2 confidentielle avec comme URI exacte `https://ci.tomlab.fr/authorize`.
4. Dans `secret/woodpecker`, définir `forgejo-client`, `forgejo-secret`, `admin-user` (l'identifiant Forgejo autorisé), `agent-secret` et `db-password`. Utiliser pour `db-password` un secret aléatoire compatible URL (par exemple 32 octets encodés en hexadécimal), car il est incorporé au DSN PostgreSQL. L'inscription Woodpecker reste fermée.
5. Synchroniser `woodpecker`, vérifier TLS et tester la connexion OAuth avec le compte autorisé. Vérifier que les deux services se joignent via leurs URL publiques depuis le cluster avant d'activer des webhooks. Le port gRPC Woodpecker n'est pas exposé par les Ingress. Le SSH Forgejo utilise un LoadBalancer TCP séparé.

## Accès Git en SSH

1. Synchroniser `forgejo` dans Argo CD et vérifier que `kubectl -n forgejo get svc forgejo-ssh` affiche `10.0.60.201` comme IP externe et `2222/TCP` comme port.
2. Faire pointer le DNS public `ssh.git.tomlab.fr` vers l'IP publique du routeur (DNS seul, sans proxy HTTP). Rediriger `TCP/2222` sur le routeur vers `10.0.60.201:2222`. Ne pas modifier la redirection HTTPS vers `10.0.60.200`.
3. Ajouter sa clé publique dans Forgejo, sous **Paramètres → Clés SSH/GPG**, puis tester depuis l'extérieur avec `ssh -T -p 2222 git@ssh.git.tomlab.fr`.

## Runner et politiques du cluster

Les namespaces appliquent Pod Security `restricted`. Les workloads déployés sont non-root, sans privilèges ni élévation de privilèges, avec seccomp `RuntimeDefault`, toutes les capabilities retirées et des limites CPU/mémoire. Les pods applicatifs n'obtiennent pas de jeton Kubernetes. Les politiques Cilium isolent les bases et limitent les échanges entre les deux applications.

**Aucun agent n'est déployé : les pipelines ne s'exécuteront pas.** Le backend Kubernetes de Woodpecker v3.21.0 renseigne `runAsNonRoot` au niveau du pod, mais le rendu de son contexte de sécurité par conteneur ne renseigne pas ce champ. La politique Kyverno `disallow-root-user` exige explicitement `containers[*].securityContext.runAsNonRoot`. Avant d'activer un agent, utiliser une version qui produit ce champ et tester l'admission de tous les pods générés, y compris les clones et conteneurs auxiliaires. Prévoir un namespace d'exécution isolé et du RBAC minimal. Aucune exception Kyverno, aucun mode privilégié et aucun socket Docker ne sont introduits ici.
