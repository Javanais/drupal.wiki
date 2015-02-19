# Pré-requis
Toutes les commandes drush doivent être exécutées en tant que "aegir", pour cela :  

    su -s /bin/bash aegir

# Création d'une plateforme (4 étapes)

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

### 2. Générer l'alias drush pour la plateforme  

    drush --root='/var/aegir/platforms/drupal-7.9' provision-save '@platform_drupal79' --context_type='platform' --makefile='/var/aegir/makefiles/drupal-7.9.make'

### 3. Vérifier (Build) la plateforme

    drush @platform_drupal79 provision-verify

### 4. Importer le site dans le backend Aegir (option)  

    drush @hostmaster hosting-import @platform_drupal79

# Création d'un site 

### 1. Ajout d'un alias drush pour un site (3 étapes)

    drush provision-save '@monsite.demo.javanais.fr' --context_type='site' --uri='monsite.demo.javanais.fr' --platform='@platform_drupal79' --server='@server_master' --db_server='@server_localhost' --profile='default' --client_name='admin'

### 2. Installation du site

    drush @monsite.demo.javanais.fr provision-install

### 3. Importer dans le backend (option)

    drush @hostmaster hosting-task @platform_drupal79 verify --force

### 4. Modifier mot de passe admin

    drush @monsite.demo.javanais.fr upwd admin --password="demo"
 
## Supprimer un site

    drush @monsite.demo.javanais.fr provision-delete

Attention, cette commande ne supprime pas le site (node) dans le backend, voir :  
https://www.drupal.org/node/1341698  
Pour supprimer le site et son entrée dans le backend :  

    drush @hostmaster hosting-task @monsite.demo.javanais.fr delete

# Cloner un site

    drush @monsite.demo.javanais.fr provision-clone test-monsite.demo.javanais.fr

Puis, pour avoir le site dans le backend :  

    drush @hostmaster hosting-task @platform_drupal622 verify --force

# Migrer site (mettre à jour version) :  

    drush @test-monsite.demo.javanais.fr provision-migrate @platform_drupal734
    drush @hostmaster hosting-import @test-monsite.demo.javanais.fr

Plus d'info, voir :  
http://community.aegirproject.org/content/manage-your-aegir-system-command-line