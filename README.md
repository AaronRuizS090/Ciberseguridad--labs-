# Ciberseguridad--labs-
Practicas personales 

# Práctica 01: Red local con 3 PCs y tabla MAC del switch

Práctica básica en Cisco Packet Tracer para entender cómo un switch aprende qué equipo está en cada puerto, y qué implicaciones tiene para la seguridad.

# Objetivo
Armar una red local con un switch y 3 PCs.
Verificar la conectividad entre equipos con ping.
Observar cómo el switch construye su tabla MAC y cómo la vuelve a aprender tras borrarla.
Relacionar lo observado con un ataque real (MAC flooding) y su defensa.

# Topología
PC-Ana ───┐
PC-Luis ──┼── SW-PRINCIPAL
PC-Sofia ─┘
<img width="1920" height="997" alt="Captura de pantalla 2026-12-08 184151" src="https://github.com/user-attachments/assets/54f6fe96-ae2b-4ab2-910b-10aba0ded829" />
<img width="1920" height="991" alt="image" src="https://github.com/user-attachments/assets/d6d6e2ba-89f7-4c1b-a3c6-59012f6e81e0" />


1 switch Cisco 2960
3 PCs conectados con cable Copper Straight-Through
Sin router: todo está en la misma red

# Configuración

# Nombre del switch (configurado por CLI):
enable
configure terminal
hostname SW-PRINCIPAL

# Direccionamiento (IP estática, sin gateway):
Equipo	IP	Máscara
PC-Ana	192.168.10.10	255.255.255.0
PC-Luis	192.168.10.11	255.255.255.0
PC-Sofia	192.168.10.12	255.255.255.0

# Resultados
1. Conectividad
Pings entre los tres equipos, todos con respuesta.

Pings
<img width="1920" height="1021" alt="Captura de pantalla 2026-12-08 184735" src="https://github.com/user-attachments/assets/026ee068-be6d-4eba-9317-27179507f0b2" />


2. Relación IP, MAC y puerto
Las MAC se obtuvieron con ipconfig /all en cada PC (interfaz FastEthernet0) y se verificaron contra show mac address-table en el switch.
Equipo	IP	MAC	Puerto del switch
PC-Ana	192.168.10.10	00D0.BC96.636D	Fa0/1
PC-Luis	192.168.10.11	0050.0F40.1962	Fa0/2
PC-Sofia	192.168.10.12	0002.1790.D735	Fa0/3

# Qué aprendi
La tabla "Mac" relaciona "Mac -> puerto" la tabla ARP de alguna pc relaciona IP-> MAC y con estas juntas permiten entregar paquetes a las demás pcs
El broadcast llega a todos los puertos pero solo responde si es la misma ip

# Herramientas
Cisco Packet Tracer
Comandos usados: ping, ipconfig /all, show mac address-table, clear mac address-table dynamic, hostname
Cisco Packet Tracer 9.0.0 (build 9.0.0.810)
