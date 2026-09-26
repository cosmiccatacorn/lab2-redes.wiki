```markdown
# 3. Configuración y Verificación por Puntos (Procedimiento)

En esta sección se documenta el proceso de configuración y las respectivas evidencias de verificación para cada uno de los puntos exigidos en la guía del laboratorio.

---

## Punto 5 y 7: Asignación de IPs y Creación de VLANs
* **Descripción:** Verificación de la correcta asignación de direcciones IP estáticas y dinámicas en los dispositivos terminales e intermedios, así como la correcta creación de las VLANs (35, 80, 40 y 99).
* **Comandos utilizados:** 
  * En terminales (PC/Móviles): ipconfig /all
  * En Switches: show vlan brief
  * En Routers: show ip interface brief

### Evidencias:
* (Inserta aquí la captura del ipconfig /all)
* (Inserta aquí la captura del show vlan brief)
* (Inserta aquí la captura del show ip interface brief en R_SOHO)

---

## Punto 8 y 9: Pruebas de Conectividad y Resolución de Problemas (NAT / Enrutamiento)
* **Descripción:** Validación de conectividad entre hosts de la misma VLAN, verificación de la puerta de enlace predeterminada y aislamiento entre VLANs distintas. Asimismo, se documenta la solución aplicada al problema de NAT global en r_soho y las rutas estáticas de retorno en ISP_BOG.
* **Comandos utilizados:** ping IP_destino, show ip route

### Evidencias:
* (Inserta aquí la captura del ping exitoso en la misma VLAN)
* (Inserta aquí la captura de la prueba hacia la puerta de enlace)
* (Inserta aquí la captura del aislamiento entre VLANs distintas)
* (Inserta aquí la captura aplicando la regla NAT global y las rutas de retorno corregidas)

---

## Punto 10: Verificación del Protocolo STP
* **Descripción:** Comprobación del estado del protocolo Spanning Tree en la red de conmutación e identificación del dispositivo asignado como puente raíz (Root Bridge).
* **Comando utilizado:** show spanning-tree

### Evidencias:
* (Inserta aquí la captura del comando show spanning-tree en los switches)

---

## Punto 11: Pruebas de Acceso Remoto (Telnet)
* **Descripción:** Validación de la administración remota mediante Telnet desde un PC hacia los diferentes switches de la topología y el router de borde R_SOHO.
* **Comando utilizado:** telnet IP_del_dispositivo

### Evidencias:
* (Inserta aquí la captura de la sesión de Telnet pidiendo credenciales y conectándose con éxito)

---

## Punto 12 y 13: Enrutamiento, Servidor Web (HTTP) y Resolución DNS
* **Descripción:** Configuración del protocolo de enrutamiento y validación del acceso integral de los usuarios de la red SOHO hacia la página web personalizada alojada en el servidor de la DMZ, utilizando el puerto 80 y un dominio estructurado con las iniciales de los integrantes (ej. cafc.net).
* **Comandos utilizados:** nslookup dominio, pruebas de navegación HTTP.

### Evidencias:
* (Inserta aquí la captura del comando nslookup resolviendo el dominio)
* (Inserta aquí la captura del navegador web cargando la página personalizada desde una PC de la red SOHO)

```