# Install R
`sudo apt-get install r-base`
<br> 
# Install shiny server
### Install Shiny package after launching R consol
`sudo su - \-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""`

### Install gdebi package (useful for installing debian packages)
`sudo apt-get install gdebi-core`

### Download Shiny server debian package
`wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.6.875-amd64.deb`

### Install Shiny server from debian package
`sudo gdebi shiny-server-1.5.6.875-amd64.deb`

# Installation rstudio
### Download RStudio debian package
`wget https://download1.rstudio.org/rstudio-1.0.44-amd64.deb`

### Install RStudio from debian package
`sudo gdebi rstudio-1.0.44-amd64.deb`


# Install github

`sudo apt-get install git`

### Github push/pull commands

`sudo git add .`

`sudo git commit -a`

`sudo git push`


### Installing shiny apps from github repository

`cd /srv/shiny-server/sample-apps`

`sudo git clone https://github.com/elkana972/Projet_Rita.git`


### Give rights to github repository

`sudo chmod -R 777 Projet_Rita/`


# Install java

`sudo apt-get install default-jre`

`sudo apt-get install default-jdk`

`sudo add-apt-repository ppa:webupd8team/java`

`sudo apt-get update`

`sudo apt-get install oracle-java8-installer`

`sudo update-alternatives --config java`

Open /etc/environment using nano or your favorite text editor.

`sudo gedit /etc/environment`

Paste the path from your preferred installation (e.g. `JAVA_HOME="/usr/lib/jvm/java-8-oracle/jre/bin/java"` after the first line.

`source /etc/environment`

`echo $JAVA_HOME`

# Install cartography necessary packages and tools

`sudo apt-get install libudunits2-dev`

`sudo apt-get update && sudo apt-get install libgdal-dev libproj-dev`


Installer tmap pour les cartes(SIG)
<br>
Install fundamental spatial libraries (needed for sf, sp, rgdal, rgeos)
<br>

`sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable`

`sudo apt-get update`

`sudo apt-get install libudunits2-dev libgdal-dev libgeos-dev libproj-dev`

Install v8, needed for the R package V8 which reverse imports geojsonio and rmapshaper -> tmaptools -> tmap

`sudo apt-get install libv8-3.14-dev`

Install jq, needed for the R package jqr whith reverse imports: geojson -> geojsonio -> rmapshaper -> tmaptools -> tmap

`sudo add-apt-repository -y ppa:opencpu/jq`

`sudo apt-get update -q`

`sudo apt-get install -y libjq-dev`

Install libraries needed for the R package protolite, which reverse imports: geojson -> geojsonio -> rmapshaper ->tmaptools -> tmap

`sudo apt-get install -y libprotobuf-dev protobuf-compiler`

Other libraries

`sudo apt-get install libssl-dev`

`sudo apt-get install libcairo2-dev`

Instal rgdal

`sudo add-apt-repository 'deb https://mirror.ibcp.fr/pub/CRAN/bin/linux/ubuntu xenial/' `

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9`

`sudo apt-get update`

`sudo apt-get install libgdal1-dev libproj-dev libgeos-dev`

`sudo add-apt-repository 'deb http://ppa.launchpad.net/ubuntugis/ppa/ubuntu xenial main'`

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 314DF160`

`sudo apt update`

`sudo apt upgrade`

`sudo apt-get install r-base-core`


# Install R necessary packages
Executer les commandes suivantes dans R 

`install.packages("devtools")`

`library(devtools)`

`install_github("mtennekes/tmaptools")`

`install_github("mtennekes/tmap")`

`install.packages("Rcpp")`

`install.packages("shinyjs")`

executer le fichier `installation.R` présent dans le dossier R, pour savoir si toutes les installations sont réussies cette  fonction doit nous renvoyer 0 comme résultat  `sum(unlist(g))-length(packs)`


# Create a database folder

creer un dossier avec le nom data_rita/ à la racine du dossier personnel

`cd ~`

Dans le fichier shiny-server.conf modidier shiny avec le nom de l'utilisateur exemple (run_as lesmond; )

`sudo gedit /etc/shiny-server/shiny-server.conf`

 lancer le server shiny

`sudo service shiny-server start`

# Pull new version

Get into the right directory

`cd /srv/shiny-server/sample-apps/`


Remove old files

`sudo rm -R Projet_Rita/`

Pull new ones

`sudo git clone https://github.com/elkana972/Projet_Rita.git`

Give rights

`sudo chmod -R 777 Projet_Rita/`



http://nom ou adresse IP de votre machine serveur:3838/sample-apps/ 
<br>
exemple http://localhost:3838/sample-apps/Projet_Rita/R/app_index/