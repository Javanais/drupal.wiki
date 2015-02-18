    $sudo apt-get update
    $apt-get install sudo
    $echo "deb http://debian.aegirproject.org stable main" | sudo tee -a /etc/apt/sources.list.d/aegir-stable.list
    $wget -q http://debian.aegirproject.org/key.asc -O- | sudo apt-key add -
    $sudo apt-get update
    $sudo apt-get install mysql-server
    ... Installation guidée de Mysql-server
    $sudo mysql_secure_installation
    ... Configuration guidée
    $sudo apt-get install aegir2
    ... Postfix configuration 1 : Mail server configuration : Internet site
    ... Postfix configuration 2 : System mail name : vps129112.ovh.net
    .... Configuring aegir2-hostmaster : Database server password : xxxx

    Aegir frontend bootstrap correctly, operation was a success!
    Use this URL to login on your new site:
    http://vps129112.ovh.net/user/reset/1/1424266009/b96968abfe3e0622c6c3cfb4cd811d0e/login

Plus d'info  
http://community.aegirproject.org/node/400