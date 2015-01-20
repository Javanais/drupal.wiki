# Pré-requis
Toutes les commandes drush doivent être exécutées en tant que "aegir", pour cela :  

    su -s /bin/bash aegir

# Création des plateformes (3 étapes)

### 1. Création du fichier make
Les plateformes sont crées en utilisant des fichiers .make (voir [drush make](https://www.drupal.org/project/drush_make))  
Par commodité, nous plaçons les fichiers make dans le même dossier  

    mkdir ~/makefiles

Exemple pour un drupal 7.9, on créé un fichier drupal-7.9.make contenant :  
    
    api = 2
    core = 7.x
    projects[drupal][type] = "core"
    projects[drupal][download][type] = "get"
    projects[drupal][download][url] = "http://ftp.drupal.org/files/projects/drupal-7.9.tar.gz"

Exemple pour un drupal 7.34, on créé un fichier drupal-7.34.make contenant :  
    
    api = 2
    core = 7.x
    projects[drupal][type] = "core"
    projects[drupal][download][type] = "get"
    projects[drupal][download][url] = "http://ftp.drupal.org/files/projects/drupal-7.34.tar.gz"

### 2. Générer l'alias drush pour la plateforme  
Exemple pour un drupal 7.9  

    drush --root='/var/aegir/platforms/drupal-7.9' provision-save '@platform_drupal79' --context_type='platform' --makefile='/var/aegir/makefiles/drupal-7.9.make'

Exemple pour un drupal 7.34

    drush --root='/var/aegir/platforms/drupal-7.34' provision-save '@platform_drupal734' --context_type='platform' --makefile='/var/aegir/makefiles/drupal-7.34.make'

### 3. Vérifier (Build) la plateforme

    drush @platform_drupal79 provision-verify
    drush @platform_drupal734 provision-verify

# Ajout d'un alias drush pour un site
    drush provision-save '@www.monsite.fr' --context_type='site' --uri='www.monsite.fr' --platform='@platform_drupal622' --server='@server_master' --db_server='@server_localhost' --profile='default' --client_name='admin'

Plus d'info, voir : http://community.aegirproject.org/content/manage-your-aegir-system-command-line