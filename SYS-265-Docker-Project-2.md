# Summary
* Jira is a frontend software development and business management software similar to Trello. 
* Runs on a backend of MySQL 5.7 
## Things to set up first
* Get an Atlassian account. This will come in handy later for generating a license for Jira Service Desk
## Installing using docker-compose
* Run the [jira install script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/drupal/drupalinstall.sh).
## Setting up the mysql server
* Run the command `docker exec -it <mysql container name> /bin/bash`
* This opens up a bash command prompt.
* Open up your mysql database using the command `mysql -u root -p` 
* There is already a user with the username and password jira. Feel free to change the password. 
* Run the command 

```
GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER,INDEX on <JIRADB>.* TO '<USERNAME>'@'<JIRA_SERVER_HOSTNAME>' IDENTIFIED BY '<PASSWORD>';
flush privileges;
```

## Finishing up
* The atlassian account will be used when installing to create a trial license for Jira Helpdesk
* The install process will take a while.