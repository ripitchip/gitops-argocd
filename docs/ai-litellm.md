# llama.cpp et LiteLLM

`llama.cpp` sert un seul GGUF (`bartowski/gemma-4-12B-it-GGUF:Q5_K_M`) sur un GPU NVIDIA. LiteLLM l’expose sous `local-gemma` et expose séparément `gpt-6.2-sol`, `gpt-6.2-astra` et `gpt-6-luna` via OAuth Codex, ainsi qu’une liste explicite de modèles OpenRouter. Le gateway conserve le SSO Keycloak, la base PostgreSQL et les clés virtuelles en libre-service. Open WebUI garde son URL et ses données ; Open WebUI utilise une clé virtuelle limitée à `local-gemma`. L’IA reste désactivée dans Sure, qui ne dépend pas de LiteLLM.

## Préparer le déploiement

1. Vérifier la capacité du GPU (le manifeste reprend le contexte de 65 536 tokens du setup OKD), ainsi que le DNS/TLS de `llm.tomlab.fr`. Si OKD utilise toujours ce nom, décider vers quel cluster le faire pointer avant la bascule. Dans Keycloak, créer ou vérifier le client confidentiel `litellm` avec `https://llm.tomlab.fr/sso/callback`. Pour reprendre le mapping OKD, exposer le claim `litellm_role` ; réserver `proxy_admin` au groupe admin, et laisser les autres comptes en `internal_user`.
2. Sur le serveur NFS `10.0.40.10`, sous `/mnt/data/k8s-cluster/pvc-volumes`, préparer `ai-llm-cache` (`56178:56178`) et conserver le volume `ai-litellm-db` existant. Sauvegarder puis transférer la propriété des données **existantes** de `ai-open-webui-data` à `56160:56160` pendant que le workload est à l’arrêt. Le volume Ollama est conservé pour le retour arrière.
3. Autoriser `ai-role` à lire `secret/data/llm-secrets` dans Vault en conservant ses permissions existantes. Créer le secret initial, sans réutiliser les identifiants de production OKD par accident :

   ```sh
   vault kv put secret/llm-secrets \
     litellm-master-key="sk-$(openssl rand -hex 24)" \
     db-password="$(openssl rand -hex 32)" \
     oidc-client-secret="$LITELLM_OIDC_CLIENT_SECRET"
   ```

   Si le secret existe déjà, utiliser `vault kv patch` pour ajouter uniquement les champs manquants. Ne pas régénérer le mot de passe d’une base déjà initialisée.
4. Synchroniser `ai` d’abord et s’assurer que l’ancien pod Ollama a libéré le GPU. Une fois LiteLLM prêt, créer une clé virtuelle limitée au modèle `local-gemma`, puis la stocker dans Vault :

   ```sh
   vault kv patch secret/llm-secrets webui-litellm-key="$WEBUI_LITELLM_KEY"
   ```

   L’ExternalSecret de la clé WebUI est volontairement dans une vague postérieure à LiteLLM, pour permettre ce bootstrap sans donner la master key à WebUI. Attendre la réconciliation External Secrets avant de tester les applications.
5. Vérifier le SSO de `https://llm.tomlab.fr`, puis que `/v1/models` ne liste que `local-gemma` avec une clé virtuelle. Tester une requête depuis Open WebUI.

## Activer OpenRouter

Avant la synchronisation, ajouter `openrouter-api-key` au secret Vault existant (`OPENROUTER_API_KEY` doit être chargé localement, sans être commité) :

```bash
vault kv patch secret/llm-secrets openrouter-api-key="$OPENROUTER_API_KEY"
```

Le champ est requis par `llm-secrets-sync`. Le catalogue LiteLLM contient `or-gemma-4-31b-free`, `or-nemotron-3-ultra-free`, `or-nemotron-3.5-super-vl-free`, `or-deepseek-v4-pro` et `or-deepseek-v4.1-flash`. Les deux DeepSeek sont payants ; les variantes `:free` sont soumises aux quotas et à la disponibilité OpenRouter. Pas de wildcard ni de bascule vers une variante payante.

Après synchronisation, créer une clé virtuelle LiteLLM dédiée avec les seuls alias voulus et tester `/v1/chat/completions`. Garder la clé partagée Open WebUI sur `local-gemma` et vérifier les clés existantes ayant accès à tous les modèles avant d’activer des routes payantes.

## Activer l’abonnement ChatGPT dans Kubernetes

**À faire avant de pousser le changement** : l’application `ai` est en auto-sync. Sans le champ Vault ou le répertoire NFS, la synchronisation peut rester bloquée avant la mise à jour de LiteLLM. Le SSO Keycloak ne change pas.

1. Vérifier que l’abonnement inclut Codex, que les modèles configurés sont accessibles au compte et que l’image LiteLLM déployée prend en charge `chatgpt/`. Sinon, adapter `litellm.yaml` avec un modèle Codex accessible. Activer la connexion par code d’appareil dans les paramètres de sécurité ChatGPT (ou via l’administrateur du workspace).
2. Depuis un terminal avec une version compatible de `litellm[proxy]`, effectuer la connexion. Le Job Kubernetes ne fait pas la connexion interactive : il initialise le volume avec le fichier obtenu ici.

   ```sh
   umask 077
   python -c 'from litellm.llms.chatgpt.authenticator import Authenticator; Authenticator().get_access_token()'
   # Après avoir validé le code dans le navigateur :
   vault kv patch secret/llm-secrets chatgpt-auth-json=@"$HOME/.config/litellm/chatgpt/auth.json"
   ```

   Ne pas afficher ni committer `auth.json`. Ne pas partager le code affiché par la commande.
