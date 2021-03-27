# Pulling Wordlists
```
cewl (webpage)
-d (number) - Depth to spider to. How many links deep will cewl go to pull words - Defaults to 2 
-m (number) - Minimum word length - defaults to 3
-c - Counts the instances of each word
-w (FileName) - Provides the file it will output the wordlist to 
```
# Custom wordlist parser 
* Takes lists from cewl with the -c flag
* (Link)[https://repl.it/@DavidSertile/OldfashionedLavenderMass#main.py]
# rsmangler
```
rsmangler 
-x (number) - Maximum word size
-m (number) - Minimum word size
-o (name) - file to output wordlist to 
-f (filename) - file to input words from \
```
# Medusa
```
medusa
-h - specifies the host 
-H - Host file
-u - username
-U - Username file
-p - password
-P - Password file 
-L - Parallelize login attempts (1 username per thread)
-f - Stop after first successful login
-M - Specifies the module name 
   SSH is for SSH logins
   HTTP is for HTTP logins

medusa -h (target IP) -u (username) -P (password file) -L -M http
```