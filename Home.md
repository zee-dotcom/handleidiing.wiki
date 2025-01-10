Stappen leren:
Op Router: 
enable
configure terminal
hostname CS-Router
Deze commando's doen het volgende:
•	enable: Geeft je toegang tot de configuratiemodus.
•	configure terminal: Brengt je naar de configuratiemodus.
•	hostname CS-Router: Zet de naam van de router naar "CS-Router".

interface gigabitEthernet 0/0
ip address 192.168.1.126 255.255.255.224
ipv6 address 2001:db8:acad:a::1/64
no shutdown
exit

Wat deze commando's doen:
•	interface gigabitEthernet 0/0: Selecteert de G0/0-interface.
•	ip address 192.168.1.126 255.255.255.224: Wijst het IPv4-adres en subnetmasker toe.
•	ipv6 address 2001:db8:acad:a::1/64: Wijst het IPv6-adres toe.
•	no shutdown: Zet de interface aan (standaard zijn interfaces uitgeschakeld).


interface gigabitEthernet 0/1
ip address 192.168.1.158 255.255.255.240
ipv6 address 2001:db8:acad:b::1/64
no shutdown
exit

Dit doet hetzelfde als voor de G0/0 interface, maar met de juiste adressen voor G0/1.

Op Switch: LAB 214-A Switch
enable
configure terminal
hostname LAB-Switch
interface vlan 1
ip address 192.168.1.157 255.255.255.240
ipv6 address 2001:db8:acad:b::ff/64
no shutdown
exit

•  hostname LAB-Switch: Verandert de naam van de switch naar "LAB-Switch".
•  interface vlan 1: Selecteert de VLAN 1 interface van de switch.
•  ip address 192.168.1.157 255.255.255.240: Stelt het IPv4-adres in voor de VLAN 1 interface.
•  ipv6 address 2001:db8:acad:b::ff/64: Stelt het IPv6-adres in voor de VLAN 1 interface.
•  no shutdown: Zet de interface aan, zodat deze actief wordt.


Stap 2: 
PC1 Configureren:
1.	Selecteer PC1 en open de configuratiepagina.
2.	Ga naar het IPv4-tabblad en stel het IPv4-adres in:
o	IP Address: 2001:db8:acad:a::ff/64 (IPv6 adres)
o	Subnet Mask: 255.255.255.0 (standaard subnetmasker)
3.	Ga naar het IPv6-tabblad en stel het IPv6-adres in:
o	IPv6 Address: 2001:db8:acad:a::ff/64
o	Default Gateway: Gebruik het link-local adres van de router als de default gateway:
	Het link-local adres van de router op G0/0 interface is fe80::1 (zoals in je eerdere configuratie).
PC2 Configureren:
1.	Selecteer PC2 en open de configuratiepagina.
2.	Ga naar het IPv4-tabblad en stel het IPv4-adres in:
o	IP Address: 2001:db8:acad:a::15/64 (IPv6 adres)
o	Subnet Mask: 255.255.255.0
3.	Ga naar het IPv6-tabblad en stel het IPv6-adres in:
o	IPv6 Address: 2001:db8:acad:a::15/64
o	Default Gateway: fe80::1
PC3 Configureren:
1.	Selecteer PC3 en open de configuratiepagina.
2.	Ga naar het IPv4-tabblad en stel het IPv4-adres in:
o	IP Address: 2001:db8:acad:b::ff/64 (IPv6 adres)
o	Subnet Mask: 255.255.255.0
3.	Ga naar het IPv6-tabblad en stel het IPv6-adres in:
o	IPv6 Address: 2001:db8:acad:b::ff/64
o	Default Gateway: fe80::1

Server Configureren:
De server moet ook de juiste IPv4- en IPv6-adressen krijgen. Hiervoor gebruik je de waarden uit de adressingtabel.
1.	Selecteer de Server en open de configuratiepagina.
2.	Ga naar het IPv4-tabblad en stel het IPv4-adres in:
o	IPv4 Address: 2001:db8:acad:b::15/64
o	Subnet Mask: 255.255.255.0
3.	Ga naar het IPv6-tabblad en stel het IPv6-adres in:
o	IPv6 Address: 2001:db8:acad:b::15/64

Default Gateway configureren voor IPv6
De default gateway voor IPv6 moet worden ingesteld op het link-local IPv6-adres van de router, dat is b voor zowel de PC's als de server.
Voor elke host (PC1, PC2, PC3, en de server):
•	IPv6 Default Gateway: fe80::1 (link-local IPv6-adres van de router).

