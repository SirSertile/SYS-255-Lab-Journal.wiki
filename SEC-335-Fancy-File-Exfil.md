# SCP
## General Format
```
scp (srchost:)(file1) (dsthost:)(file2)
```
## Sending a file to a host
```
scp (filename) (remote user)@(remote host):(remote filename)
```
## Pulling a file from a host
```
scp -r (remote user)@(remote host):(remote file) (local filename)
```
# Netcat
* On the receiving host
```
nc -l -p (port number) > (target file)
```
* On the sender
```
nc -w (timeout length) (IP of receiving host) (port number) < (file to send)
```
