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
<img width="4335" height="2990" alt="12694" src="https://github.com/user-attachments/assets/28a2c983-733d-425d-8632-db5e5d9a2ab7" />
<img width="1919" height="946" alt="Capture" src="https://github.com/user-attachments/assets/f7e2f4f0-2ee0-4702-b8bb-7e4464f8cc76" />
<img width="1045" height="1404" alt="WhatsApp Image 2026-08-17 at 8 17 44 PM (1)" src="https://github.com/user-attachments/assets/bf00ce64-b19e-47e3-822e-be07612bd6fa" />
<img width="1112" height="1509" alt="WhatsApp Image 2026-08-17 at 8 17 44 PM" src="https://github.com/user-attachments/assets/77806fb4-5907-40ac-b466-55f67e55e00f" />
<img width="871" height="1391" alt="WhatsApp Image 2026-08-17 at 8 17 43 PM" src="https://github.com/user-attachments/assets/8e5273ab-043d-4a81-b0b2-8b607c6048f6" />

---