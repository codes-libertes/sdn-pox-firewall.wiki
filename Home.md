Welcome to SDN POX Firewall wiki!


# 1. Purpose
Implementation of stateful firewall using POX controller

# 2. Topology
![](https://github.com/codes-libertes/sdn-pox-firewall/blob/master/topology.jpeg)
## 2.1 Switch Configuration
```
cisco#enable
cisco#show vlan
cisco#show running-config
cisco#configure terminal
cisco(config)#ip default-gateway 192.168.x.254
cisco(config)#exit
cisco#copy running-config startup-config
```
```
cisco#erase startup-config 
```
```
cisco(config)#vlan x 
cisco(config-vlan)#name vlan_x 
cisco(config-vlan)#exit 
cisco(config)#interface fastEthernet 0/1 
cisco(config-if)#switchport mode access 
cisco(config-if)#switchport access vlan x
cisco(config-if)#exit
cisco(config)#interface fastEthernet 0/11 
cisco(config-if)#switchport mode access 
cisco(config-if)#switchport access vlan x 
cisco(config-if)#exit
cisco(config)#ip default-gateway 192.168.x.1
cisco(config)#exit
cisco#copy running-config startup-config
 
```
## 2.2 Host Configuration
```
@MAC
@MAC MODE
@IP 192.168.x.y/24 192.168.x.254
ifconfig ethx down
ifconfig ethx up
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
```
h1> nmap -sS 10.0.0.2
```
## 4.5 Test TCP Connection test
```
h1> nc -z 10.0.0.2 5002
```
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
https://brezular.com/2011/06/25/openvswich-vlans-trunks-l3-vlan-interface-intervlan-routing-configuration-and-testing/
```
ovs-vsctl add-br br0
ovs-vsctl add-port br0 eth1 tag=10
ovs-vsctl add-port br0 eth2 tag=20
ovs-vsctl add-port br0 vlan10 tag=10 -- set interface vlan10 type=internal
ovs-vsctl add-port br0 vlan20 tag=20 -- set interface vlan20 type=internal
ifconfig vlan10 192.168.1.254 netmask 255.255.255.0
ifconfig vlan20 192.168.10.254 netmask 255.255.255.0
sysctl net.ipv4.ip_forward
sysctl -w net.ipv4.ip_forward=1
netstat -nra
```
## 5.4.1 Host
```
ifconfig eth0 192.168.10.1 netmask 255.255.255.0
route add default gw 192.168.10.254
```

## 5.5 OVS Namespace without vlan (same subnet)
http://plasmixs.github.io/network-namespaces-ovs.html
## 5.5.1 Namespace 1 (First Terminal)
```
sudo ip netns add ns1
ip netns list
sudo ip link add vns1 type veth peer name vpeerns1
sudo ip link set vpeerns1 netns ns1
sudo ip netns exec ns1 ip link
sudo ip link set vns1 up
sudo ip netns exec ns1 ip addr add 1.1.1.1/24 dev vpeerns1
sudo ip netns exec ns1 ip link set vpeerns1 up
sudo ip netns exec ns1 ip addr
sudo ip netns exec ns1 ping 1.1.1.2 -c 1

```
## 5.5.2 Namespace 2 (Second Terminal)
```
sudo ip netns add ns2
ip netns list
sudo ip link add vns2 type veth peer name vpeerns2
ifconfig
sudo ip link set vpeerns2 netns ns2
ifconfig
sudo ip netns exec ns2 ip link
sudo ip link set vns2 up
sudo ip netns exec ns2 ip addr add 1.1.1.2/24 dev vpeerns2
sudo ip netns exec ns2 ip link set vpeerns2 up
sudo ip netns exec ns2 ip addr
sudo ip netns exec ns2 ping 1.1.1.1 -c 1

```
## 5.5.3 OVS (Third Terminal)
```
/usr/local/share/openvswitch/scripts/ovs-ctl --system-id=1 restart
ovs-vsctl add-br br0
ovs-vsctl add-port br0 vns1
ovs-vsctl add-port br0 vns2
ovs-vsctl show
ovs-ofctl dump-flows br0
ovs-ofctl del-flows br0         (attention !!!)
ovs-ofctl dump-ports br0
ovs-vsctl set-controller br0 tcp:127.0.0.1:6633
```
## 5.6 OVS Namespace with vlan (same subnet)
http://plasmixs.github.io/network-namespaces-ovs.html
## 5.6.1 Namespace 1 (First Terminal)
```
sudo ip netns add ns1
ip netns list
sudo ip link add vns1 type veth peer name vpeerns1
sudo ip link set vpeerns1 netns ns1
sudo ip netns exec ns1 ip link
sudo ip link set vns1 up
sudo ip netns exec ns1 ip link add link vpeerns1 name vpeerns1.100 type vlan id 100
sudo ip netns exec ns1 ip addr add 2.2.2.1/24 dev vpeerns1.100
sudo ip netns exec ns1 ip link set vpeerns1.100 up
sudo ip netns exec ns1 ping 2.2.2.2 -c 1
```
## 5.6.2 Namespace 2 (Second Terminal)
```
sudo ip netns add ns2
ip netns list
sudo ip link add vns2 type veth peer name vpeerns2
ifconfig
sudo ip link set vpeerns2 netns ns2
ifconfig
sudo ip netns exec ns2 ip link
sudo ip link set vns2 up
sudo ip netns exec ns2 ip link add link vpeerns2 name vpeerns2.200 type vlan id 200
sudo ip netns exec ns2 ip addr add 2.2.2.2/24 dev vpeerns2.200
sudo ip netns exec ns2 ip link set vpeerns2.200 up
sudo ip netns exec ns2 ip addr

```
## 5.6.3 OVS (Third Terminal)
```
/usr/local/share/openvswitch/scripts/ovs-ctl --system-id=1 restart
ovs-vsctl add-br br0
ovs-vsctl add-port br0 vns1
ovs-vsctl add-port br0 vns2
ovs-vsctl show
ovs-ofctl del-flows br0 
ovs-ofctl -O openflow14 add-flow br0 "dl_vlan=100 actions=mod_vlan_vid:200,output:2"
ovs-ofctl -O openflow14 add-flow br0 "dl_vlan=200 actions=mod_vlan_vid=100,output:1"
ovs-ofctl dump-ports br0
ovs-ofctl del-flows br0 
ovs-vsctl set-controller br0 tcp:127.0.0.1:6633 (Controller will filter VLAN-PACKETs)

```
## 5.7 OVS Namespace without vlan (different subnets)
https://www.youtube.com/watch?v=TD5wmoD7XOE&list=UUEoaojfEY_6L5TWWjIn9t9Q
## 5.7.1 Namespace 1 (First Terminal)
```
sudo ip netns add ns1
ip netns list
sudo ip link add vnseth10 type veth peer name vpeernseth10
ip link set vpeernseth10 netns ns1
sudo ip netns exec ns1 ip addr add 10.0.0.1/24 dev vpeernseth10
sudo ip netns exec ns1 ip link set vpeernseth10 up
sudo ip netns exec ns1 ip addr
sudo ip netns exec ns1 ip link
sudo ip link set vnseth10 up
sudo ip netns exec ns1 ping 20.0.0.1 -c 1
```
## 5.7.2 Namespace 2 (Second Terminal)
```
sudo ip netns add ns2
ip netns list
sudo ip link add vnseth20 type veth peer name vpeernseth20
ip link set vpeernseth20 netns ns2
sudo ip netns exec ns2 ip addr add 20.0.0.1/24 dev vpeernseth20
sudo ip netns exec ns2 ip link set vpeernseth20 up
sudo ip netns exec ns2 ip addr
sudo ip netns exec ns2 ip link
sudo ip link set vnseth20 up
sudo ip netns exec ns2 ping 10.0.0.1 -c 1

```
## 5.7.3 OVS (Third Terminal)
```
/usr/local/share/openvswitch/scripts/ovs-ctl --system-id=1 restart
ovs-vsctl add-br br0
ovs-vsctl add-port br0 vnseth10
ovs-vsctl add-port br0 vnseth20
ovs-vsctl show
ovs-ofctl dump-flows br0
ovs-ofctl del-flows br0         (attention !!!)
ovs-ofctl dump-ports br0
ovs-vsctl set-controller br0 tcp:127.0.0.1:6633
```

## 5.8 OVS
```
ovs-vsctl -- --columns=name,ofport list Interface
ovs-ofctl add-flows br0 tables
ovs-ofctl del-flows br0
ovs-ofctl dump-flows br0
```

# 6.0 POX Without mininet
```
su
ovs-ctl --system-id=1 start
ovs-ctl --system-id=1 restart
ovs-vsctl add-br br0
ovs-vsctl set-controller br0 tcp:127.0.0.1:6633
ovs-vsctl add-port br0 eth0
ovs-ofctl dump-flows br0
ovs-ofctl dump-ports br0
#ip addr flush dev eth0
#ip addr add 192.168.20.2/24 dev br0
#ip link set br0 up


```
```
apt-get install git
apt-get install -y python-netaddr
git clone https://github.com/codes-libertes/sdn-pox-firewall.git
git clone https://github.com/noxrepo/pox.git
cd pox/
cp -rfpv ../sdn-pox-firewall/l4.fw.rules.config ./
cp -rfpv ../sdn-pox-firewall/stateful_firewall_debug.py ./
./pox.py stateful_firewall_debug --config_l4=./l4.fw.rules.config
```
http://www.firewall.cx/cisco-technical-knowledgebase/cisco-routers/327-cisco-router-dynamic-nat.html
```
Router#configure terminal
Router(config)#interface fastEthernet 0/0
Router(config-if)#ip address 192.168.1.1 255.255.255.0
Router(config-if)#no shutdown
Router(config)#interface serial 0/2/0
Router(config-if)#ip address 172.22.0.1 255.255.255.0
Router(config-if)#clock rate 64000
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#router rip 
Router(config-router)#version 2
Router(config-router)#network 192.168.1.0
Router(config-router)#network 172.22.0.0
Router#show ip route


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