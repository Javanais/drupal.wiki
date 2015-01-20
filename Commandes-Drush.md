# Pré-requis
Toutes les commandes drush doivent être exécutées en tant que "aegir", pour cela :  

    su -s /bin/bash aegir

# Création des plateformes
Les plateformes sont crées en utilisant des fichiers .make (voir [drush make](https://www.drupal.org/project/drush_make))  
Par commodité, nous plaçons les fichiers make dans le même dossier  

    mkdir ~/makefiles

## Exemple pour un drupal 7.9 :  
    
    api = 2
    core = 7.x
    projects[drupal][type] = "core"
    projects[drupal][download][type] = "get"
    projects[drupal][download][url] = "http://ftp.drupal.org/files/projects/drupal-7.9.tar.gz"

## Exemple pour un drupal 7.34 :  
    
    api = 2
    core = 7.x
    projects[drupal][type] = "core"
    projects[drupal][download][type] = "get"
    projects[drupal][download][url] = "http://ftp.drupal.org/files/projects/drupal-7.34.tar.gz"


# Ajout d'un alias drush pour un site
    drush provision-save '@www.monsite.fr' --context_type='site' --uri='www.monsite.fr' --platform='@platform_drupal622' --server='@server_master' --db_server='@server_localhost' --profile='default' --client_name='admin'

Plus d'info, voir : http://community.aegirproject.org/content/manage-your-aegir-system-command-line