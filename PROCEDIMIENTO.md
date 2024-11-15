## CABLEADO ESTRUCTURADO

El primer paso de nuestro laboratorio fue realizar el cableado estructurado, donde añadimos todos los elementos necesarios para asegurar una conectividad eficiente entre los diferentes dispositivos de la red. Esto incluyó la conexión de switches, routers y servidores de acuerdo con la topología especificada, asegurándonos de que cada segmento de la red estuviera correctamente enlazado. Usamos el modelo de router 2811, switch 2960 y el Multilayer Switch (MLSW) 3650. 

### Imagen del cableado estructurado (Logical)

![image](https://github.com/user-attachments/assets/736836ca-01ee-4fd4-9e76-28543b57a148)


### Imagen del cableado estructurado (Physical)

![image](https://github.com/user-attachments/assets/455dc61a-409a-48c2-81ed-f37ecdafeac2)

_________________________________________________________________________________________________________________________________________________________

![image](https://github.com/user-attachments/assets/ac5136aa-2d20-4baa-9529-603d43cd4778)


## VLANS Y SEGMENTACIÓN DE RED
 Se diseñaron VLANs específicas para segmentar los diferentes dispositivos de la red: VLANs para impresoras, servidores y usuarios de la oficina. Esto con el fin de garantizar la segmentación del tráfico y mejorar la seguridad y eficiencia de la red.

Esquema de Direccionamiento IPv6: Se elaboró un esquema de direccionamiento IPv6 basado en los requerimientos del laboratorio, teniendo en cuenta las necesidades de cada VLAN. Para este esquema, se utilizaron técnicas de subneteo, asegurando un uso eficiente de las direcciones IP disponibles.

![Imagen de WhatsApp 2024-11-08 a las 11 21 20_e3ba6aac](https://github.com/user-attachments/assets/8cee54e6-900c-48d0-b0c1-0aee5bfc3fe3)

---

## **Configuración de Servicios de Red**
En esta etapa, configuramos los servicios de red necesarios para garantizar la funcionalidad de la red empresarial. 

Primero, se configuraron los servicios **DHCPv6 Stateful** y **SLAAC**:
- **DHCPv6 Stateful:** Se implementó en el router para asignar direcciones IPv6 y parámetros como DNS y Gateway en las VLANs que requieren control centralizado.
- **SLAAC:** Se utilizó en dispositivos específicos como PC7, lo que permite asignar direcciones de forma automática sin necesidad de un servidor DHCP, reduciendo el riesgo de desconexión.

Además, se habilitó el enrutamiento entre VLANs para permitir la comunicación entre los diferentes segmentos de red, utilizando el router y el MLSW como gateways.

---

## **Enrutamiento con EIGRP y OSPF**
El enrutamiento en la red se implementó utilizando **EIGRPv6** para manejar la comunicación interna entre VLANs y dispositivos dentro de las intranets, configurándolo en las interfaces conectadas a los segmentos de red relevantes. Se utilizó **OSPFv3** para la comunicación con los ISPs y la redistribución de rutas externas hacia las intranets. Para garantizar la interoperabilidad entre ambos protocolos, se configuró la redistribución bidireccional de rutas, permitiendo que las rutas aprendidas por EIGRP fueran compartidas con OSPF y viceversa. Esta configuración asegura que tanto las redes internas como las externas puedan comunicarse de manera eficiente, optimizando el intercambio de información y manteniendo la coherencia de las rutas en toda la red.
---


## **Implementación de Tunneling y VPN IPsec**
Para garantizar una comunicación segura entre las intranets de Bogotá y Madrid, se implementó un túnel VPN utilizando IPsec. Este túnel asegura la autenticidad, confidencialidad e integridad de los datos transmitidos entre las redes.

- **Tunneling:** Configuramos un túnel `IPv6 over IPv4` en los routers ISP para transportar tráfico IPv6 sobre la infraestructura IPv4 existente.
- **IPsec:** Se habilitó el cifrado con **AES** y la autenticación con claves precompartidas mediante ISAKMP, configurando políticas de seguridad y transform sets específicos para garantizar la protección de los datos.

---

## **Configuración de SNMP**
Para la gestión de red, se implementó el protocolo **SNMP** con comunidades específicas:
- **R1_Public (RO):** Para acceso de solo lectura.
- **R1_private (RW):** Para acceso de lectura y escritura.

Además, se configuraron listas de control de acceso (ACLs) para restringir el acceso al protocolo SNMP únicamente a los dispositivos autorizados dentro de la red interna, bloqueando el tráfico de otras VLANs.

---

## **Configuración del "Tracker App"**
Se implementó la solución de monitoreo remoto utilizando la aplicación **Tracker App**, con los siguientes elementos clave:

- **PC4:** Funciona como emisor, generando valores aleatorios de temperatura y velocidad del reloj, que se envían al servidor Tracker en la DMZ.
- **Tracker Server:** Actúa como intermediario, recibiendo los datos de PC4 y reenviándolos a PC7 en la Intranet Madrid.
- **PC7:** Es el receptor que analiza los datos recibidos y genera alertas si se detectan condiciones críticas (temperatura > 40°C o velocidad del reloj > 3.8 GHz).

Se seleccionó **UDP** como protocolo de transmisión para garantizar una comunicación rápida y de baja latencia, priorizando la velocidad sobre la confirmación de recepción de los paquetes.

---

## **Pruebas y Verificación**
Finalmente, se realizaron pruebas para validar la configuración y el correcto funcionamiento de la red:

- **Pruebas de conectividad:** Se comprobó la comunicación entre dispositivos dentro de la misma VLAN y entre VLANs utilizando herramientas como `ping` y `traceroute`.
- **Verificación de servicios DHCP:** Se aseguró que los dispositivos obtuvieran direcciones IPv6 mediante DHCPv6 Stateful y direcciones IPv4 mediante DHCPv4.
- **Pruebas de dual-stack:** Se validó que los dispositivos pudieran operar simultáneamente en IPv4 e IPv6, comprobando la interoperabilidad entre ambos protocolos.

---

