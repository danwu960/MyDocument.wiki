According to url below, install prerequisites
- https://github.com/pelagios/recogito2

#install java jdk
- sudo apt update
- sudo apt install default-jre
- sudo apt install default-jdk
#add JAVA_HOME variable into the system
- sudo vi /etc/environment
#add JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
- sudo update-alternatives --config java

#install nvm
- https://github.com/nvm-sh/nvm#install--update-script
- curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

#install postgresql
#use postgresql
- sudo -i -u postgres
- psql
- \q (and then exit with 'quite')
- createdb recogito
- 

#install elasticsearch, change the version in repository link
- https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-18-04
- curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
- echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
- sudo apt update
- sudo apt install elasticsearch
#configure elasticsearch
- sudo vi /etc/elasticsearch/elasticsearch.yml

#install docker
- 

#install nginx, and open ufw MAKE SURE OPEN SSH port 22!

#build bocker image with Dockerfile downloaded in recogito, go to recogito directory
-  sudo docker build -t recogito-master-2021-01-21(this name should be identical with the image definition in Dockerfile)
