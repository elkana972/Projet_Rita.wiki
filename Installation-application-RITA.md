`sudo apt-get install r-base`
<br> 
# Installation de shiny server
<br> 
`sudo su - \-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""`
<br> 
`sudo apt-get install gdebi-core`
<br> 
`wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.6.875-amd64.deb`
<br> 
`sudo gdebi shiny-server-1.5.6.875-amd64.deb`
#
# Installation rstudio
<br>
`sudo apt-get install gdebi-core`
<BR>
`wget https://download1.rstudio.org/rstudio-1.0.44-amd64.deb`
<br>
`sudo gdebi rstudio-1.0.44-amd64.deb`
#
#Installation github
`sudo apt-get install git`
<BR>
Commandes pour envoyer les modifications sur github
<BR>
`sudo git add .`
<br>
`sudo git commit -a`
<BR>
`sudo git push `
<br>
#

# Installation de l'application web
<BR>
`cd /srv/shiny-server/sample-apps`
<br>
`sudo git clone https://github.com/elkana972/Projet_Rita.git`
<BR>
`donner les droits`
<br>
`sudo chmod -R 777 Projet_Rita/`
<br>
#

# Installations des différents paquets pour faire de la cartographie
<br>
`sudo apt-get install libudunits2-dev`
<BR>
`sudo apt-get update && sudo apt-get install libgdal-dev libproj-dev`
<br>
Installer java
<br>
`sudo apt-get install default-jre`
<br>
`sudo apt-get install default-jdk`
<br>
`sudo add-apt-repository ppa:webupd8team/java`
<br>
`sudo apt-get update`
<br>
`sudo apt-get install oracle-java8-installer`
<br>
`sudo update-alternatives --config java`
<br>
Copy the path from your preferred installation and then open /etc/environment using nano or your favorite text editor.
<br>
`sudo gedit /etc/environment`
<br>
`JAVA_HOME="/usr/lib/jvm/java-8-oracle/jre/bin/java"`
<br>
`source /etc/environment`
<br>
`echo $JAVA_HOME`
<br>
Installer tmap pour les cartes(SIG)
<br>
Install fundamental spatial libraries (needed for sf, sp, rgdal, rgeos)
<br>
`sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable`
<br>
`sudo apt-get update`
<br>
`sudo apt-get install libudunits2-dev libgdal-dev libgeos-dev libproj-dev`
<br> 
Install v8, needed for the R package V8 which reverse imports geojsonio and rmapshaper -> tmaptools -> tmap
<br>
`sudo apt-get install libv8-3.14-dev`
<br>
Install jq, needed for the R package jqr whith reverse imports: geojson -> geojsonio -> rmapshaper -> tmaptools -> tmap
<br>
`sudo add-apt-repository -y ppa:opencpu/jq`
<br>
`sudo apt-get update -q`
<br>
`sudo apt-get install -y libjq-dev`
<br>
Install libraries needed for the R package protolite, which reverse imports: geojson -> geojsonio -> rmapshaper ->tmaptools -> tmap
<br>
`sudo apt-get install -y libprotobuf-dev protobuf-compiler`
<br>
Other libraries
<br>
`sudo apt-get install libssl-dev`
<br>
`sudo apt-get install libcairo2-dev`
<br>
#

# Executer les commandes suivantes dans R 
install.packages("devtools")
<br>
install_github("mtennekes/tmaptools")
<br>
install_github("mtennekes/tmap")
<br>
install.packages("Rcpp")
<br>
install.packages("shinyjs")
<br>
executer le fichier installation.R présent dans le dossier R, pour savoir si toutes les installations sont réussies cette  fonction doit nous renvoyer 0 comme résultat  sum(unlist(g))-length(packs)

#

# Base de données
creer un dossier avec le nom data_rita/ à la racine du dossier personnel
<br>
`cd ~`
#

Dans le fichier shiny-server.conf modidier shiny avec le nom de l'utilisateur exemple (run_as lesmond; )
<br>
`sudo gedit /etc/shiny-server/shiny-server.conf`
<br>
 lancer le server shiny
<br>
`sudo service shiny-server start`
<br>
http://nom ou adresse IP de votre machine serveur:3838/sample-apps/ 
<br>
exemple http://localhost:3838/sample-apps/Projet_Rita/R/app_index/