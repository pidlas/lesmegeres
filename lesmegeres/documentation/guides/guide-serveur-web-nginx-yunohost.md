# Guide Serveur Web - Nginx (YunoHost)

Public cible: administrateur systeme et exploitation web
Quand utiliser ce document: maintenir le site sous pile YunoHost/Nginx
Prerequis: acces serveur, droits sudo, connaissance de base Nginx
Temps de lecture: 10 a 12 min

## 1) Contexte
Ce document decrit l'exploitation du site avec Nginx sur le PC local et sur le serveur de production auto-heberge sous YunoHost (`lesmegeresdelhumus.fr`).
En production, l'application est hebergee via le paquet YunoHost `my_webapp`, dont le fichier de configuration principal (`my_webapp.conf`) est regenere par defaut lors des mises a jour de l'application.

## 2) Configuration et fichiers utiles
- Fichier de conf de reference local (PC): `/var/www/lesmegeres/nginx-lesmegeres.conf`
- Vhost actif sur le PC local: `/etc/nginx/conf.d/megeres.conf`
- Vhost principal de production (gere par YunoHost): `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf`
- Configuration globale personnalisee (hors `location /`, preservee aux MAJ): `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/00-custom-global.conf`
- Configuration interne personnalisee (dans `location /`, preservee aux MAJ): `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/custom.conf`
- Hook YunoHost post-upgrade (reapplication automatique du routage): `/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx`
- Fichier de test local (placeholder legacy): `/var/www/lesmegeres/nginx-test.conf`
- Template archive du test vhost: `/var/www/lesmegeres/documentation/archives/config/nginx-test.conf`
- Snapshot brut legacy (avant nettoyage): `/var/www/lesmegeres/documentation/archives/config/nginx-test-legacy.conf`
- Diagnostic historique: `../archives/diagnostics/diagnostic-yunohost.md`

## 3) Architecture Nginx de production (Protection contre les MAJ YunoHost)

Pour eviter qu'une mise a jour de `my_webapp` n'ecrase la configuration personnalisee et ne provoque des erreurs 404 sur les sous-pages, la configuration est decoupee en trois fichiers :

### 3.1) Blocs nommes globaux (`00-custom-global.conf`)
Chemin : `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/00-custom-global.conf`
Ce fichier definit au niveau `server` les blocs internes `@site_php` (routage PHP-FPM) et `@maintenance` (page 503).

```nginx
location @site_php {
    fastcgi_pass unix:/var/run/php/php8.4-fpm-my_webapp.sock;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME /var/www/my_webapp/www/index.php;
    fastcgi_param PATH_INFO       \$request_uri;
    fastcgi_param SITE_BASE_PATH  /;
    fastcgi_param SITE_BASE_URL   https://lesmegeresdelhumus.fr;
}

location @maintenance {
    root /var/www/my_webapp/www/maintenance;
    try_files /index.html =503;
    internal;
}
```

### 3.2) Regles internes a `location /` (`my_webapp.d/custom.conf`)
Chemin : `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/custom.conf`
Ce fichier est inclus automatiquement par `my_webapp.conf`. Il limite le mode maintenance au site (sans bloquer `/yunohost/`), applique les en-tetes de securite (CSP HelloAsso) et gere les fichiers statiques ainsi que `security.txt` et `pgp-key.txt`.

```nginx
# Mode maintenance limite uniquement au site (n'affecte pas /yunohost/)
if (-f /var/www/my_webapp/www/.maintenance) {
    return 503;
}
error_page 503 = @maintenance;

# En-tetes specifiques au site (HelloAsso)
add_header X-Frame-Options           "SAMEORIGIN"                      always;
add_header X-Content-Type-Options    "nosniff"                         always;
add_header Referrer-Policy           "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy   "default-src 'self' https://*.helloasso.com 'unsafe-inline' data:; style-src-elem 'self' https://*.helloasso.com; script-src 'self' 'unsafe-inline' https://*.helloasso.com; frame-src 'self' https://*.helloasso.com; media-src 'self' https://*.helloasso.com; object-src 'none'" always;

# Ressources statiques du site
location ~* \.(?:css|jpg|png|svg)\$ {
    root /var/www/my_webapp/www;
    try_files \$uri =404;
    error_page 404 = /index.html;
}

# Fichiers security.txt et pgp-key.txt aux emplacements standards
location = /security.txt {
    default_type text/plain;
    alias /var/www/my_webapp/www/security.txt;
}
location = /.well-known/security.txt {
    default_type text/plain;
    alias /var/www/my_webapp/www/.well-known/security.txt;
}
location = /.well-known/pgp-key.txt {
    default_type text/plain;
    alias /var/www/my_webapp/www/.well-known/pgp-key.txt;
}
```

