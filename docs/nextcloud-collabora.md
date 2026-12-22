# Édition Office en ligne dans Nextcloud (Collabora Online)

Nextcloud est déployé via le chart Helm communautaire (`infrastructure/03-apps/nextcloud/nextcloud-app-definition.yaml`).
L'édition de documents **Office en ligne** (Writer, Calc, Impress…) est assurée par
**Collabora Online (CODE)**, déployé comme pod dédié dans le namespace `nextcloud`.

## Pourquoi Collabora plutôt qu'OnlyOffice ?

- Intégration Nextcloud **officielle** via l'app `richdocuments` (maintenue par Nextcloud).
- Léger, adapté à un homelab.
- Le chart Helm nextcloud embarque déjà le sous-chart `collabora-online`, mais il est
  **désactivé** ici : l'image officielle `collabora/code` tourne en **non-root (UID 1001)**
  par défaut, ce qui est requis par la Kyverno `ClusterPolicy/disallow-root-user`
  (action **Enforce**). On déploie donc Collabora manuellement (`manifests/collabora.yaml`)
  pour maîtriser le `securityContext`, les sondes et la network policy Cilium.

## Architecture

| Composant | Rôle |
|---|---|
| `collabora/code:26.04.7.1.1` | Serveur `coolwsd` (Deployment + Service `collabora:9980`). |
| `office.tomlab.fr` | Ingress Cilium + TLS Let's Encrypt (le navigateur charge l'UI ici). |
| `http://collabora:9980` | URL WOPI **interne**, utilisée par le serveur Nextcloud. |
| `richdocuments` | App Nextcloud qui branche les documents sur Collabora. |

Le TLS est terminé par l'Ingress Cilium ; `coolwsd` sert en HTTP interne
(`--o:ssl.enable=false --o:ssl.termination=true`). Nextcloud joint `coolwsd` par
l'URL interne (`wopi_url`) tandis que le navigateur utilise l'URL publique HTTPS
(`public_wopi_url` = `https://office.tomlab.fr`).

## Prérequis avant synchronisation

1. **DNS** : créer un enregistrement `office.tomlab.fr` pointant vers l'IP de
   l'Ingress Cilium (comme `cloud.tomlab.fr`).
2. **Vault** : ajouter le mot de passe de la console d'admin Collabora au secret
   existant (aucune valeur en Git) :

   ```sh
   vault kv patch secret/nextcloud-secrets \
     collabora-admin-password="$(openssl rand -hex 24)"
   ```

   Le champ est consommé par l'`ExternalSecret` `collabora-secrets-sync`
   (secret K8s `collabora-secrets`, isolé de `nextcloud-secrets` pour qu'une clé
   manquante ne bloque pas le reste du déploiement Nextcloud). Le rôle Vault
   `nextcloud-role` doit pouvoir lire `secret/data/nextcloud-secrets`.

## Synchronisation

`nextcloud-prereqs` (wave 10) déploie Collabora, le secret et les policies ;
`nextcloud` (wave 11) déploie le chart et exécute le hook `post-installation`
qui installe/active `richdocuments` et configure le WOPI.

```bash
# Les prerequis d'abord (Collabora + secret), puis l'app Nextcloud.
argocd app sync nextcloud-prereqs
argocd app sync nextcloud
```

Le hook `post-installation` ne s'exécute qu'à l'**installation** de l'app
(pas aux synchronisations suivantes). Si `richdocuments` n'est pas encore
configuré après une mise à jour, le configurer à la main :

```bash
kubectl -n nextcloud exec deploy/nextcloud -c nextcloud -- sh -c '
  php /var/www/html/occ app:install richdocuments || php /var/www/html/occ app:enable richdocuments
  php /var/www/html/occ config:app:set richdocuments wopi_url --value="http://collabora:9980"
  php /var/www/html/occ config:app:set richdocuments public_wopi_url --value="https://office.tomlab.fr"
  php /var/www/html/occ config:app:set richdocuments wopi_allowlist --value="cloud.tomlab.fr,office.tomlab.fr"
'
```

## Vérifications

```bash
# Le pod Collabora est pret (non-root) :
kubectl -n nextcloud get pod -l app=collabora
kubectl -n nextcloud logs deploy/collabora | tail

# Le WOPI est joignable depuis Nextcloud :
kubectl -n nextcloud exec deploy/nextcloud -c nextcloud -- \
  curl -sf http://collabora:9980/hosting/discovery | head

# richdocuments pointe vers le bon serveur :
kubectl -n nextcloud exec deploy/nextcloud -c nextcloud -- \
  php /var/www/html/occ config:app:get richdocuments wopi_url
```

Dans Nextcloud, ouvrir un `.docx`/`.xlsx` : il doit s'ouvrir dans l'éditeur
Collabora embarqué. La console d'admin de Collabora est sur
`https://office.tomlab.fr` avec les identifiants du secret (`admin` /
`collabora-admin-password`).

## Réseau (Cilium)

- `collabora-policy` : Ingress Cilium et pod Nextcloud → `collabora:9980` ;
  egress DNS + `world:443` (coolwsd rappelle Nextcloud via l'URL publique).
- `nextcloud-policy` : egress Nextcloud → `collabora:9980`.

## Limites / notes

- Une seule réplique : `coolwsd` est stateful par session ; l'`aliasgroup1` est
  fixé à `https://cloud.tomlab.fr:443`. Pour scaler, il faudrait passer par un
  déploiement Collabora Enterprise avec routage par session.
- `net.frame_ancestors` autorise l'intégration dans une iframe depuis
  `cloud.tomlab.fr` uniquement.