3. Sur TrueNAS, préparer `/mnt/data/k8s-cluster/pvc-volumes/ai-litellm-chatgpt`, accessible via le même export NFS, avec le propriétaire numérique `59557:59557` et le mode `0700`. Ce volume contient des jetons OAuth actifs : restreindre aussi l’accès côté serveur NFS et aux sauvegardes.
4. Lancer une **synchronisation complète** de `ai` (une synchronisation sélective ne lance pas les hooks). External Secrets crée `litellm-chatgpt-auth`, puis `job/litellm-chatgpt-prepare` copie le fichier sur le PVC avant le démarrage du Deployment. Lors des synchronisations suivantes, le Job conserve le fichier actif, car LiteLLM y renouvelle les jetons. Le fichier du PVC est la copie de référence après le premier renouvellement ; la copie Vault sert uniquement à l’amorçage.
5. Créer une clé virtuelle dédiée aux modèles Codex nécessaires (ou modifier une ancienne clé limitée à `chatgpt-abonnement`) et tester `POST https://llm.tomlab.fr/v1/responses` avec `{"model":"gpt-6.2-sol","input":[{"role":"user","content":"Réponds simplement OK"}]}`. Tester aussi les autres modèles un par un : leur disponibilité dépend de l’abonnement et du workspace. La clé partagée d’Open WebUI et les nouveaux utilisateurs SSO restent limités à `local-gemma` par leur configuration actuelle. Ne pas élargir une clé partagée sans accepter que ses utilisateurs consomment le quota du compte ChatGPT connecté. Vérifier aussi les clés existantes non restreintes.

Si la session OAuth est révoquée ou que le renouvellement échoue, refaire l’étape 2, attendre la mise à jour du Secret Kubernetes, puis organiser une maintenance : arrêter LiteLLM (en tenant compte de l’auto-sync), retirer uniquement l’ancien `auth.json` du PVC et relancer une synchronisation complète pour que le Job réamorce le fichier. Ne pas supprimer le PVC ni restaurer une vieille copie de jetons comme méthode de renouvellement.

## GPU NVIDIA sur Talos

Sur le worker GPU, utiliser une image Talos avec les extensions `nvidia-open-gpu-kernel-modules-production` et `nvidia-container-toolkit-production`, et charger `nvidia` et `nvidia_uvm` via `machine.kernel.modules`. Le DaemonSet GitOps `nvidia-device-plugin` ne cible que les nœuds portant le label de l’extension toolkit. Il expose `nvidia.com/gpu` ; `llamacpp` utilise la `RuntimeClass` `nvidia` pour recevoir le GPU alloué.

Si le pod est planifié mais affiche `FailedMount` sur `ai-llm-cache-pv`, vérifier que `/mnt/data/k8s-cluster/pvc-volumes/ai-llm-cache` existe et est visible dans l’export NFS depuis le worker.

## PostgreSQL : `data directory has wrong ownership`

La sonde `pg_isready` échoue parce que PostgreSQL quitte avant d’écouter. Vérifier la dernière tentative avec `kubectl -n ai logs deployment/litellm-postgres -c postgres --previous`.

Sur TrueNAS (`10.0.40.10`), vérifier le propriétaire numérique du répertoire exporté et de `pgdata` (si présent) :

```sh
DB=/mnt/data/k8s-cluster/pvc-volumes/ai-litellm-db
ls -ldn "$DB" "$DB/pgdata"
```

Le manifeste utilise `43374:43374`. Si un pod de diagnostic non-root montant le PVC en lecture seule voit `0:0`, comparer avec `ls -ldn` sur TrueNAS : vérifier que le partage NFS effectivement utilisé ne remappe pas les requêtes de ce pod via **Mapall**. Si TrueNAS affiche `43374:43374` mais pas le pod, vérifier le mappage d'identités NFSv4 plutôt que de refaire le `chown`. Ne pas modifier le mapping d’un partage parent utilisé par d’autres applications sans vérifier l’impact. **Maproot** ne concerne que les requêtes de root et n’a pas à être désactivé pour ce pod.

Si le propriétaire est incorrect, mettre PostgreSQL à l’arrêt (tenir compte de l’auto-sync Argo CD), sauvegarder les données, puis corriger **sur TrueNAS** :

```sh
chown 43374:43374 "$DB"
if [ -d "$DB/pgdata" ]; then
  chown -R 43374:43374 "$DB/pgdata"
  chmod 0700 "$DB/pgdata"
fi
```

Comme Sure, Miniflux et Kutt, LiteLLM prépare `pgdata` avant de lancer PostgreSQL. Cette étape utilise le Job Argo CD `litellm-postgres-prepare` et s’exécute sous `43374:43374`, sans `chown` root. Le Job ne remplace qu’un répertoire mal attribué et strictement vide. S’il échoue, consulter `kubectl -n ai logs job/litellm-postgres-prepare`. Ne pas supprimer le PVC ni un `pgdata` contenant des données.

## UID/GID

Les quatre valeurs ont été tirées avec `shuf -i 30001-59999 -n 4`. Pour chaque workload, la même valeur est utilisée pour `runAsUser`, `runAsGroup` et `fsGroup`. Garder les valeurs fixes après le tirage : les régénérer à chaque déploiement rendrait les volumes persistants inaccessibles. Vérifier l’absence de collisions avec les identifiants déjà attribués avant d’en ajouter d’autres.
