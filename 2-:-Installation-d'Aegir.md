# Sur un Debian 7  

    sudo apt-get update
    apt-get install sudo
    echo "deb http://debian.aegirproject.org stable main" | sudo tee -a /etc/apt/sources.list.d/aegir-stable.list
    wget -q http://debian.aegirproject.org/key.asc -O- | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install mysql-server
    sudo mysql_secure_installation
    sudo apt-get install aegir2

Et voilà !

    Aegir frontend bootstrap correctly, operation was a success!
    Use this URL to login on your new site:
    http://vps129112.ovh.net/user/reset/1/1424266009/xxx/login

Plus d'info  
http://community.aegirproject.org/node/400