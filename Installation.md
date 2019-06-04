## Installation de tomcat
Prérequis: 
- JDK 11
- Serveur Ubuntu 16.04
### Création de l'utilisateur Tomcat
```$ sudo groupadd tomcat```  
```$ sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat```
### Tomcat installation
```$ cd /tmp```  
```$ curl -O <adresse du tar.gz>```

Installation de tomcat dans /opt/tomcat
```$ sudo mkdir /opt/tomcat```  
```$ sudo tar xzvf <nom du fichier>.tar.gz -C /opt/tomcat --strip-components=1```  

Mise à jour des permissions  
```$ cd /opt/tomcat```  
Donne les droits de groupe à tomcat  
```$ sudo chgrp -R tomcat /opt/tomcat```  
```$ sudo chmod -R g+r conf```  
```$ sudo chmod g+x conf```  
```$ sudo chown -R tomcat webapps/ work/ temp/ logs/```  
### Systemd service file
Mise à jour de jdk  
```$ sudo update-java-alternatives -l```  

Changer la ligne Environment=JAVA_HOME=   par la path vers la version de jdk par exemple /usr/lib/jvm/java-1.11.0-openjdk-amd64  
```$ sudo nano /etc/systemd/system/tomcat.service```  
Recharger le deamon  
```$ sudo systemctl daemon-reload```  
Démarrer le service Tomcat
```$ sudo systemctl start tomcat```
Vérifier si le status est running
```$ sudo systemctl status tomcat```
### Parefeu
Tomcat utilise le port :8080
```$ sudo ufw allow 8080```

Vérifier si l'accès est possible
```http://server_domain_or_IP:8080```
```$ sudo systemctl enable tomcat```

## Installation de mysql
````$ sudo apt-get install mysql-server```
Démarrer mysql
````$ systemctl start mysql```
Autoriser le lancement de mysql au reboot
```$ systemctl enable mysql```

### Script
Pour le bon fonctionnement de site, nous avons besoin de lancer des ficher script afin de mettre en place la base de donnée.

On utilise cette commande pour lancer un fichier .sql:
```\. <lien-du-script>;```  

Il faudra donc lancer dans l'ordre les fichier createBD.sql puis scriptBD.sql 

### Expoter le projet vers le serveur
Pour cela il suffit d'exporter le projet en .war a partir de l'IDE et de placer le fichier .war dans le dossier webapps de tomcat.
