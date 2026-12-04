# Déployer Ghostfolio

Ghostfolio est déclaré dans Argo CD sous `ghostfolio`, avec synchronisation manuelle. L’application utilise PostgreSQL sur TrueNAS et un Redis privé sans persistance. L’URL prévue est `https://ghostfolio.tomlab.fr`.

## Préparer le stockage et Vault

1. Sur TrueNAS, créer `/mnt/data/k8s-cluster/pvc-volumes/ghostfolio-db` avec le propriétaire numérique `999:999` et le mode `0700`. L’export NFS doit être accessible en lecture-écriture depuis les nœuds, préserver cet UID/GID et rester limité aux nœuds du cluster. Ne pas modifier le mapping d’un export partagé. Un initContainer non-root prépare `pgdata` et vérifie que le pod le voit en `999:999`, sans changer le propriétaire ni supprimer de données.
2. Créer le rôle Vault Kubernetes `ghostfolio-role`, lié uniquement au service account `vault-auth` du namespace `ghostfolio`. Lui attacher une policy qui autorise `read` sur `secret/data/ghostfolio` uniquement.
3. Dans Vault KV v2, sélectionner le moteur `secret` et créer l’entrée `ghostfolio` avec ces champs :

   | Clé | Valeur |
   | --- | --- |
   | `db-password` | Mot de passe PostgreSQL aléatoire en hexadécimal (utilisé dans l’URL) |
   | `redis-password` | Mot de passe Redis aléatoire en hexadécimal (utilisé dans `redis.conf`) |
   | `access-token-salt` | Sel aléatoire distinct pour les jetons d’accès |
   | `jwt-secret-key` | Clé aléatoire distincte pour signer les JWT |
   | `oidc-client-secret` | Secret du client Keycloak `ghostfolio` (voir ci-dessous) |

   Générer les quatre premières valeurs séparément avec `openssl rand -hex 32`, depuis un terminal privé. Saisir les valeurs dans Vault, jamais dans Git. External Secrets crée `ghostfolio-secrets` et `ghostfolio-oidc`. Si l’entrée existe déjà, ajouter uniquement `oidc-client-secret` sans remplacer les champs existants. Ne pas régénérer les valeurs initiales sans prévoir de rotation côté application et base.

## Configurer le client Keycloak

Dans le realm `foobarbaz`, créer un client **OpenID Connect** avec les réglages suivants :

| Réglage | Valeur |
| --- | --- |
| Client ID | `ghostfolio` |
| Client authentication | On (client confidentiel) |
| Standard flow | On (Authorization Code) |
| Implicit flow, Direct access grants, Service accounts | Off |
| Valid redirect URIs | `https://ghostfolio.tomlab.fr/api/auth/oidc/callback` (sans wildcard) |
| PKCE | Ne pas imposer `S256` pour ce client : Ghostfolio 3.102.0 n’envoie pas de challenge PKCE |

Dans **Credentials**, récupérer le secret du client et le renseigner dans `secret/ghostfolio` sous `oidc-client-secret`. Ghostfolio découvre les endpoints de `https://auth.tomlab.fr/realms/foobarbaz` au démarrage : ce nom doit être résolu et joignable en HTTPS **depuis le pod**, avec un certificat valide. Aucun proxy OAuth n’est nécessaire.

## Premier démarrage dans Argo CD

1. Une fois les changements Git visibles dans `root-apps`, ouvrir `ghostfolio`. Pour la **première** synchronisation, sélectionner toutes les ressources sauf l’Ingress `ghostfolio`. Vérifier que les deux ExternalSecrets sont `Ready=True`, le PVC `Bound` et les trois Deployments disponibles.
2. Faire le bootstrap depuis le poste local :

   ```sh
   kubectl -n ghostfolio port-forward svc/ghostfolio 3333:80
   ```

   Ouvrir `http://localhost:3333`, choisir **Get Started** et créer le premier compte. Ghostfolio attribue à ce compte le rôle `ADMIN`. Conserver son jeton d’accès dans un gestionnaire de mots de passe et fermer les inscriptions dans l’administration avant l’exposition publique.
3. Faire pointer `ghostfolio.tomlab.fr` vers l’entrée Cilium, puis synchroniser l’Ingress dans Argo CD. Vérifier le certificat et la connexion en HTTPS avant d’importer des données.
4. Tester la recherche et la mise à jour des cours pour un titre avant l’import. La politique réseau autorise les requêtes HTTPS vers Yahoo Finance ; ouvrir explicitement les domaines d’un autre fournisseur si nécessaire.

Si `ghostfolio-db` reste bloqué en phase d’initialisation, consulter `kubectl -n ghostfolio logs deploy/ghostfolio-db -c prepare-pgdata`. Si le propriétaire affiché diffère de `999:999`, comparer avec `ls -ldn` sur TrueNAS. Si TrueNAS affiche déjà `999:999`, vérifier le mapping de l’export NFS (notamment **Mapall**) au lieu de changer les UID du pod. Ne pas supprimer `pgdata` ni le PVC.

Sauvegarder PostgreSQL et conserver les secrets Vault nécessaires à la restauration avant chaque mise à jour : l’image applique les migrations au démarrage.

## Tester la connexion OIDC

Le premier login OIDC **crée un compte distinct** : Ghostfolio associe la connexion au `sub` de Keycloak et ne rattache pas automatiquement un compte existant, ses portefeuilles ou son rôle admin. Garder le jeton du compte admin comme accès de secours.

1. Depuis le compte admin, rouvrir temporairement les inscriptions pour le premier login des utilisateurs OIDC. Ce réglage rouvre aussi les inscriptions locales : limiter l’accès réseau à Ghostfolio pendant cette opération si l’instance est exposée. Un client Keycloak confidentiel ne filtre pas à lui seul les utilisateurs du realm ; si nécessaire, restreindre ce client aux utilisateurs autorisés dans Keycloak.
2. En navigation privée sur `https://ghostfolio.tomlab.fr`, choisir **Se connecter avec OpenID Connect** et vérifier le retour dans Ghostfolio.
3. Refermer les inscriptions et vérifier qu’un compte OIDC déjà créé peut toujours se reconnecter. Les nouveaux comptes OIDC ne peuvent plus être créés tant que les inscriptions restent fermées.

Pour une instance déjà déployée, préparer le client Keycloak et Vault avant la synchronisation manuelle dans Argo CD. Après une rotation du secret, attendre que l’ExternalSecret soit réconcilié puis redémarrer le Deployment `ghostfolio` : le secret est lu via une variable d’environnement au démarrage.
