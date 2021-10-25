# AWS setup 
* Access the AWS console
* Select Launch an EC2 instance
* Select the t2.micro tier instance 
* Add a Name tag and name it aws01
* Add a custom tcp port to the security group allowing access to 80/TCP
* Create a custom key pair & send it to xubuntu-lan box
* Chmod the key file. For this example I am using key.pem as the key file name
```
chmod 400 key.pem
```
* Open the instance in AWS and select Connect -> SSH Client
* Copy the example command and change the key file to key.pem
# Installing Wireguard
## Amazon Linux 2 
* Install the repo 
```
amazon-linux-extras install -y epel
curl -L -o /etc/yum.repos.d/wireguard.repo https://copr.fedorainfracloud.org/coprs/jdoss/wireguard/repo/epel-7/jdoss-wireguard-epel-7.repo
```
* Install the wireguard-dkms and wireguard-tools packages with yum
## Ubuntu 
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
yum-config-manager --enable epel
yum install -y libmnl-devel
yum install -y kernel-devel-$(uname -r) kernel-tools* kernel-tools-$(uname -r)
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