# Chapter 2
## Console connection types
> ssh (secure shell login)

> ~~telnet~~ (depricated)

> aux (only for command output)


## Popular terminal emulator
* PuTTY
* Tera Term
* SecureCRT
* HyperTerminal

## Basic cisco command...
### setting up system
```
# display system time
show clock

# enter sudo mode
enable

# set system clock manually
clock set hh:mm:ss {Month} dd yyyy
```
### connected interfaces

```
# show all connected interfaces
show interface

# show running protocol on interfaces
ip int brief
```
### switch network configuration
```
# save current settings
copy 

# enter config setup
config t

# enter vlan config
interface vlan 1

# set static IP with submask (in config mode)
ip address {adressIP} {subMask}

# show switch IP
show ip interface
```
### change port virtual terminal right

```
# select virtual terminal 0 to 4 to assign them to [...]
line vty 0 4

# set communication protocol for connection (ex... telnet)
transport input {input}
```

### login as root user 

```
# chroot or runas for cisco
login
```




