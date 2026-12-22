status: applied (2026-12-22)

# Keycloak 26.8.1 → 26.8.3, CVE-2026-127227 (`main` b0e85c6 → `hotfix/1.6.2`)

**À exécuter depuis le worktree prod (`/home/debian/hornet-finder`).**

## Périmètre
`auth/Dockerfile` : image de base `quay.io/keycloak/keycloak` 26.8.1 → 26.8.3 (builder et image finale), publiée le 2026-12-15. L'image a été tirée depuis le serveur (`docker pull`, OpenJDK 21.0.13.1 dedans).

Elle corrige **CVE-2026-127227** (CVSS 9.6, CERT-EU 2026-029) : contournement d'authentification dans l'*identity brokering*, un utilisateur d'un IdP lié (ici Google ou Facebook, l'inscription est ouverte) peut se connecter comme n'importe quel utilisateur local, administrateurs compris, sans mot de passe ni OTP. La 26.8.2 est touchée aussi. Pas de contournement documenté : seule la mise à jour corrige. Une seconde source cite CVE-2026-114461 (WebAuthn sans mot de passe, 8.1), corrigée dans la même version. Sources : https://cert.europa.eu/publications/security-advisories/2026-029, https://access.redhat.com/security/cve/cve-2026-127227 (notes de version : https://www.keycloak.org/2026/12/keycloak-2683-released, non lues).

Ne change pas : backend, frontend, nginx, `.env`, volumes, realm (`auth/realm-export*.json`), `JAVA_OPTS_APPEND=-XX:-UseBASE64Intrinsics` (Java4Shell : on le garde, rien ne prouve que l'OpenJDK de cette image soit corrigé).

**Impact utilisateurs** : Keycloak redémarre, connexion impossible quelques secondes (les sessions en cours gardent leur jeton). Une migration de schéma au premier démarrage est possible mais non attendue pour un patch.

## Prérequis
- Notes 0027 à 0029 appliquées (Keycloak 26.8.1, nginx 1.30.7, `JAVA_OPTS_APPEND` actifs : vérifié).
- Accès à quay.io depuis le serveur.

## Étapes
1. Snapshot de la base Keycloak : `./zfs-snapshot.sh create --tag pre-keycloak-26.8.3 -f`
2. `git merge --no-ff v1.6.2` (le tag est créé sur la branche `hotfix/1.6.2` ; `main` ne reçoit que des points de release).
3. `./deploy.sh -s auth` (reconstruit l'image et recrée Keycloak).
4. Rétroporter sur `devel` (worktree dev) : `git merge v1.6.2`, puis `./deploy.sh -s auth` en dev.

## Vérification
- `docker compose logs auth | grep -iE "Keycloak 26.8.3|error|warn"` : version au démarrage, pas d'erreur de migration.
- `./status.sh` : services et endpoints OK.
- `https://velutina.ovh` : connexion Google, connexion mot de passe + OTP (admin), déconnexion, rafraîchissement de session.
- `https://auth.velutina.ovh/realms/hornet-finder/.well-known/openid-configuration` répond 200.
- Après coup : relire les événements de connexion Keycloak et l'audit depuis le 2026-12-15 (connexions admin ou liaisons d'IdP inattendues).

## Rollback
Remettre 26.8.1 dans `auth/Dockerfile` (`git revert -m 1` du merge), puis `./deploy.sh -s auth`. Si 26.8.3 a migré le schéma et que 26.8.1 refuse de démarrer, restaurer le snapshot `pre-keycloak-26.8.3` (`./zfs-snapshot.sh restore`). Rester en 26.8.1 laisse la faille ouverte.
