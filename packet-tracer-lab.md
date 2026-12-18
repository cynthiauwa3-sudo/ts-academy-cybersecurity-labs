# My Computer Networking Lab Journey in Cisco Packet Tracer


## Networking Protocols & Concepts I Covered
* **IP Address:** Identifies devices and networks logically so packets know where they are going.
* **MAC Address:** The physical address of a device's network interface, used on local networks to deliver frames to the right hardware.
* **ARP (Address Resolution Protocol):** Used when a device has an IP address and needs to know who owns it on the network—asking who has that IP address so the owner can reply with its MAC address.
* **DHCP (Dynamic Host Configuration Protocol):** Automatically assigns IP addresses and network settings to devices so you don't have to type them manually on every device.
* **TCP & UDP:Transport protocols for sending data—**TCP** is reliable and tracks delivery (for things like web browsing), while **UDP** is faster and connectionless (used for real-time traffic and lookups like DNS).
* **DNS (Domain Name System):** Translates human-readable domain names (like `cynthiatreasure.com`) into IP addresses so you don't have to memorize numbers.

---

## What I Did & What I Understood in the Lab

### 1. Hub Practical (`Hub0`)
In the first practical, I connected `PC0` (`192.168.1.2`), `PC1` (`192.168.1.3`), and `Laptop0` (`192.168.1.4`) to a Hub. What I really understood about a Hub is that it does not have the intelligence or algorithm to send a message only to a specific device. Even if you specify a target PC and ping it, the Hub still broadcasts that message to **every** PC connected to that network. As long as devices are connected to the Hub, it distributes a message meant for one PC to all of them—which is one of the big disadvantages of a Hub.


 <img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/0f7dafc3-cf57-4ff7-b95d-dc278e867d1e" />


### 2. Switch Practical (`Switch0`) & ARP
Next, I did the practical using a Switch and added `Printer0` (`192.168.1.5`). Switches are smart enough to work with **MAC addresses** instead of blindly flooding everything everywhere. A device has an IP address it wants to reach, and through **ARP** it asks who owns that IP address; the right PC responds with its MAC address, and then the packet goes to the right owner of that IP address instead of being sent to everyone who doesn't need it.

<img width="1920" height="1080" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/e924b86a-70c5-407e-98c5-7c36b13fad43" />


### 3. DNS Server Practical (`cynthiatreasure.com`)
Then I attached a Server (`Server0` at `192.168.1.10`) to the Switch to understand DNS and how human-readable domain names work. I configured the server, turned on the DNS server service, assigned a domain name (`cynthiatreasure.com`) and an IP address to the server, pinged the server from the systems on the network, and then opened the web browser on `PC0`, searched using the domain name, and everything worked.

<img width="1920" height="1080" alt="Screenshot (119)" src="https://github.com/user-attachments/assets/f72e4c4f-7d64-442e-884c-abfc30b84074" />
<img width="1920" height="1080" alt="Screenshot (120)" src="https://github.com/user-attachments/assets/43224497-7447-41de-877b-0db9e8764230" />


### 4. Router & Default Gateway Practical (`Router0`)
After that, I tested how two PCs or two different departments on separate networks—not on the same network—can communicate with each other. That was when I introduced a Router (`Router0`) connecting `Switch0` and `Switch1`. The Router acts as a **default gateway**: when a device needs to reach an IP outside its own network, it goes through the default gateway/router so the packet can travel from one network to another and reach the right destination.

<img width="1920" height="1080" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/2e269b97-890a-4cbc-b923-db9e6b3ddce4" />
<img width="1920" height="1080" alt="Screenshot (123)" src="https://github.com/user-attachments/assets/8db5fc56-4ab5-4794-b5f3-51b898d96ef8" />
<img width="1920" height="1080" alt="Screenshot (122)" src="https://github.com/user-attachments/assets/30972bd9-656c-4ed6-a9ee-bda7b2701989" />


Simulating all of this myself in Cisco Packet Tracer really made everything click!
