# Jour J — Mise en production sur `https://lesmegeresdelhumus.fr`

> Document de procédure et compte-rendu de bascule de `/site1/` vers `/`

Public cible: administrateur technique
Quand utiliser ce document: référence historique de bascule structurelle (`site1` vers racine) ou réinstallation complète sur YunoHost
Prerequis: acces root YunoHost, sauvegardes valides, fenetre de maintenance
Temps de lecture: 12 min
Statut: bascule réalisée (archive opérationnelle — pour le quotidien, utiliser `checklist-production.md`)

## Résumé exécutif

Ce document retrace la bascule structurelle de `/site1` vers la racine `/` sur YunoHost ainsi que la mise en place de l'architecture Nginx résiliente aux mises à jour de `my_webapp`.
Pour les déploiements courants, utiliser `checklist-production.md` et `./deploy.sh --apply`.

---

## Index de navigation

- [1) Contexte](#1-contexte)
- [2) Procédure exécutée (Bascule & Nginx)](#2-procédure-exécutée-bascule--nginx)
- [3) Mises à jour locales et déploiement](#3-mises-à-jour-locales-et-déploiement)
- [4) Vérification finale](#4-vérification-finale)
- [5) En cas de problème — Diagnostic rapide](#5-en-cas-de-problème--diagnostic-rapide)

---

## 1) Contexte

- **Avant le Jour J :** Site sur `/site1/` (`my_webapp__3`), page de maintenance sur `/` (`my_webapp`), Nextcloud sur `/nextcloud`, `deploy.sh` ciblant `/var/www/my_webapp__3`.
- **Après le Jour J :** Site sur la racine `/` (`my_webapp`), mode maintenance par fichier-drapeau `.maintenance` (`503`), Nextcloud sur `nextcloud.lesmegeresdelhumus.fr`, `deploy.sh` ciblant `/var/www/my_webapp` (`my_webapp:www-data`).

---

## 2) Procédure exécutée (Bascule & Nginx)

### Étape 1 — Sauvegarde et bascule des applications YunoHost
*(Note : la commande `yunohost app change-url` étant inopérante en raison des conflits de chemins SSOWAT sur `/` et `/maintenance`, la bascule a été réalisée par réinstallation propre).*

1. Sauvegarde complète des applications et données système dans la console YunoHost.
2. Désinstallation des 3 applications associées à `lesmegeresdelhumus.fr` (`my_webapp` sur `/maintenance`, `my_webapp__3` sur `/site1`, `nextcloud` sur `/nextcloud`).
3. Création du sous-domaine `nextcloud.lesmegeresdelhumus.fr` (avec enregistrement DNS `nextcloud CNAME lesmegeresdelhumus.fr.` chez Gandi) et réinstallation de Nextcloud dessus.
4. Réinstallation de `my_webapp` directement sur la racine `lesmegeresdelhumus.fr/`.

### Étape 2 — Déploiement de l'architecture Nginx résiliente aux mises à jour

Afin d'éviter que les mises à jour de `my_webapp` n'écrasent la configuration personnalisée (ce qui provoque des erreurs 404 sur toutes les sous-pages), la configuration est découpée en trois fichiers (détails complets dans `guide-serveur-web-nginx-yunohost.md`) :

1. **`/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/00-custom-global.conf`** : définit les blocs nommés `@site_php` (avec `SITE_BASE_PATH /;`, `SITE_BASE_URL https://lesmegeresdelhumus.fr;` et `PATH_INFO $request_uri;`) et `@maintenance`.
2. **`/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/custom.conf`** : gère le mode maintenance limité au site (sans bloquer `/yunohost/`), les en-têtes de sécurité (CSP HelloAsso), les ressources statiques et les alias vers `/security.txt`, `/.well-known/security.txt` et `/.well-known/pgp-key.txt`.
3. **`/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf`** : conserve le modèle standard YunoHost avec uniquement `try_files $uri $uri/ @site_php;`.

### Étape 3 — Installation du hook YunoHost post-mise à jour

Installation du script `/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx` (`chmod +x`) pour rétablir automatiquement `try_files $uri $uri/ @site_php;` dans `my_webapp.conf` après chaque mise à jour de `my_webapp`.

### Étape 4 — Tester et recharger Nginx

```bash
nginx -t && systemctl reload nginx
```
---

## 3) Mises à jour locales et déploiement

### Configuration locale (`deploy.sh` & `check-post-deploy.sh`)
* **`REMOTE_BASE` :** `/var/www/my_webapp`
* **`BASE_URL` :** `https://lesmegeresdelhumus.fr`
* **`REMOTE_OWNER_GROUP` :** `my_webapp:www-data` (l'utilisateur `my_webapp` exécute PHP-FPM, le groupe `www-data` permet à Nginx de servir les fichiers statiques).

### Nettoyage du code (`index.php`, `sitemap.xml`, `robots.txt`)
1. Suppression du fallback `/site1` dans `/var/www/lesmegeres/index.php`.
2. Vérification de l'absence d'URLs `/site1/` dans `sitemap.xml` et `robots.txt` :
   ```bash
   grep -n "site1" /var/www/lesmegeres/sitemap.xml /var/www/lesmegeres/robots.txt
   ```

### Déploiement et alignement des permissions

```bash
cd /var/www/lesmegeres
./deploy.sh --apply

# Vérifier / corriger les permissions distantes si nécessaire
ssh -p 1000 root@192.168.0.51 "chown -R my_webapp:www-data /var/www/my_webapp/www /var/www/my_webapp/lesmegeres-app"
```

---

## 4) Vérification finale

Lancer le script de contrôle post-déploiement complet (HTTP, SEO, permissions `my_webapp:www-data`, configuration Nginx et hook YunoHost) :

```bash
./check-post-deploy.sh --verify-owners --verify-nginx
```

### État cible validé

* `https://lesmegeresdelhumus.fr` → **200 OK** (Site en production)
* `https://lesmegeresdelhumus.fr` → **200 OK** (Routage `@site_php` actif)
* `https://lesmegeresdelhumus.fr` → **200 OK** (Routage `@site_php` actif)
* `https://lesmegeresdelhumus.fr` → **404 Not Found** (Accès direct PHP bloqué)
* **Mode maintenance** → Piloté par `/var/www/my_webapp/www/.maintenance` (`503`)

---

## 5) En cas de problème — Diagnostic rapide

### Commandes de diagnostic à lancer sur le serveur

```bash
# 1. Syntaxe Nginx et dernières erreurs
nginx -t
tail -n 30 /var/log/nginx/lesmegeresdelhumus.fr-error.log

# 2. Vérifier le routage et les fichiers de configuration
grep "try_files" /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf
ls -la /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/ /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/

# 3. Réappliquer manuellement le hook Nginx si nécessaire
/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx my_webapp

# 4. Test HTTP rapide
curl -sv https://lesmegeresdelhumus.fr 2>&1 | grep -E "< HTTP|Location"
```