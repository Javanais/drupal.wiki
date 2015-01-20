# Installation
`$ apt-get install sudo`

`$ echo "deb http://debian.aegirproject.org stable main" | sudo tee -a /etc/apt/sources.list.d/aegir-stable.list`

`$ wget -q http://debian.aegirproject.org/key.asc -O- | sudo apt-key add -`

`$ sudo apt-get update`

`$ sudo apt-get install mysql-server`

`$ sudo mysql_secure_installation`

`$ sudo apt-get install aegir2`

Plus d'info, voir : http://community.aegirproject.org/node/400#Requirements_for_automatic_install_on_Debian