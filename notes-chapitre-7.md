# Chapter 7
## IPV6 protocol

### DualStack

IPV6 is compatible with IPV4 through tunneling, it uses NAT64 protocol to convert toward IPV4.
IPV6 can be use in local network, but it's not yet used as public IP adresses
[see more](https://superuser.com/questions/1067995/can-we-use-ipv6-addresses-only)

### encoding

#### Omit Leading 0s
The first rule to help reduce the notation of IPv6 addresses is to omit any leading 0s (zeros) in any 16-bit section or hextet. For example:
* 01AB can be represented as 1AB
* 09F0 can be represented as 9F0
* 0A00 can be represented as A00
* 00AB can be represented as AB

#### Omit All 0 Segments
The second rule to help reduce the notation of IPv6 addresses is that a double colon (::) can replace any single, contiguous string of one or more 16-bit segments (hextets) consisting of all 0s. 

The double colon (::) can only be used once within an address, otherwise there would be more than one possible resulting address. When used with the omitting leading 0s technique, the notation of IPv6 address can often be greatly reduced. This is commonly known as the compressed format.

this adress would be __invalid__ (it would create ambiguous compressed addresses):

~~2001:0DB8::ABCD:::::1234~~

this would be a __correct__ representation :

2001:0DB8:0:ABCD::1234



#### better than IPV4

IPV6 is hex based which makes it much more expandable than IPV4

Pv6 addresses are 128 bits in length and written as a string of hexadecimal values. Every 4 bits is represented by a single hexadecimal digit; for a total of 32 hexadecimal values, as shown in Figure 1. IPv6 addresses are not case-sensitive and can be written in either lowercase or uppercase. 

### Diffusion

* Unicast 
An IPv6 unicast address uniquely identifies an interface on an IPv6-enabled device. As shown in the figure, a source IPv6 address must be a unicast address.

* Multicast 
An IPv6 multicast address is used to send a single IPv6 packet to multiple destinations.

* Anycast
An IPv6 anycast address is any IPv6 unicast address that can be assigned to multiple devices. A packet sent to an anycast address is routed to the nearest device having that address. Anycast addresses are beyond the scope of this course.

> Unlike IPv4, IPv6 does not have a broadcast address. However, there is an IPv6 all-nodes multicast address that essentially gives the same result.

### IPv6 Prefix Length

Recall that the prefix, or network portion, of an IPv4 address, can be identified by a dotted-decimal subnet mask or prefix length (slash notation). For example, an IPv4 address of 192.168.1.10 with dotted-decimal subnet mask 255.255.255.0 is equivalent to 192.168.1.10/24. 

![ipv6_demo](ipv6.png)


