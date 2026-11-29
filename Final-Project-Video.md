# Overview

This page provides an overview of the AESD Final Project that I built.

# Video Outline

## Challenges

The most difficult challenges when implementing this project were:

- Ensure that the WiFi driver registers the wlan0 network interface before ifup attempts to bring it up. S40network was attempting to bring up wlan0 before the interface had been registered, even though the driver was loaded by S11modules beforehand. My solution was to use mdev with a rule that calls ifup on wlan0 only after the interface is registered.
- Configuring wlan0 to use DHCP allows the router to dynamically assign the device an IP address, making it difficult to know which address to use when connecting over SSH. Using a static IP address is less portable because routers and networks use different IP address ranges and allocation schemes. My solution was to use mDNS, allowing me to SSH into the device using its hostname rather than needing to know its IP address.

## Lessons Learned

- The fact that one init script runs before another does not necessarily mean that it will finish executing before the other starts.