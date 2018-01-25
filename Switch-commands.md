# Switch commands **WORK IN PROGRESS**

## Basics commands to configure switchs
relate to [this](https://github.com/MathieuAuclair/NetworkAcademy/blob/master/VLAN.pkt) to see the network map

## Setup Cisco switch C2950

### Enter configuration mode
#### This mode is required to for all the commands listed below 

```
# enter admin mode
enable

# enter configuration mode
conf t
```

### Basic commands

```
# change hostname
hostname {NAME}

# create/modify admin password
enable secret {PASSWORD}

#create/modify security message 
banner motd {MESSAGE}

```

###

# select default vlan
interface vlan1

# give yourself an IP address
ip address 192.168.0.1 255.255.255.0
```
```

### Verify connection to other switch

```
# MAC address
show arp

# ip address
show neighbors
```

### setting up vlan

```
# select and create vlan 10
vlan 10
# give vlan 10 a name
name vlan10
```

### setting up trunk connections

```
# select interface (port)
int f0/1

# set trunk connection
switchport mode trunk

# set trunk allowed vlan
switchport trunk allowed vlan 10

# login into cli
login
```
