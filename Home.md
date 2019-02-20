Welcome to SDN POX Firewall wiki!


# 1. Purpose
Implementation of stateful firewall using POX controller

# 2. Topology
![](https://github.com/codes-libertes/sdn-pox-firewall/blob/master/topology.jpeg)
```
Nous avons  crée trois sous réseaux :
2.1 Le premier : 192.168.1.0 /24 
   Ce dernier est compose de :
*    1- PC portable (PC1) adresse 192.168.1.2/	24
*    2- PC  POSSTE (PC2) adresse 192.168.1.3/	24, port : eth2 /
*    3- Un switch (SW1) adress 192.168.1.1/24 ; port :1
      ip interface int_1 address 192.168.1.1
      ip interface int_1 vlan 1
      show ip interface

2.2 Le deuxième  est compose de :
*    1- PC portable (PC3) adresse 192.168.10.3 /24
*    2- PC  POSSTE (PC2) adresse 192.168.10.2/24, port : eth2 /
*    3- Un switch (SW2) adress 192.168.10.1/24 ; port :3  
      ip interface int_2 address 192.168.10.1
      ip interface int_2 vlan 1
      show ip interface

2.3 Le troisième  est compose de :
*    1- PC portable (PC3) adresse 192.168.20.1/24
*    2- PC  POSSTE (PC4) adresse 192.168.20.3/24, port : eth2 /
*    3- Un switch (SW3) adress 192.168.20.2/24 ; port :3  
```
```
* Associate Port to Vlan
    vlan x port default 1/2
    interfaces 1/2 admin up
* Create Interface
    ip interface int_x address 192.168.10.5/24
* Associate Interface to Vlan
    ip interface int_x vlan x
```
```
cisco#enable
cisco#show vlan
cisco#show running-config
cisco#configure terminal
cisco(config)#interface vlan 1
cisco(config-if)#ip address 192.168.10.1 255.255.255.0
cisco(config-if)#exit
cisco(config)#ip default-gateway 192.168.10.254
cisco(config)#exit
cisco#copy running-config startup-config
```
# 3. Instructions
## 3.1 Download codes
```
mkdir sdn
cd sdn

git clone git://github.com/mininet/mininet
sudo mininet/util/install.sh -a
sudo mn -c
sudo mn --test pingall

sudo /usr/local/share/openvswitch/scripts/ovs-ctl --system-id=1 start

git clone https://github.com/codes-libertes/sdn-pox-firewall.git

cp -rfpv sdn-pox-firewall/mn_firewall.py mininet/
cp -rfpv sdn-pox-firewall/firewall.config pox/
cp -rfpv sdn-pox-firewall/stateful_firewall_debug.py pox/
```
## 3.2 Open a terminal for Mininet
```
cd mininet/
chmod 777 mn_firewall.py 
sudo mn -c
sudo ./mn_firewall.py 

mininet> xterm h1 h2 
mininet> sh ovs-vsctl show
mininet> sh ovs-ofctl dump-flows s1
mininet> sh ovs-ofctl del-flows s1
```


## 3.3 Open a terminal for Pox
### 3.3.1 Test L4 firewall
```
cd pox/
chmod 777 stateful_firewall_debug.py 
./pox.py stateful_firewall_debug --config_l4=./l4.fw.rules.config
```
### 3.3.2 Test L3 firewall
```
cd pox/
chmod 777 stateful_firewall_debug.py 
./pox.py stateful_firewall_debug --config_l3=./l3.fw.rules.config
```
### 3.3.3 Test L2 firewall
```
cd pox/
chmod 777 stateful_firewall_debug.py 
./pox.py stateful_firewall_debug --config_l2=./l2.fw.rules.config
```
### 3.3.4 Test L2/L3/L4 firewall
```
cd pox/
chmod 777 stateful_firewall_debug.py 
./pox.py stateful_firewall_debug --config_l4=./l4.fw.rules.config --config_l3=./l3.fw.rules.config --config_l2=./l2.fw.rules.config
```
# 4. Test

## 4.1 Test TCP 
```
h1> iperf -c 10.0.0.2 -p 5001 -n 1 -l 32K
h2> iperf -s -p 5001 -i 1
```
## 4.2 Test UDP
```
h1> iperf -c 10.0.0.2 -u -t 100
h2> iperf -s -u -i 1
```
## 4.3 Test ARP
```
h1> sudo arp-scan --interface=h1-eth0 10.0.0.2/24
h1> ping 10.0.0.2
h2> arp -n
h2> arp -d 10.0.0.2
```

## 4.4 Test TCP SYN flood
h1> nmap -sS 10.0.0.2

# 5. Open vSwitch
## 5.1 Download,install Open vSwitch (http://www.openvswitch.org)
```
su
apt-get install libssl-dev
tar -xzvf openvswitch-2.10.1.tar.gz 
cd openvswitch-2.10.1
./configure --with-linux=/lib/modules/4.9.0-8-amd64/build  (attention !!! changeable)
make 
make install
make modules_install
```
## 5.2 Verify the kernel-module-lists 
```
lsmod | grep openvswitch
```
## 5.3 Test Open vSwitch
```
export PATH=$PATH:/usr/local/share/openvswitch/scripts
ovs-ctl --system-id=1 start
```
## 5.4 Configure OVS
```
ovs-vsctl add-br br0
vs-vsctl add-port br0 eth0
vs-vsctl add-port br0 eth1

ip addr flush dev eth0
ip addr add 192.168.128.5/24 dev br0
ip link set br0 up

ip addr flush dev eth1
ip addr add 192.168.128.5/24 dev br0
ip link set br0 up
```
# Tips
## How to kill a process
```
sudo ps -aux | grep pox
-----xxx  1.9  0.5 265612 20608 pts/2    Sl+  22:39   0:00 python2.7 -u ./pox.py fw --configuration=./firewall.config
sudo kill -9 xxx
```

# Sites
```
http://docs.openvswitch.org/en/latest/intro/install/general/
http://www.openvswitch.org/download/
```