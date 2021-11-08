# Creating an Oauth App 
* Go to your settings page and go Settings > Developer Settings > Oauth Apps > New App
* Create a new app 
* Set the homepage url to https://127.0.0.1:5000
* Set the callback url to https://127.0.0.1:5000/callback
* Copy the secret somewhere safe
## Importing the oauth app (Local install)
* Git clone this repo and cd to the oauth app folder
* Create the creds.json file and make it similar to this
```
{
    "client_id":"(actual client id)",
    "client_secret":"(client secret that you copied somewhere safe)",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
## Running it locally
* Set up a virtual python environment
* Install dependencies
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.8-venv
```
* Install virtualenv with pip
```
pip3 install virtualenvwrapper
```
* Create a virtual environment in the directory
```
python3 -m venv venv 
```
* Use the virtual environment
```
source venv/bin/activate
```
* Install wheel
```
pip3 install wheel
```
* Install the requirements.txt 
```
pip3 install -r requirements.txt
```
* Run app.py with python3
```
python3 app.py
```