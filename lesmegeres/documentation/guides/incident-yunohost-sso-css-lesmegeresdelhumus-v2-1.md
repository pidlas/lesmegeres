# Fiche d'intervention technique — YunoHost / Nginx (v2)

**Domaine concerné :** `lesmegeresdelhumus.fr`  
**Date :** 20 novembre 2026  
**Intervenant :** Administrateur système  
**Application concernée :** `my_webapp` (racine `/`) et portail SSO YunoHost (`/yunohost/sso`)

---

## 1. Contexte et diagnostic initial

### Symptôme observé
* Lors de l'accès à `https://lesmegeresdelhumus.fr/yunohost/sso`, la page de connexion s'affichait en mode texte brut (HTML sans mise en page).
* L'inspecteur réseau du navigateur indiquait le blocage des feuilles de style (`entry.Dg88KJek.css`, `nuxt-icon.D08378P0.css`, `YIcon.DX7cAa3h.css`) :
  > *La ressource a été bloquée en raison d'un type MIME (« text/html ») incorrect (`X-Content-Type-Options: nosniff`).*

### Cause racine
1. **Conflit de priorité Nginx (Regex vs Préfixe) :** Une règle personnalisée placée au niveau `server` dans `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf` (`location ~* \.(?:css|jpg|png|svg)$`) capturait toutes les requêtes se terminant par `.css` sur l'ensemble du domaine, prenant le pas sur `location /yunohost/sso`.
2. **Effets de bord secondaires relevés lors de l'audit :**
   * La détection du mode maintenance (`if (-f /var/www/my_webapp/www/.maintenance)`) était placée au niveau `server`, ce qui aurait bloqué l'accès au portail YunoHost (`503`) en cas d'activation.
   * Les chemins `security.txt` et `pgp-key.txt` pointaient vers `/www/.well-known/...` au lieu du standard `/.well-known/...`.
   * Les en-têtes `X-Frame-Options` et `X-Content-Type-Options` étaient redéfinis en doublon de la configuration native YunoHost.
   * Les personnalisations résidaient directement dans `my_webapp.conf`, risquant d'être écrasées lors d'une mise à jour de l'application.

---

## 2. Architecture cible mise en place

Afin d'isoler le site web du portail YunoHost et de pérenniser la configuration face aux mises à jour de `my_webapp` :

1. **Isolation dans `my_webapp.d/custom.conf` :** Déplacement des règles spécifiques au site (maintenance, CSP HelloAsso, gestion des fichiers statiques, `security.txt`) dans `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/custom.conf`, qui est inclus automatiquement à l'intérieur de `location /`.
2. **Nettoyage de `my_webapp.conf` :** Suppression des règles globales au niveau `server` et des en-têtes redondants, en ne conservant au niveau racine que les blocs nommés (`@site_php` et `@maintenance`), obligatoirement déclarés hors d'un bloc `location /` sous Nginx.

---

## 3. Commandes d'application

```bash
# 1. Sauvegarde de sécurité avant modification
sudo cp /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf /root/my_webapp.conf.pre-clean

# 2. Création du fichier dédié aux personnalisations du site (inclus dans location /)
sudo tee /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.d/custom.conf > /dev/null << 'EOF'
# Mode maintenance limité uniquement au site (n'affecte pas /yunohost/)
if (-f /var/www/my_webapp/www/.maintenance) {
    return 503;
}
error_page 503 = @maintenance;

# En-têtes spécifiques au site (HelloAsso)
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self' https://*.helloasso.com 'unsafe-inline' data:; style-src-elem 'self' https://*.helloasso.com; script-src 'self' 'unsafe-inline' https://*.helloasso.com; frame-src 'self' https://*.helloasso.com; media-src 'self' https://*.helloasso.com; object-src 'none'" always;

# Ressources statiques du site
location ~* \.(?:css|jpg|png|svg)$ {
    try_files $uri =404;
    error_page 404 = /index.html;
}

# Fichiers security.txt et pgp-key.txt aux emplacements standards
location = /security.txt {
    default_type text/plain;
    alias /var/www/my_webapp/www/security.txt;
}
location = /.well-known/security.txt {
    default_type text/plain;
    alias /var/www/my_webapp/.well-known/security.txt;
}
location = /.well-known/pgp-key.txt {
    default_type text/plain;
    alias /var/www/my_webapp/.well-known/pgp-key.txt;
}
EOF

# 3. Réécriture propre de my_webapp.conf
sudo tee /etc/nginx/conf.d/lesmegeresdelhumus.fr.d/my_webapp.conf > /dev/null << 'EOF'
location / {

    # Path to source
    alias /var/www/my_webapp/www/;

    # Default indexes and catch-all
    index index.php;
    try_files $uri $uri/ @site_php;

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

location @site_php {
    fastcgi_pass unix:/var/run/php/php8.4-fpm-my_webapp.sock;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME /var/www/my_webapp/www/index.php;
    fastcgi_param PATH_INFO       $request_uri;
    fastcgi_param SITE_BASE_PATH  /;
    fastcgi_param SITE_BASE_URL   https://lesmegeresdelhumus.fr;
}

location @maintenance {
    root /var/www/my_webapp/www/maintenance;
    try_files /index.html =503;
    internal;
}
EOF

# 4. Validation de la syntaxe Nginx et rechargement
sudo nginx -t && sudo systemctl reload nginx
```

---

## 4. Points de vigilance pour les futures mises à jour

* **Mises à jour de `my_webapp` :** Le fichier `my_webapp.d/custom.conf` est préservé lors des mises à jour. En revanche, si une mise à jour de l'application réécrit `my_webapp.conf`, il faudra vérifier que le routeur personnalisé `@site_php` (qui redirige toutes les requêtes vers `/var/www/my_webapp/www/index.php`) et le bloc `@maintenance` sont toujours présents.
* **Nettoyage des sauvegardes temporaires :** Une fois le bon fonctionnement confirmé (portail SSO, site public, formulaire HelloAsso), supprimer `/root/my_webapp.conf.pre-clean`.
