## 5. Retos Presentados y Soluciones

A continuación, se detallan las dificultades técnicas encontradas durante la práctica, enfocadas en la configuración de la Capa 2 y Capa 3, así como el procedimiento paso a paso para su resolución.

### Reto 1: Falla en la asignación dinámica de DHCP y conectividad entre VLANs
* **Dificultad técnica:** Los dispositivos finales no obtenían direccionamiento IP dinámico y carecían de comunicación inter-VLAN.
* **Causa:** El servidor DHCP ubicado en la IP estática 172.17.8.3 (VLAN 40) no podía recibir las peticiones de descubrimiento (Broadcast) provenientes de otras VLANs porque los routers bloquean este tráfico por defecto. Además, se identificó que la interfaz física del switch que conectaba con el servidor DHCP presentaba una configuración de acceso errónea.
* **Solución:** Se corrigió la conectividad inter-VLAN configurando el comando **ip helper-address 172.17.8.3** en las subinterfaces correspondientes del enrutador R_SOHO. Esto permitió transformar el Broadcast en tráfico Unicast dirigido al servidor. Finalmente, se arregló el puerto de acceso del switch, garantizando la entrega exitosa de las asignaciones de IP a toda la red.

### Reto 2: Aislamiento de la VLAN 99 Nativa (Fallo de Telnet y DHCP en el Access Point)
* **Dificultad técnica:** Resultaba imposible realizar pings o establecer sesiones de Telnet hacia las IP de administración de los switches en la VLAN 99. Como daño colateral, el Access Point (LAP1) tampoco lograba obtener direccionamiento IP, dejando inoperante la red inalámbrica.
* **Causa:** Se generó un conflicto en el procesamiento del tráfico sin etiqueta (nativo). La interfaz física principal FastEthernet0/0 del enrutador R_SOHO contaba con la dirección IP 203.0.114.18. Al tener una IP asignada, la interfaz física interceptaba y destruía automáticamente todos los paquetes nativos de la VLAN 99, impidiendo que llegaran a la subinterfaz Fa0/0.99.
* **Solución:** Se ingresó a la interfaz física FastEthernet0/0 y se ejecutó el comando **no ip address** para eliminar dicha dirección. Al remover la IP intrusa, la subinterfaz recuperó el control del tráfico nativo, restaurando de inmediato el acceso Telnet a los switches y la asignación DHCP para el Access Point.

### Reto 3: Incomunicación con la red pública de Servidores e Internet
* **Dificultad técnica:** No existía conectividad desde la red SOHO hacia el área de la DMZ. Al ejecutar pings hacia la IP del DNS Server (203.0.114.3) o del Web Server (203.0.114.2), los paquetes fallaban sistemáticamente.
* **Causa:** Los enrutadores de la topología no contaban con información sobre cómo alcanzar las redes remotas, lo que impedía que los paquetes cruzaran los enlaces WAN hacia los destinos públicos.
* **Solución:** Se implementó el protocolo de enrutamiento dinámico EIGRP en todos los enrutadores. Se declararon y publicaron las redes correspondientes, lo que permitió establecer adyacencias de enrutamiento y habilitó la conexión exitosa y bidireccional entre las direcciones privadas y públicas.

### Reto 4: Conflicto de IP duplicada y bloqueo hacia la puerta de enlace (VLAN 35)
* **Dificultad técnica:** Los intentos de hacer ping o conectarse por Telnet al enrutador utilizando la puerta de enlace de la VLAN 35 (172.17.0.1) fallaban, impidiendo la administración del equipo de frontera desde esa red.
* **Causa:** Durante la auditoría, se detectó que uno de los switches de distribución tenía asignada exactamente esa misma dirección IP (172.17.0.1) en una interfaz virtual configurada por error. Este conflicto de IP duplicada provocaba que el switch interceptara la petición del usuario antes de que pudiera alcanzar el enrutador real.
* **Solución:** Se identificó la interfaz virtual problemática en el switch y se procedió a eliminar esa dirección IP. Al remover la configuración conflictiva, los paquetes fluyeron correctamente hacia la subinterfaz del R_SOHO, restaurando el acceso remoto por Telnet.