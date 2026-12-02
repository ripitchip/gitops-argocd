# llama.cpp et LiteLLM

`llama.cpp` sert un seul GGUF (`bartowski/gemma-4-12B-it-GGUF:Q5_K_M`) sur un GPU NVIDIA. LiteLLM l’expose sous `local-gemma`, sans OpenRouter. Le gateway conserve le SSO Keycloak, la base PostgreSQL et les clés virtuelles en libre-service. Open WebUI garde son URL et ses données ; Open WebUI et Sure utilisent chacun une clé virtuelle limitée à `local-gemma`.

## Préparer le déploiement

1. Vérifier la capacité du GPU (le manifeste reprend le contexte de 65 536 tokens du setup OKD), ainsi que le DNS/TLS de `llm.tomlab.fr`. Si OKD utilise toujours ce nom, décider vers quel cluster le faire pointer avant la bascule. Dans Keycloak, créer ou vérifier le client confidentiel `litellm` avec `https://llm.tomlab.fr/sso/callback`. Pour reprendre le mapping OKD, exposer le claim `litellm_role` ; réserver `proxy_admin` au groupe admin, et laisser les autres comptes en `internal_user`.
2. Sur le serveur NFS `10.0.40.10`, sous `/mnt/data/k8s-cluster/pvc-volumes`, préparer les répertoires `ai-llm-cache` (`56178:56178`) et `ai-litellm-db` (`43374:43374`) avec écriture pour leurs propriétaires. Sauvegarder puis transférer la propriété des données **existantes** de `ai-open-webui-data` à `56160:56160` pendant que le workload est à l’arrêt. Appliquer ces permissions côté serveur NFS, pas avec un initContainer root (qui peut être bloqué par `root_squash`). L’image PostgreSQL Debian `15-bookworm` utilise `nss_wrapper` pour initialiser la base avec un UID arbitraire, contrairement à l’image Alpine de référence. Le volume Ollama est conservé pour le retour arrière.
3. Autoriser `ai-role` à lire `secret/data/llm-secrets` dans Vault en conservant ses permissions existantes. Créer le secret initial, sans réutiliser les identifiants de production OKD par accident :

   ```sh
   vault kv put secret/llm-secrets \
     litellm-master-key="sk-$(openssl rand -hex 24)" \
     db-password="$(openssl rand -hex 32)" \
     oidc-client-secret="$LITELLM_OIDC_CLIENT_SECRET"
   ```

   Si le secret existe déjà, utiliser `vault kv patch` pour ajouter uniquement les champs manquants. Ne pas régénérer le mot de passe d’une base déjà initialisée.
4. Synchroniser `ai` d’abord et s’assurer que l’ancien pod Ollama a libéré le GPU. Une fois LiteLLM prêt, créer deux clés virtuelles distinctes, chacune limitée au modèle `local-gemma`. Stocker les clés puis synchroniser Sure :

   ```sh
   vault kv patch secret/llm-secrets webui-litellm-key="$WEBUI_LITELLM_KEY"
   vault kv patch secret/sure-secrets litellm-api-key="$SURE_LITELLM_KEY"
   ```

   L’ExternalSecret de la clé WebUI est volontairement dans une vague postérieure à LiteLLM, pour permettre ce bootstrap sans donner la master key à WebUI. Attendre la réconciliation External Secrets avant de tester les applications.
5. Vérifier le SSO de `https://llm.tomlab.fr`, puis que `/v1/models` ne liste que `local-gemma` avec une clé virtuelle. Tester une requête depuis Open WebUI et Sure.

## UID/GID

Les quatre valeurs ont été tirées avec `shuf -i 30001-59999 -n 4`. Pour chaque workload, la même valeur est utilisée pour `runAsUser`, `runAsGroup` et `fsGroup`. Garder les valeurs fixes après le tirage : les régénérer à chaque déploiement rendrait les volumes persistants inaccessibles. Vérifier l’absence de collisions avec les identifiants déjà attribués avant d’en ajouter d’autres.
