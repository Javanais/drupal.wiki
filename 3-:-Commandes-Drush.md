# Pré-requis
Toutes les commandes drush doivent être exécutées en tant que "aegir", pour cela :  

    su -s /bin/bash aegir




 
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