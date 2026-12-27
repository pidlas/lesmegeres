# Mode Maintenance — Documentation

Public cible: administrateur technique
Quand utiliser ce document: activer ou desactiver le mode maintenance en local et en production
Prerequis: acces shell et droits de modification Nginx/YunoHost
Temps de lecture: 8 a 10 min
Statut: actif (local et production unifies par fichier-drapeau)

---

## 1) [Vue d'ensemble](#1-vue-densemble)
## 2) [Environnement local](#2-environnement-local)
## 3) [Environnement de Production](#3-environnement-de-production)
## 4) [Historique (Configuration obsolete)](#4-historique-configuration-obsolete)

---

## 1) Vue d'ensemble

Les deux environnements utilisent desormais le **meme principe de fichier-drapeau (`.maintenance`)** detecte directement par Nginx :

| Environnement | URL                             | Mécanisme Nginx                                   | Activer / Désactiver                                       |
|---------------|---------------------------------|---------------------------------------------------|------------------------------------------------------------|
| Local         | `http://lesmegeres`             | Fichier `/var/www/lesmegeres/.maintenance` (`302`) | `touch` / `rm`                                             |
| Production    | `https://lesmegeresdelhumus.fr` | Fichier `/var/www/my_webapp/www/.maintenance` (`503`) | `ssh` + `touch` / `rm` |

---

## 2) Environnement local

### Mécanisme
Un fichier-drapeau `/var/www/lesmegeres/.maintenance` contrôle la redirection.  
La config Nginx (`/etc/nginx/conf.d/megeres.conf`) détecte ce fichier et redirige tout le trafic vers `/maintenance/index.html`. Les assets de la page (fonts, image de fond, logo, favicon) sont exemptés de la redirection.

### Commandes
* **Activer :** `touch /var/www/lesmegeres/.maintenance`
* **Désactiver :** `rm /var/www/lesmegeres/.maintenance`

### Bloc Nginx concerné (`/etc/nginx/conf.d/megeres.conf`)
```nginx
set \$maint 0;
if (-f /var/www/lesmegeres/.maintenance) { set \$maint 1; }
if (\(uri ~* "^/(maintenance/\vert{}images/favicon/\vert{}images/logohumous)") { set \)maint 0; }
if (\$maint = 1) {
    return 302 /maintenance/index.html;
}
```
*(Le même bloc est présent dans `/var/www/lesmegeres/nginx-lesmegeres.conf`).*

---

## 3) Environnement de Production

### Mécanisme
En production sur YunoHost, Nginx détecte la présence du fichier-drapeau `/var/www/my_webapp/www/.maintenance`. Lorsqu'il est présent, le serveur renvoie un code HTTP **`503 Service Unavailable`** (recommandé pour le SEO afin d'éviter que les moteurs de recherche n'indexent la page de maintenance) et affiche `/var/www/my_webapp/www/maintenance/index.html` via le bloc interne `@maintenance`.

Cette configuration est isolée dans `/etc/nginx/conf.d/lesmegeresdelhumus.fr.d/00-custom-global.conf` afin de ne pas être écrasée lors des mises à jour de `my_webapp`.

### Activer le mode maintenance en production
```bash
ssh -p 1000 root@192.168.0.51 "touch /var/www/my_webapp/www/.maintenance"
```

### Désactiver le mode maintenance en production
```bash
ssh -p 1000 root@192.168.0.51 "rm -f /var/www/my_webapp/www/.maintenance"
```

### Bloc Nginx concerné (`00-custom-global.conf`)
```nginx
# Gestion du mode maintenance
if (-f /var/www/my_webapp/www/.maintenance) {
    return 503;
}
error_page 503 = @maintenance;

location @maintenance {
    root /var/www/my_webapp/www/maintenance;
    try_files /index.html =503;
    internal;
}
```

### Assets et mise à jour de la page de maintenance
La page et ses ressources autonomes doivent être présentes dans `/var/www/my_webapp/www/maintenance/` :

| Fichier | Chemin local | Chemin production |
| :--- | :--- | :--- |
| Page HTML | `/var/www/lesmegeres/maintenance/index.html` | `/var/www/my_webapp/www/maintenance/index.html` |
| Image de fond | `/var/www/lesmegeres/maintenance/bg.jpg` | `/var/www/my_webapp/www/maintenance/bg.jpg` |
| Fonts Belleza | `/var/www/lesmegeres/maintenance/fonts/` | `/var/www/my_webapp/www/maintenance/fonts/` |

**Synchroniser le dossier maintenance vers la production :**
```bash
rsync -avz -e "ssh -p 1000" \
  /var/www/lesmegeres/maintenance/ \
  root@192.168.0.51:/var/www/my_webapp/www/maintenance/
```

---

## 4) Historique (Configuration obsolète)
> **Note historique :** Avant la mise en production sur la racine, l'application YunoHost `my_webapp` était installée sur le chemin `/maintenance` et déclarée par défaut dans SSOWAT, redirigeant `/` en `302 /maintenance`. Cette architecture (ainsi que `webapp__3` sur `/site1`) a été supprimée lors de l'installation du site définitif à la racine du domaine et du déplacement de Nextcloud sur `nextcloud.lesmegeresdelhumus.fr`.