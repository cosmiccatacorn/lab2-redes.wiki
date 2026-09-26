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
| Descripción | Nro de hosts | Dirección de Red/CIDR | Primera dirección usable de host | Broadcast IP |
| :--- | :---: | :--- | :--- | :--- |
| **Subred Servidores** | 10 | 203.0.114.0/28 | 203.0.114.1 | 203.0.114.15 |
| **Subred 1 Internet** | 2 | 97.110.81.0/30 | 97.110.81.1 | 97.110.81.3 |
| **Subred 2 Internet** | 2 | 97.110.81.4/30 | 97.110.81.5 | 97.110.81.7 |
| **Subred 3 Internet** | 2 | 97.110.81.8/30 | 97.110.81.9 | 97.110.81.11 |
| **VLAN 40** | 254 | 172.17.8.0/24 | 172.17.8.1 | 172.17.8.255 |
| **VLAN 99** | 254 | 172.17.9.0/24 | 172.17.9.1 | 172.17.9.255 |
| **VLAN 35** | 1022 | 172.17.0.0/22 | 172.17.0.1 | 172.17.3.255 |
| **VLAN 80** | 1022 | 172.17.4.0/22 | 172.17.4.1 | 172.17.7.255 |
| **Enlace SOHO-ISP** | 2 | 201.250.1.0/30 | 201.250.1.1 | 201.250.1.3 |
| **Enlace Servers - ISP** | 2 | 203.0.114.16/30 | 203.0.114.17 | 203.0.114.19 |

## 3. Tabla de Direccionamiento de Nodos (Dispositivos)
| Dispositivo | Interfaz | Dirección IP | Máscara de subred | Default gateway | Método de asignación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R_SOHO** | Fa0/0.35 | 172.17.0.1 | 255.255.252.0 | N/A | Estática |
| **R_SOHO** | Fa0/0.80 | 172.17.4.1 | 255.255.252.0 | N/A | Estática |
| **R_SOHO** | Fa0/0.40 | 172.17.8.1 | 255.255.255.0 | N/A | Estática |
| **R_SOHO** | Fa0/0.99 | 172.17.9.1 | 255.255.255.0 | N/A | Estática |
| **R_SOHO** | Serial0/0/0 | 201.250.1.1 | 255.255.255.252 | N/A | Estática |
| **SW1_Intranet** | VLAN 99 | 172.17.9.2 | 255.255.255.0 | 172.17.9.1 | Estática |
| **WLC1** | Management | 172.17.9.5 | 255.255.255.0 | 172.17.9.1 | Estática |
| **SW2_Intranet** | VLAN 99 | 172.17.9.3 | 255.255.255.0 | 172.17.9.1 | Estática |
| **LAP1** | Ethernet0 | 172.17.9.10 | 255.255.255.0 | 172.17.9.1 | DHCP |
| **Printer0** | NIC | 172.17.8.2 | 255.255.255.0 | 172.17.8.1 | Estática |
| **PC1** | NIC | DHCP | 255.255.252.0 | 172.17.0.1 | DHCP vlan35 |
| **PC2** | NIC | DHCP | 255.255.255.0 | 172.17.4.1 | DHCP vlan80 |
| **SW3_Intranet** | VLAN 99 | 172.17.9.4 | 255.255.255.0 | 172.17.9.1 | Estática |
| **DHCP Server** | NIC | 172.17.8.3 | 255.255.255.0 | 172.17.8.1 | Estática |
| **Printer 1** | NIC | 172.17.8.4 | 255.255.255.0 | 172.17.8.1 | Estática |
| **PC3** | NIC | DHCP | 255.255.252.0 | 172.17.0.1 | DHCP vlan35 |
| **PC4** | NIC | DHCP | 255.255.255.0 | 172.17.4.1 | DHCP vlan80 |
| **Tablet** | NIC | DHCP | /22 | 172.17.4.1 | DHCP vlan80 |
| **Smartphone0** | NIC | DHCP | /22 | 172.17.0.1 | DHCP vlan35 |
| **Laptop0** | NIC | DHCP | /24 | 172.17.8.1 | DHCP vlan40 |
| **ISP_BOG** | Serial0/0/0 | 97.110.81.1 | 255.255.255.252 | NA | Estática |
| **ISP_BOG** | Serial0/0/1 | 97.110.81.5 | 255.255.255.252 | NA | Estática |
| **ISP_BOG** | Serial0/1/0 | 201.250.1.2 | 255.255.255.252 | NA | Estática |
| **ISP_NET** | Serial0/0/0 | 97.110.81.2 | 255.255.255.252 | NA | Estática |
| **ISP_NET** | Serial0/0/1 | 97.110.81.9 | 255.255.255.252 | NA | Estática |
| **ISP_TX** | Serial0/0/0 | 97.110.81.6 | 255.255.255.252 | NA | Estática |
| **ISP_TX** | Serial0/0/1 | 97.110.81.10 | 255.255.255.252 | NA | Estática |
| **ISP_TX** | Serial0/1/0 | 203.0.114.17 | 255.255.255.252 | NA | Estática |
| **R_servers** | Fa0/0 | 203.0.114.1 | 255.255.255.240 | NA | Estática |
| **R_servers** | Serial0/0/0 | 203.0.114.18 | 255.255.255.252 | NA | Estática |
| **Web server** | NIC | 203.0.114.2 | 255.255.255.240 | 203.0.114.1 | Estática |
| **DNS Server** | NIC | 203.0.114.3 | 255.255.255.240 | 203.0.114.1 | Estática |
| **SW_DMZ** | Gi0/1 | 203.0.114.4 | 255.255.255.240 | 203.0.114.1 | Estática |