### 3.3) Fichier principal (`my_webapp.conf`)
Chemin : `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf`
Seule la directive `try_files` differe du modele standard YunoHost afin de renvoyer les URLs virtuelles vers `@site_php`.

```nginx
location / {

    # Path to source
    alias /var/www/my_webapp/www/;

    # Default indexes and catch-all
    index index.php;
    try_files uri uri/ @site_php;

    # Prevent useless logs
    location = /favicon.ico {
        log_not_found off;
        access_log off;
    }

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # Deny access to hidden files and directories
    location ~ ^/(.+/|)\.(?!well-known\/) {
        deny all;
    }

    include conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/*.conf;

    # Include SSOWAT user panel.
    include conf.d/yunohost_panel.conf.inc;
}
```

### 3.4) Automatisation post-mise a jour (Hook YunoHost)
Chemin : `/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx` (executable `chmod +x`).
Ce hook reapplique automatiquement `try_files $uri $uri/ @site_php;` dans `my_webapp.conf` et recharge Nginx apres chaque mise a jour de l'application `my_webapp`.

```bash
#!/bin/bash

APP=\$1
CONF_FILE="/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf"

if [[ "\(APP" == "my_webapp"* ]] && [ -f "\)CONF_FILE" ]; then
    sed -i 's|try_files \$uri \$uri/ /index.php?\$args =404;|try_files \$uri \$uri/ @site_php;|g' "\$CONF_FILE"
    sed -i 's|index index.php index.html;|index index.php;|g' "\$CONF_FILE"

    if nginx -t >/dev/null 2>&1; then
        systemctl reload nginx
    fi
fi
```

## 4) Points de controle essentiels
1. Vhost actif et routing attendu (`try_files $uri $uri/ @site_php;` present dans `my_webapp.conf`).
2. Presence des deux fichiers complementaires `00-custom-global.conf` et `my_webapp.d/custom.conf`.
3. Presence et droit d'execution du hook `/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx`.
4. Certificats TLS et redirections HTTP -> HTTPS.
5. Presence des en-tetes de securite (CSP HelloAsso) en production.
6. Acces a `/.well-known/security.txt`, `/.well-known/pgp-key.txt` et `/security.txt`.
7. Logs erreur/acces sans anomalies majeures.

## 5) Runbooks relies
- Deploiement: `../runbooks/production/jour-j-mise-en-production.md`
- Verification post-deploy: scripts `check-post-deploy.sh` (avec option `--verify-nginx`) et `check-uptime.sh`
- Maintenance: `../runbooks/maintenance/mode-maintenance.md`
- Securite: `../runbooks/securite/security-documentation.md`

## 6) Procedure de diagnostic rapide
1. Verifier service Nginx actif (`sudo systemctl status nginx`).
2. Verifier la conf syntaxique (`sudo nginx -t`) et le vhost charge selon la cible : PC local (`/etc/nginx/conf.d/megeres.conf`) ou production (`/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf`).
3. En cas de 404 generalise sur les sous-pages en production : executer manuellement le hook `/etc/yunohost/hooks.d/post_app_upgrade/99-lesmegeres-nginx my_webapp` ou lancer `./check-post-deploy.sh --verify-nginx`.
4. Tester les URLs critiques (accueil, pages majeures, `security.txt`).
5. Inspecter logs Nginx (`/var/log/nginx/lesmegeresdelhumus.fr-error.log`) et journaux systeme.
6. Si l'incident persiste, appliquer un rollback et ouvrir une note dans `archives/`.

## 7) Limites de ce guide
Ce guide est specifique a Nginx (local et sous YunoHost). Pour un serveur Apache hors YunoHost, utiliser :
- `guide-serveur-web-apache-hors-yunohost.md`