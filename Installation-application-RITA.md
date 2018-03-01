`sudo apt-get install r-base`
<br>
installer les différents packages que nous utiliserons pour cette application,pour cela il executer le fichier installation.R présent dans le dossier R
<br> 
`sudo su - \-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""`
<br>
`sudo apt-get install gdebi-core`
<br>
`wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.6.875-amd64.deb`
<br>
`sudo gdebi shiny-server-1.5.6.875-amd64.deb`
<br>
ne pas oublier de changer le nom de l’utilisateur dans le fichier
<br>
`/etc/shiny-server/shiny-server.conf`
<br>
 lancer le server shiny
<br>
`sudo service shiny-server start`
<br>
http://nom ou adresse IP de votre machine serveur:3838/