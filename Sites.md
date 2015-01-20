# Création d'un site 

### 1. Ajout d'un alias drush pour un site

    drush provision-save '@site.demo.javanais.fr' --context_type='site' --uri='site.demo.javanais.fr' --platform='@platform_drupal79' --server='@server_master' --db_server='@server_localhost' --profile='default' --client_name='admin'