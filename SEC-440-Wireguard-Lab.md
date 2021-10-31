# AWS setup 
* Access the AWS console
* Select Launch an EC2 instance
* Select the t2.micro tier instance 
* Select the ubuntu 20.04 OS
* Add a Name tag and name it aws01
* Add a custom tcp port to the security group allowing access to 80/TCP and 51900/UDP
* Create a custom key pair & send it to xubuntu-lan box
* Chmod the key file. For this example I am using key.pem as the key file name
```
chmod 400 key.pem
```
* Open the instance in AWS and select Connect -> SSH Client
* Copy the example command and change the key file to key.pem
# Installing Wireguard
* Install the wireguard package
```
sudo apt-get install wireguard
```
# Creating keypairs
```
sudo -i 
cd /etc/wireguard
mask 077: wg genkey | tee privatekey | wg pubkey > publickey 
```
# Configuring the link 
* On AWS1
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
* On xubuntu-lan
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
# Linking the endpoints
* On xubuntu-lan
```
wg set wg0 peer (aws01 public key) allowed-ips
10.0.101.1/32 endpoint ec2-3-88-197-168.compute-1.amazonaws.com:51900
```
* On AWS01
```
wg set wg0 peer (xubuntu-lan public key) allowed-ips
10.0.101.2/32 endpoint 10.0.5.6:51900
```
# Saving the config
* Run the command 
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
* On both boxes, add the Address = line to [Interface]
* On xubuntu-lan, add the line PersistentKeepAlive = 25 to the [Peer] section
* On xubuntu-lan and AWS01, add the following lines to wg0.conf
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o ens162 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o ens162 -j MASQUERADE
```
* Run the following commands on xubuntu-lan to add forwarding capabilities
```
sysctl -w net.ipv4.ip_forward=1
sysctl -p
```