## 4. Resultados y Análisis de Tráfico (Flujo bidireccional)

Para evaluar el flujo bidireccional de la red detallada en la topología SOHO, se analizan dos escenarios críticos utilizando el modo simulación de Packet Tracer con los filtros ICMP, DNS y HTTP.

### Escenario 1: Tráfico interno (Ping y Telnet Inter-VLAN)
El primer análisis evalúa el tráfico de administración local, por ejemplo, cuando un dispositivo como PC1 en la VLAN 35 (Guest) con red 172.17.0.0/22 intenta comunicarse mediante ICMP (Ping) hacia la VLAN 99 (Administración) en la IP 172.17.9.0/24.

* **Petición ICMP (Ida):** El PC verifica que la IP de destino está en otra red y envía el paquete a su Default Gateway configurado por DHCP (172.17.0.1). El paquete llega al switch de acceso y sube por el enlace troncal (marcado con etiqueta 802.1Q ID 35) hasta el router R_SOHO.
* **Procesamiento y Enrutamiento:** El router recibe el paquete en su subinterfaz Fa0/0.35, revisa su tabla de enrutamiento y determina que el destino está conectado en la subinterfaz Fa0/0.99. Como la VLAN 99 está configurada como nativa, el router quita la etiqueta y envía el paquete untagged por la interfaz física hacia los switches de distribución. Durante las pruebas, se evidenció que la interfaz física principal Fa0/0 tenía erróneamente configurada la IP pública 203.0.114.18, lo cual provocaba que el router interceptara este tráfico sin etiqueta e impidiera que llegara a la VLAN 99. Al remover esta IP, el flujo se normalizó.
* **Respuesta ICMP (Regreso):** El switch destino (ejemplo, SW3) recibe el ICMP Echo Request. Para enviar el Echo Reply de regreso a la red 172.17.0.0, el switch requiere obligatoriamente tener configurado su comando **ip default-gateway 172.17.9.1**. Sin este comando, el switch descarta el paquete (generando un error de Tiempo de espera agotado). Con el enrutamiento correcto, el paquete vuelve a R_SOHO, se etiqueta para la VLAN 35 y se entrega a PC1.

### Escenario 2: Tráfico Externo (Acceso al Servidor Web en la DMZ)
El segundo análisis evalúa a un usuario de la SOHO (VLAN 80) intentando acceder a la página web alojada en el Web_Server de la red de Servidores con direccionamiento 203.0.114.0/28.

* **Resolución DNS:** Antes de solicitar la página web, el PC debe resolver el nombre de dominio enviando una consulta DNS hacia el DNS_Server configurado estáticamente en la IP 203.0.114.3. Este paquete UDP llega al router R_SOHO.
* **Traducción y Envío:** Al intentar salir por la interfaz WAN (Enlace SOHO-ISP), el router R_SOHO ejecuta el proceso NAT para traducir la IP de origen privada de la VLAN 80 hacia la IP pública de la interfaz Serial0/0/0 (201.250.1.1). El paquete viaja mediante el protocolo de enrutamiento EIGRP saltando por ISP_BOG, ISP_NET o ISP_TX hasta alcanzar el router R_Servers y finalmente la DMZ.
* **Flujo HTTP (TCP):** Una vez resuelta la dirección, el PC inicia el saludo de tres vías (Three-way handshake) de TCP para establecer comunicación HTTP por el puerto 80 hacia la IP 203.0.114.2 del servidor web. El tráfico de ida es traducido por NAT, y el tráfico de respuesta del Web_Server hacia la red pública es destraducido (NAT Translation Table) al entrar nuevamente a R_SOHO para ser entregado a la IP privada original en la VLAN 80.

---

### Justificación técnica (Interacción NAT, DHCP y Enrutamiento Inter-VLAN)
La topología requiere una interacción precisa de tres tecnologías principales para permitir la comunicación escalable desde las terminales privadas hasta la nube pública.

#### 1. Interacción del protocolo DHCP (Asignación Dinámica Multi-Red)
El documento indica que el servidor DHCP está centralizado y configurado de manera estática con la IP 172.17.8.3 en la VLAN 40, mientras que debe entregar configuraciones dinámicas a las redes 172.17.0.0/22 (VLAN 35) y 172.17.4.0/22 (VLAN 80).

Dado que los mensajes de descubrimiento DHCP (DHCP Discover) se transmiten en Broadcast (difusión) y los routers bloquean este tráfico por defecto, se hace mandatorio el uso del comando **ip helper-address 172.17.8.3** en las subinterfaces Fa0/0.35 y Fa0/0.80 de R_SOHO. Esto permite al router transformar el Broadcast de los clientes en un mensaje Unicast dirigido directamente al servidor DHCP en la VLAN 40, logrando asignar direcciones IP, máscaras de subred y puertas de enlace sin importar el segmento de origen. Durante la implementación, se demostró que si un equipo intermedio (como un switch) toma accidentalmente la IP de la puerta de enlace (172.17.0.1), se genera un secuestro de ARP que rompe este proceso.

#### 2. Enrutamiento Inter-VLAN (Router-on-a-Stick)
La SOHO cuenta con un espacio de direccionamiento global 172.17.0.0/16. Este espacio ha sido subdividido lógicamente en cuatro redes mediante VLSM y configurado en el router R_SOHO a través de subinterfaces lógicas atadas a un solo puerto físico FastEthernet.

La interacción es dependiente del protocolo 802.1Q configurado en los enlaces troncales de los switches de distribución (SW1, SW2, SW3). El router R_SOHO actúa como un puente de Capa 3, recibiendo el tráfico de una VLAN, removiendo su etiqueta de origen y colocándole la etiqueta de la VLAN de destino. Para que el enrutamiento Inter-VLAN sea exitoso con la VLAN de administración (99), fue vital comprender la jerarquía del motor de Cisco: la interfaz principal física debe carecer de direccionamiento IP para permitir que la subinterfaz procese de manera exclusiva el tráfico no etiquetado de la VLAN nativa.

#### 3. NAT (Traducción de Direcciones de Red)
Para conservar el direccionamiento público, toda la infraestructura SOHO utiliza redes privadas de Clase B que no son enrutables en Internet. La topología exige que la red de Servidores DMZ y los enlaces WAN posean IPs públicas (ejemplo: 203.0.114.0/28 y 97.110.81.0/30).

El NAT interactúa directamente con el enrutamiento Inter-VLAN; todas las subinterfaces que conforman la SOHO (Fa0/0.35, Fa0/0.40, Fa0/0.80, Fa0/0.99) deben ser declaradas como redes internas (**ip nat inside**), mientras que la interfaz serial de salida (Serial0/0/0) que conecta con ISP_BOG se declara como red externa (**ip nat outside**). Cuando un paquete de cualquier VLAN intenta cruzar la frontera de la SOHO, NAT intercepta el tráfico luego de que fue enrutado localmente, enmascara la IP de origen con la IP pública 201.250.1.1, y permite la comunicación bidireccional mediante una tabla de estado (Stateful NAT) que garantiza el regreso exacto de la información a la computadora solicitante.