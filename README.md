 My Home Lab Journey
> *Documenting my networking learning journey — one cable at a time!*

---

##  About This Repository
Welcome! I'm starting my journey into networking, cybersecurity and DevOps This repo records my home lab experiments — including what worked, what didn't, and everything I learned along the way. 

---

##  Lab 1 — Basic Connectivity: Router ↔️ Switch ↔️ Laptop

###  Goal
Build a simple network where all three devices can communicate with each other.

Devices :  Router         Switch       Laptop
Ip address: 192.168.100.1 192.168.100.2  192.168.100.10
subnet mask: 255.255.255.0 255.255.255.0 255.255.255.0

Router configuration:
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
ip address 192.168.100.1 255.255.255.0
no shutdown
exit
write memory

Switch configuration :
enable
configure terminal
hostname switch1
ip default-gateway 192.168.100.1
interface Vlan1
ip address 192.168.100.2 255.255.255.0
no shutdown
exit
write memory

ping 192.168.100.1
Reply from 192.168.100.1: bytes=32 time<1ms TTL=255
Success rate: 100% 

ping 192.168.100.2
Reply from 192.168.100.2: bytes=32 time<1ms TTL=255
Success rate: 75-100% 

##  What I Learned

-  **Check your ports carefully!** — I initially plugged my cable into the **AUX port** instead of **GE 0/0**. They look similar but do completely different jobs!
-  -  **Even when you enter the `no shutdown` command, the interface still won't come up if:**
  • Nothing is plugged into the port
  • The cable is faulty
  • You're using the WRONG port (like AUX instead of Ethernet!)
  • The device on the other end is turned off
-  **`no shutdown`** tells the router port to turn ON — but the light only comes on when a working cable connects to another powered device
-  **First ping timeout is normal** — the first packet sometimes drops while ARP learns the device's MAC address
-  **`write memory`** saves your configuration permanently — don't forget to run it before you power off!
   *Troubleshooting is part of learning** — it's okay if things don't work on the first try

-  **Fixed! Changed from APIPA to static IP**
  • Previously: 169.254.189.17 (APIPA — couldn't reach network)
  • Changed to: 192.168.100.10 (Static IP — now connected!)
---

