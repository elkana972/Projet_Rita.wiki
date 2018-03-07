`sudo apt-get install r-base`
<br> 
Installation de shiny server
<br>
`sudo su - \-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""`
<br>
`sudo apt-get install gdebi-core`
<br>
`wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.6.875-amd64.deb`
<br>
`sudo gdebi shiny-server-1.5.6.875-amd64.deb`
<br>
Installation rstudio
<br>
`sudo apt-get install gdebi-core`
<BR>
`wget https://download1.rstudio.org/rstudio-1.0.44-amd64.deb`
<br>
`sudo gdebi rstudio-1.0.44-amd64.deb`
<br>
Installation github
<BR>
`sudo apt-get install git`
<BR>
Installation de l'application web
<BR>
`cd /srv/shiny-server/sample-apps`
<br>
`sudo git clone https://github.com/elkana972/Projet_Rita.git`
<BR>
`donner les droits`
<br>
`sudo chmod -R 777 Projet_Rita/`
<br>
Commandes pour envoyer les modifications sur github
<BR>
`sudo git add .`
<br>
`sudo git commit -a`
<BR>
`sudo git push `
<br>
Installations des différents paquets pour faire de la cartographie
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

install.packages("devtools")
install_github("mtennekes/tmaptools")
install_github("mtennekes/tmap")

#
install.packages("Rcpp")


#
install.packages("shinyjs")

# creer un dossier avec le nom 
data_rita/



ne pas oublier de changer le nom de l’utilisateur dans le fichier
<br>
`/etc/shiny-server/shiny-server.conf`
<br>
 lancer le server shiny
<br>
`sudo service shiny-server start`
<br>
http://nom ou adresse IP de votre machine serveur:3838/