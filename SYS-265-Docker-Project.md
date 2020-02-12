# Summary
* Drupal frontend to interact with the user.
* Mysql 5.7 backend to store the data to display on Drupal.
## Installing Drupal
* Run the script [wordpress install script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/drupal/drupalinstall.sh).
* Open your browser and access localhost:80 to configure drupal.
* Make sure to select the MySQL database option on the Set up Database step.
* As it comes default in the docker-compose file, the username and password are drupal for the database. 
* Make sure to open the advanced options when setting up the database. The host will be mysql and the port will be 3306