`sudo apt-get install r-base`
<br>
`sudo su - \-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""`
`sudo apt-get install gdebi-core`
`wget https://download3.rstudio.org/ubuntu-12.04/x86_64/shiny-server-1.5.6.875-amd64.deb`
`sudo gdebi shiny-server-1.5.6.875-amd64.deb`
# lancer le server shiny
`sudo service shiny-server start`
> http://nom ou adresse IP de votre machine serveur:3838/