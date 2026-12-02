# Références Vault reprises d’OKD

Seuls les chemins et noms de propriétés sont versionnés. Les valeurs sont à provisionner dans le Vault de destination ; aucune valeur n’est copiée depuis OKD.

## Immich : clé de sauvegarde (nouvelle)

Le composant Kustomize `infrastructure/03-apps/immich/manifests/backup/` gère `secret/immich-backup` (`api-key`) et le CronJob qui demande un dump à Immich chaque nuit à 03:00 (Europe/Paris). Il appelle le Service Immich directement, sans accès à l’API Kubernetes. Le job ne confirme que l’acceptation de la demande, pas la création du dump.

1. Dans Immich, créer une clé dédiée disposant de la permission de lancer ce job. Dans Vault, donner au rôle `immich-role` un accès en lecture à `secret/data/immich-backup`, sans retirer ses permissions existantes. Provisionner le champ `api-key` sous `secret/immich-backup`. Utiliser l’interface Vault ou une saisie hors historique ; ne pas mettre la valeur dans Git.
2. Décommenter `components: … - backup` dans `infrastructure/03-apps/immich/manifests/kustomization.yaml`, puis synchroniser Immich. Vérifier que l’ExternalSecret `immich-backup-sync` est `Ready`.
3. Lancer un test : `kubectl -n immich create job --from=cronjob/immich-db-backup immich-db-backup-manual`. Vérifier ensuite que le dump apparaît dans `backups/` sur le volume bibliothèque. Ce dump ne sauvegarde pas les photos et n’est pas une copie hors site.

Le job utilise l’UID/GID `48292`, tiré avec `shuf -i 30001-59999 -n 1`.

## Différences conservées volontairement

- **Immich OIDC** : OKD lit `immich-oidc/client-secret` ; ce projet lit déjà le même type de secret via `immich-secrets/oidc-client-secret`. Pas de migration Vault ni de doublon.
- **LiteLLM** : le gateway et la clé dédiée WebUI sont déjà câblés (voir [la procédure](ai-litellm.md)). Ni clé OpenRouter ni compte WebUI de bootstrap OKD ne sont requis : le modèle est local et WebUI garde sa configuration Keycloak.
- **OpenCloud** : OKD externalise aussi des secrets internes qui sont générés et persistés par `opencloud init` ici. Les remplacer sans migration coordonnée pourrait désynchroniser les services d’une instance existante. Les propriétés Vault déjà utilisées (`admin-password`, `calshare-proxy-secret`) restent inchangées.
- **Keycloak, LDAP, Navidrome, Cloudreve, Sure et OVH** : les références nécessaires aux manifestes de ce cluster existent déjà. Pour Sure, l’issuer et le callback sont des valeurs Helm publiques, pas des secrets à recréer dans Vault.
