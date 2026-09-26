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
<html>
<body>
<!--StartFragment--><div class="OutlineElement Ltr SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; clear: both; cursor: text; overflow: visible; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: pre-wrap; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW224346675 BCX0" paraid="772817024" paraeid="{ca0bba8e-1cb1-4808-9dc0-a11040ba9bed}{19}" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px 0px 10.6667px; padding: 0px; user-select: text; overflow-wrap: break-word; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: left; text-indent: 0px;"><span class="EOP Selected SCXW224346675 BCX0" data-ccp-props="{}" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; cursor: default; background-color: rgb(96, 96, 96) !important; border-color: rgb(96, 96, 96) !important; font-size: 12pt; line-height: 20.85px; font-family: Aptos, Aptos_EmbeddedFont, Aptos_MSFontService, sans-serif;"> </span></p></div><div class="OutlineElement Ltr SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; clear: both; cursor: text; overflow: visible; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: pre-wrap; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="TableContainer Ltr SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 2px 0px 2px -5px; padding: 0px; user-select: text; overflow: visible; position: relative; display: flex; justify-content: flex-start; direction: ltr;"><div id="{4386b57d-1223-4036-afed-ff398d2b59d2}{119}" class="WACAltTextDescribedBy SCXW224346675 BCX0" aria-hidden="true" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; position: absolute; visibility: hidden; z-index: -100;"></div>
Dispositivo | Interfaz | Dirección IP | Máscara de subred | Default gateway | Método de asignación
-- | -- | -- | -- | -- | --
R_SOHO | Fa0/0.35 | 172.17.0.1 | 255.255.252.0 | N/A | Estática
  | Fa0/0.80 | 172.17.4.1 | 255.255.252.0 | N/A | Estática
  | Fa0/0.40 | 172.17.8.1 | 255.255.255.0 | N/A | Estática
  | Fa0/0.99 | 172.17.9.1 | 255.255.255.0 | N/A | Estática
  | Serial0/0/0 | 201.250.1.1 | 255.255.255.252 | N/A | Estática
SW1_Intranet | VLAN 99 | 172.17.9.2 | 255.255.255.0 | 172.17.9.1 | Estática
WLC1 | Management | 172.17.9.5 | 255.255.255.0 | 172.17.9.1 | Estática
SW2_Intranet | VLAN 99 | 172.17.9.3 | 255.255.255.0 | 172.17.9.1 | Estática
LAP1 | Ethernet0 | 172.17.9.10 | 255.255.255.0 | 172.17.9.1 | DHCP
Printer0 | NIC | 172.17.8.2 | 255.255.255.0 | 172.17.8.1 | Estática
PC1 | NIC | Dhcp | 255.255.252.0 | 172.17.0.1 | DHCP vlan35
PC2 | NIC | Dhcp | 255.255.255.0 | 172.17.4.1 | DHCP vlan80
SW3_Intranet | VLAN 99 | 172.17.9.4 | 255.255.255.0 | 172.17.9.1 | Estática
DHCP Server | NIC | 172.17.8.3 | 255.255.255.0 | 172.17.8.1 | Estática
Printer 1 | NIC | 172.17.8.4 | 255.255.255.0 | 172.17.8.1 | Estática
PC3 | NIC | Dhcp | 255.255.252.0 | 172.17.0.1 | DHCP vlan35
PC4 | NIC | Dhcp | 255.255.255.0 | 172.17.4.1 | DHCP vlan80
Tablet | NIC | DHCP | /22 | 172.17.4.1 | DHCP vlan80
Smartphone0 | NIC | DHCP | /22 | 172.17.0.1 | DHCP vlan35
Laptop0 | NIC | DHCP | /24 | 172.17.8.1 | DHCP vlan40
ISP_BOG | Serial0/0/0 | 97.110.81.1 | 255.255.255.252 | NA | Estática
  | Serial0/0/1 | 97.110.81.5 | 255.255.255.252 | NA | Estática
  | Serial0/1/0 | 201.250.1.2 | 255.255.255.252 | NA | Estática
ISP_NET | Serial0/0/0 | 97.110.81.2 | 255.255.255.252 | NA | Estática
  | Serial0/0/1 | 97.110.81.9 | 255.255.255.252 | NA | Estática
ISP_TX | Serial0/0/0 | 97.110.81.6 | 255.255.255.252 | NA | Estática
  | Serial0/0/1 | 97.110.81.10 | 255.255.255.252 | NA | Estática
  | Serial0/1/0 | 203.0.114.17 | 255.255.255.252 | NA | Estática
R_servers | Fa0/0 | 203.0.114.1 | 255.255.255.240 | NA | Estática
  | Serial0/0/0 | 203.0.114.18 | 255.255.255.252 | NA | Estática
Web server | NIC | 203.0.114.2 | 255.255.255.240 | 203.0.114.1 | Estática
DNS Server | NIC | 203.0.114.3 | 255.255.255.240 | 203.0.114.1 | Estática
SW_DMZ | Gi0/1 | 203.0.114.4 | 255.255.255.240 | 203.0.114.1 | Estática

</div></div><div class="OutlineElement Ltr SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; clear: both; cursor: text; overflow: visible; position: relative; direction: ltr; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Segoe UI Web&quot;, Arial, Verdana, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: pre-wrap; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="Paragraph SCXW224346675 BCX0" paraid="537087458" paraeid="{dd77e624-2340-4ee7-a64c-7ec155c7672d}{162}" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px 0px 10.6667px; padding: 0px; user-select: text; overflow-wrap: break-word; font-weight: normal; font-style: normal; vertical-align: baseline; font-kerning: none; background-color: transparent; color: windowtext; text-align: left; text-indent: 0px;"><span data-contrast="auto" xml:lang="ES-CO" lang="ES-CO" class="TextRun SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; font-variant-ligatures: none !important; font-size: 12pt; line-height: 20.85px; font-family: Aptos, Aptos_EmbeddedFont, Aptos_MSFontService, sans-serif;"><span class="NormalTextRun SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text;">Aquí es básicamente completar con lo que dijo</span><span class="NormalTextRun SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text;"> </span><span class="NormalTextRun SpellingErrorV2Themed SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; background-position: 0px 100%; background-repeat: repeat-x; background-image: url(&quot;data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1IiBoZWlnaHQ9IjQiPjxnIGZpbGw9Im5vbmUiIGZpbGwtcnVsZT0iZXZlbm9kZCI+PHBhdGggc3Ryb2tlPSIjRTM3RDgxIiBkPSJNMCAzYzEuMjUgMCAxLjI1LTIgMi41LTJTMy43NSAzIDUgMyIvPjxwYXRoIGQ9Ik0wIDBoNXY0SDB6Ii8+PC9nPjwvc3ZnPg==&quot;); border-bottom: 1px solid transparent;">claude</span><span class="NormalTextRun SCXW224346675 BCX0" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text;"> – revisar porque hay cosas??</span></span><span class="EOP Selected SCXW224346675 BCX0" data-ccp-props="{}" style="-webkit-user-drag: none; -webkit-tap-highlight-color: transparent; margin: 0px; padding: 0px; user-select: text; cursor: default; background-color: rgb(96, 96, 96) !important; border-color: rgb(96, 96, 96) !important; font-size: 12pt; line-height: 20.85px; font-family: Aptos, Aptos_EmbeddedFont, Aptos_MSFontService, sans-serif;"> </span></p></div><!--EndFragment-->
</body>
</html>


---