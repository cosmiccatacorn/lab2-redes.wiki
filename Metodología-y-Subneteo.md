# Metodología y Diseño de Red (Subneteo)

## 1. Metodología 
Para el desarrollo de este laboratorio, el equipo implementó la siguiente metodología de trabajo:
1. **Análisis de Requerimientos:** Se estudió la topología base del Laboratorio No. 2, identificando las subredes necesarias para la red SOHO (VLANs 35, 80, 40 y 99)y los requerimientos de hosts por cada segmento.
2. **Diseño de Direccionamiento (Subneteo):** A partir del espacio de direcciones base asignado al equipo (172.16.1.0/16), se realizaron los cálculos de prefijos y máscaras de subred para garantizar el direccionamiento eficiente de los dispositivos terminales e intermedios.
3. **Construcción y Montaje:** Se configuraron los dispositivos en Cisco Packet Tracer, aplicando direccionamiento estático y dinámico, encapsulación 802.1Q en subinterfaces, protocolos de enrutamiento y traducción de direcciones (NAT)
4. **Verificación y Pruebas:** Se validó la conectividad mediante comandos de red (ping, ipconfig, show ip route, show vlan brief, etc.)asegurando el flujo hacia los servidores y la salida a internet.

## 2. Esquema de Direccionamiento IPv4 (Subneteo)
Tomando como base el bloque de red **172.16.1.0/16** correspondiente al Equipo 1, se calcularon las subredes para acomodar los requerimientos de la topología:
* **VLAN 35 (Guest):** 1022 hosts requeridos  Máscara /22 (255.255.252.0).
* **VLAN 80 (Internal):** 1022 hosts requeridos Máscara /22 (255.255.252.0).
* **VLAN 40 (Server, Printer, TI Staff):** 254 hosts requeridos Máscara /24 (255.255.255.0).
* **VLAN 99 (Native):** Segmento de control y gestión Máscara /24 (255.255.255.0).

### Tabla de Subneteo
<img width="610" height="406" alt="ads" src="https://github.com/user-attachments/assets/69befcc5-d7d7-40a8-8ac5-f9e014ee4383" />

## 3. Tabla de Direccionamiento de Nodos (Dispositivos)
<img width="706" height="805" alt="1" src="https://github.com/user-attachments/assets/5afa6478-eda3-4734-9288-504a6eb12a04" />
<img width="688" height="805" alt="image" src="https://github.com/user-attachments/assets/42f98e59-0002-4f9b-8250-d64650d1c069" />


---