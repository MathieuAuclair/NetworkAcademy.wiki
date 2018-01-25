# Chapter 5

## how to make vlan
relate to [this](https://github.com/MathieuAuclair/NetworkAcademy/blob/master/VLAN.pkt) to see the network map

### Setup Cisco switch C2950 for vlan 

```
# enter admin mode
enable

# enter config mod
configure terminal

# login into cli
login

# select default vlan
interface vlan1

# give yourself an IP address
ip address 192.168.0.1 255.255.255.0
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
```
