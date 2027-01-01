# Práctica 02: Dos redes conectadas con un router

# Práctica en Cisco Packet Tracer para entender cómo un router conecta dos redes distintas, qué es el gateway y cómo se interpreta el TTL.

# Objetivo
Conectar dos redes (192.168.10.0/24 y 192.168.20.0/24) con un router.
Configurar las interfaces del router y el gateway de cada PC.
Verificar la comunicación entre redes con ping y tracert.
Interpretar el TTL para saber qué tipo de equipo respondió y cuántos routers cruzó el paquete.

# Topología
<img width="1920" height="1020" alt="Captura de pantalla 2026-12-29 185338" src="https://github.com/user-attachments/assets/21e459d2-e03c-41af-b01f-fc7bf991c79f" />

1 router Cisco 2911 (R1)
2 switches Cisco 2960 (SW-A y SW-B)
4 PCs, cables Copper Straight-Through
Los switches solo se conectan al router, no entre ellos

# Plan de direcciones
Equipo	Red	IP	Máscara	Gateway
PC-A1	A	192.168.10.10	255.255.255.0	192.168.10.1
PC-A2	A	192.168.10.11	255.255.255.0	192.168.10.1
PC-B1	B	192.168.20.10	255.255.255.0	192.168.20.1
PC-B2	B	192.168.20.11	255.255.255.0	192.168.20.1
R1 Gi0/0	A	192.168.10.1	255.255.255.0	
R1 Gi0/1	B	192.168.20.1	255.255.255.0

# Configuración del router
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
description LAN-A
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description LAN-B
ip address 192.168.20.1 255.255.255.0
no shutdown
end
write memory

# Resultados
Estado de las interfaces
<img width="1920" height="1021" alt="Captura de pantalla 2026-12-29 185541" src="https://github.com/user-attachments/assets/7409aebb-378f-4326-9229-8ec018c94596" />

# Tabla de rutas
<img width="1920" height="1020" alt="Captura de pantalla 2026-12-29 185707" src="https://github.com/user-attachments/assets/bd4db9ea-b626-4508-8759-b01c3580d56c" />

# Pruebas de conectividad desde PC-A1
<img width="1920" height="1021" alt="Captura de pantalla 2026-12-29 185243" src="https://github.com/user-attachments/assets/2a7002a6-0d64-4edc-9dce-d84be786d91a" />
<img width="1920" height="1021" alt="Captura de pantalla 2026-12-29 185250" src="https://github.com/user-attachments/assets/73d36dc6-fbde-4e8d-acfe-315b99ed0388" />

# Traza de ruta
<img width="1667" height="153" alt="image" src="https://github.com/user-attachments/assets/d564f7f0-355c-4ab2-9b91-38fc0ce19242" />
Pings y tracert

Herramientas
Cisco Packet Tracer
Comandos usados: ping, tracert, show ip interface brief, show ip route, hostname, write memory
 Cisco Packet Tracer 9.0.0 (build 9.0.0.810)
