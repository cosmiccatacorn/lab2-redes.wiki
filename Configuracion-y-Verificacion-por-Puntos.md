# 3. Configuración y Verificación por Puntos (Procedimiento)

En esta sección se documenta el proceso de configuración y las respectivas evidencias de verificación para cada uno de los puntos exigidos en la guía del laboratorio.

---

## Asignación de IPs y Creación de VLANs
* **Descripción:** Verificación de la correcta asignación de direcciones IP estáticas y dinámicas en los dispositivos terminales e intermedios, así como la correcta creación de las VLANs (35, 80, 40 y 99).
* **Comandos utilizados:** 
  * En terminales (PC/Móviles): ipconfig /all
  * En Switches: show vlan brief
  * En Routers: show ip interface brief

### Evidencias:
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/289892b7-a62c-4998-bedf-8ba227c25b0f" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/cab36e23-bb3f-46ef-86db-ebc42a6a7f14" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/5a13ad04-7ffe-4c20-9087-35f98172be2e" />

---

## Pruebas de Conectividad y Resolución de Problemas (NAT / Enrutamiento)
* **Descripción:** Validación de conectividad entre hosts de la misma VLAN, verificación de la puerta de enlace predeterminada y aislamiento entre VLANs distintas. Asimismo, se documenta la solución aplicada al problema de NAT global en r_soho y las rutas estáticas de retorno en ISP_BOG.
* **Comandos utilizados:** ping IP_destino, show ip route

### Evidencias:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2e9f0d41-c8c8-44a3-8de2-c6d1a4079994" />
<img width="722" height="652" alt="image" src="https://github.com/user-attachments/assets/8cd14a6c-176b-4e0a-88d3-f1f2cf31debe" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bec787a1-9f7e-4c22-90b7-3f95fce69f4c" />
<img width="677" height="662" alt="image" src="https://github.com/user-attachments/assets/95222509-c476-4156-9937-bd73f11246ee" />
<img width="722" height="906" alt="image" src="https://github.com/user-attachments/assets/9e139c08-37f2-48fa-95a2-e0cb0ab0b633" />
<img width="722" height="646" alt="image" src="https://github.com/user-attachments/assets/f04f26a1-5ab4-4229-8ad7-2ce14c7cb5d0" />

---

## Verificación del Protocolo STP
* **Descripción:** Comprobación del estado del protocolo Spanning Tree en la red de conmutación e identificación del dispositivo asignado como puente raíz (Root Bridge).
* **Comando utilizado:** show spanning-tree

### Evidencias:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/973b9ee4-db16-498a-a851-91ed933ab65d" />

---

## Pruebas de Acceso Remoto (Telnet)
* **Descripción:** Validación de la administración remota mediante Telnet desde un PC hacia los diferentes switches de la topología y el router de borde R_SOHO.
* **Comando utilizado:** telnet IP_del_dispositivo

### Evidencias:
<img width="722" height="722" alt="image" src="https://github.com/user-attachments/assets/696b78eb-5ecc-4beb-8338-2a143ba0f140" />

---

## Enrutamiento, Servidor Web (HTTP) y Resolución DNS
* **Descripción:** Configuración del protocolo de enrutamiento y validación del acceso integral de los usuarios de la red SOHO hacia la página web personalizada alojada en el servidor de la DMZ, utilizando el puerto 80 y un dominio estructurado con las iniciales de los integrantes (ej. cafc.net).
* **Comandos utilizados:** nslookup dominio, pruebas de navegación HTTP.

### Evidencias:
<img width="722" height="722" alt="image" src="https://github.com/user-attachments/assets/d3936c7f-23b6-4f2e-94a5-d760f93dadf0" />
<img width="722" height="722" alt="image" src="https://github.com/user-attachments/assets/a82ef15c-c290-4ae6-8bc5-a0d96dc1fa8f" />