Aanvullende stappen in Packet Tracer:
Na het instellen van de IP-adressen, kun je ook proberen de verbindingen te testen met ping:
1.	Open de command prompt op de PC's en de server.
2.	Ping de router of andere apparaten om te controleren of alles goed is geconfigureerd.
Bijvoorbeeld, om te pingen vanaf PC1 naar de router:
ping 192.168.1.126   # IPv4
ping fe80::1         # IPv6

•	Stap3: Configureer de CS Department Router
Configureer de hostname: De hostname zorgt ervoor dat de router een herkenbare naam heeft in je netwerk. Dit helpt bij het identificeren van de router in de configuratie en tijdens beheer.

CS-Router# configure terminal
CS-Router(config)# hostname CS-Department

Beveilig de router met een versleuteld privileged exec password:
CS-Department(config)# enable secret Cisco123!

Het wachtwoord is versleuteld (gebruikt de enable secret in plaats van enable password)

Beveilig alle toegangslijnen (console, vty, etc.
CS-Department(config)# line console 0
CS-Department(config-line)# password cisco123
CS-Department(config-line)# login
CS-Department(config-line)# exit

Voor de vty lijnen (voor afstandsbeheer zoals SSH):
bash

CS-Department(config)# line vty 0 4
CS-Department(config-line)# password cisco123
CS-Department(config-line)# login
CS-Department(config-line)# exit

Schakel SSH in op de router:
CS-Department(config)# ip domain-name [Zeinab]
CS-Department(config)# crypto key generate rsa general-keys modulus 1024
•	Maak een gebruiker aan voor SSH-toegang:
CS-Department(config)# username netadmin secret Cisco_CCNA7

Verbind SSH met de vty-lijnen: Stel de router in om alleen SSH-verbindingen te accepteren op de vty-lijnen (de lijnen voor in-band management, zoals SSH of Telnet).

CS-Department(config)# line vty 0 4
CS-Department(config-line)# transport input ssh
CS-Department(config-line)# login local

Configureer de GigabitEthernet0/0 Interface:
De G0/0-interface heeft een IPv4 adres van 192.168.1.126/30 (zoals berekend in stap 1), en een IPv6 link-local adres van fe80::1.
1.	Schakel de interface in (als deze nog niet is ingeschakeld):
CS-Department(config)# interface gigabitethernet 0/0
CS-Department(config-if)# ip address 192.168.1.126 255.255.255.252
CS-Department(config-if)# ipv6 address 2001:db8:acad:a::1/64
CS-Department(config-if)# ipv6 address fe80::1 link-local
CS-Department(config-if)# no shutdown


Configureer de GigabitEthernet0/1 Interface:
De G0/1-interface heeft een IPv4 adres van 192.168.1.158/30 (zoals berekend in stap 1), en een IPv6 link-local adres van fe80::1.
1.	Schakel de interface in (als deze nog niet is ingeschakeld):
CS-Department(config)# interface gigabitethernet 0/1
CS-Department(config-if)# ip address 192.168.1.158 255.255.255.252
CS-Department(config-if)# ipv6 address 2001:db8:acad:b::1/64
CS-Department(config-if)# ipv6 address fe80::1 link-local
CS-Department(config-if)# no shutdown

Testen van de configuratie
Verifieer je configuratie met de volgende commando's:
show running-config   # Toont de lopende configuratie van de router
show ip interface brief   # Toont een overzicht van de interfaces
show ipv6 interface brief   # Toont een overzicht van de IPv6 interfaces


Stap 4: 
Configureer VLAN 1 als de SVI
Ga naar de interfaceconfiguratie voor VLAN 1:

LAB-214-A(config)# interface vlan 1

Stel het IPv4-adres in: Gebruik het IPv4-adres dat je eerder hebt berekend in Stap 1. Stel bijvoorbeeld in dat het adres 192.168.1.157/255.255.255.240 is (dit moet het IPv4-adres zijn voor de switch op basis van je adressering). Dit adres kan variëren afhankelijk van jouw netwerkconfiguratie, dus vervang het door het juiste adres voor jouw situatie.
Commando om het IPv4-adres in te stellen:

LAB-214-A(config-if)# ip address 192.168.1.157 255.255.255.240
LAB-214-A(config-if)# no shutdown
LAB-214-A(config-if)# exit

Configureer Telnet-toegang
Ga naar de lijnconfiguratie voor de vty-lijnen (lijn 0 tot 4):

LAB-214-A(config)# line vty 0 4
LAB-214-A(config-line)# password cisco123
LAB-214-A(config-line)# login
LAB-214-A(config-line)# exit
Controleer de configuratie
Na het configureren van de switch kun je de instellingen controleren om te verifiëren of alles correct is ingesteld.
1.	Bekijk de interfaceconfiguratie:
LAB-214-A# show ip interface brief
LAB-214-A# show line
