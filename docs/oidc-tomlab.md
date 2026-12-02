# Bascule OIDC vers `auth.tomlab.fr`

L’issuer canonique est `https://auth.tomlab.fr/realms/foobarbaz`. Le realm, les identifiants clients, les groupes et les UID/GID Kubernetes ne changent pas. Le domaine de chaque application reste indépendant de celui de Keycloak : ne pas remplacer systématiquement `foobarbaz.fr` dans les callbacks ou les cookies.

## Avant la synchronisation

1. Vérifier depuis le navigateur et depuis le cluster que `auth.tomlab.fr` pointe vers le Keycloak voulu et présente un certificat valide. Si OKD utilise aussi ce nom, décider quel cluster sert l’issuer avant de basculer le DNS. Deux Keycloak indépendants ne sont pas interchangeables, même avec le même nom DNS.
2. Vérifier dans le realm `foobarbaz` que le champ **Frontend URL** est vide ou vaut `https://auth.tomlab.fr`. Vérifier les clients, leurs secrets dans Vault et leurs URI de redirection exactes d’après les manifestes. Exemples : Argo CD `https://argocd.tomlab.fr/auth/callback`, Sure `https://budget.tomlab.fr/auth/openid_connect/callback`. Ne pas ajouter de wildcard pour la migration. Garder un accès de secours à Argo CD avant de tester le SSO.
3. Après la synchro de Keycloak, vérifier la découverte :

   ```sh
   curl -fsS https://auth.tomlab.fr/realms/foobarbaz/.well-known/openid-configuration \
     | jq -e '.issuer == "https://auth.tomlab.fr/realms/foobarbaz"'
   ```

## Après la synchronisation

- Redémarrer les workloads qui lisent les ConfigMaps via `envFrom` (notamment Poll et Immich) si leurs pods n’ont pas été recréés. Pour Cloudreve, vérifier que l’ExternalSecret a réconcilié la configuration avant de recharger l’application. Pour Jellyfin, vérifier que le job de configuration SSO a bien été rejoué.
- Tester Argo CD puis les autres clients en navigation privée. Les sessions ou refresh tokens émis par l’ancien issuer peuvent nécessiter une nouvelle connexion.
- Sure lit l’issuer et le callback dans les valeurs Helm. Les propriétés `oidc-issuer` et `oidc-redirect-uri` ne sont plus requises dans Vault ; les identifiants clients restent gérés par External Secrets.
