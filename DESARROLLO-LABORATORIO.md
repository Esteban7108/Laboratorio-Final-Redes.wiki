## Desarrolle un esquema de direccionamiento IPv6 e IPV4 basado en los requerimientos de red para la topología propuesta:

El proceso de creación de VLANs fue clave para la segmentación de nuestra red, permitiendo la separación lógica de diferentes áreas y mejorando la seguridad y el rendimiento del sistema. Primero, identificamos las necesidades de cada departamento o servicio, asignando una VLAN específica a cada uno según los requisitos de tráfico y seguridad. Las VLANs se configuraron en los switches de la red, y cada una recibió un ID único para distinguirlas.

### Asignación de ID y Nombres: 

Cada VLAN fue configurada con un identificador único (ID de VLAN) y un nombre descriptivo que representaba el área funcional:
 
- Vlan 10 para Guest
- Vlan 20 para Internal
- Vlan 40 para Server_printers
- Vlan 99 para Native

### Esquema de direccionamiento:

En nuestro caso, X es igual a 2, basados en eso realizamos el siguiente direccionamiento

![image](https://github.com/user-attachments/assets/ab94f343-4876-4a7f-9c8d-db63f4558800)

_________________________________________________________________________________________________________________________________________________________

![image](https://github.com/user-attachments/assets/9034c277-b7b3-4113-9183-26fa273e5d69)

_________________________________________________________________________________________________________________________________________________________

## Evalúe y configure los servicios de red IPv6 e IPV4 requeridos para la asignación eficiente del esquema de direccionamiento desarrollado.

Para configurar el servicio de DHCPv6 en Bogotá utilizando el método Stateful, seguimos un proceso en el router que permite una asignación controlada de direcciones IPv6. 

### Paso a Paso para Configurar DHCPv6 Stateful en el Router (Bogotá)

#### Habilitar IPv6 en el Router: 

Nos aseguramos de que el enrutamiento IPv6 esté habilitado en el router para permitir el envío de paquetes IPv6.

`Router(config)# ipv6 unicast-routing`

#### Configurar los Pools de DHCPv6: 

Definimos las pools DHCPv6 para cada VLAN en Bogotá. Esto permitirá asignar un prefijo específico y configuraciones adicionales, como el nombre de dominio, a los dispositivos conectados a cada VLAN.

Vlan10:

`Router(config)# ipv6 dhcp pool VLAN10-LocalPool`

`Router(config-dhcpv6)# address prefix 2001:1200:A12:10::/64 lifetime 172800 86400`

`Router(config-dhcpv6)# domain-name guest.local`

Vlan20:

`Router(config)# ipv6 dhcp pool VLAN20-LocalPool`

`Router(config-dhcpv6)# address prefix 2001:1200:A12:20::/64 lifetime 172800 86400`

`Router(config-dhcpv6)# domain-name internal.local`

Vlan40:

`Router(config)# ipv6 dhcp pool VLAN40-LocalPool`

`Router(config-dhcpv6)# address prefix 2001:1200:A12:40::/64 lifetime 172800 86400`

`Router(config-dhcpv6)# domain-name serverprinters.local`

Vlan99:

`Router(config)# ipv6 dhcp pool VLAN99-LocalPool`

`Router(config-dhcpv6)# address prefix 2001:1200:A12:99::/64 lifetime 172800 86400`

`Router(config-dhcpv6)# domain-name native.local`

#### Configurar las Subinterfaces y Vincular el DHCPv6: 

Asignamos una dirección IPv6 a cada subinterfaz del router para cada VLAN y configura el servidor DHCPv6 en modo Stateful.


Vlan10


`interface FastEthernet0/0.10`

` description Conexion a VLAN 10 - Guest`

` encapsulation dot1Q 10`

` ipv6 address 2001:1200:A12:10::1/64`

` ipv6 nd managed-config-flag`

` ipv6 dhcp server VLAN10-LocalPool`


Vlan20


`interface FastEthernet0/0.20`

 `description Conexion a VLAN 20 - Internal`

 `encapsulation dot1Q 20`

 `ipv6 address 2001:1200:A12:20::1/64`

 `ipv6 nd managed-config-flag`

 `ipv6 dhcp server VLAN20-LocalPool`


Vlan40


`interface FastEthernet0/0.40`

` description Conexion a VLAN 40 - ServerPrinters`

` encapsulation dot1Q 40`

` ipv6 address 2001:1200:A12:40::1/64`

 `ipv6 nd managed-config-flag`

 `ipv6 dhcp server VLAN40-LocalPool`


Vlan99


`interface FastEthernet0/0.99`

 `description Conexion a VLAN 99 - Native`

 `encapsulation dot1Q 99`

 `ipv6 address 2001:1200:A12:99::1/64`

 `ipv6 nd managed-config-flag`

 `ipv6 dhcp server VLAN99-LocalPool`

Explicación:

`interface FastEthernet0/0.XX` :

Descripción: Define la subinterfaz FastEthernet0/0.XX en el router. El número .XX indica que esta subinterfaz pertenece a la VLAN XX.

Función: Las subinterfaces permiten al router conectar múltiples VLANs a través de un único puerto físico (en este caso, FastEthernet0/0), con cada subinterfaz representando una VLAN específica.

`description Conexion a VLAN XX - XXXXX`:

Descripción: Añade una descripción para identificar la conexión.

Función: Facilita la identificación del propósito de la subinterfaz, en este caso, conexión con la VLAN 99, que es la VLAN nativa.

`encapsulation dot1Q XX`:

Descripción: Configura el protocolo de encapsulación para la subinterfaz usando dot1Q, el estándar de encapsulación VLAN.

Función: El dot1Q XX asigna la subinterfaz a la VLAN XX, permitiendo al router etiquetar el tráfico de esta VLAN y distinguirlo de otras VLANs en el mismo enlace físico.

 `ipv6 address 2001:1200:A12:XX::1/64`:

Descripción: Asigna una dirección IPv6 a la subinterfaz.

Función: Proporciona la dirección IPv6 2001:1200:A12:XX::1/64 como puerta de enlace para los dispositivos en la VLAN XX. Los clientes de esta VLAN pueden usar esta dirección como su default gateway para conectarse fuera de la VLAN.


`ipv6 nd managed-config-flag`:

Descripción: Habilita la managed-config-flag en el protocolo Neighbor Discovery (ND).

Función: Indica a los dispositivos en la VLAN que deben obtener su dirección IP y otras configuraciones de red usando DHCPv6 (modo Stateful).

 `ipv6 dhcp server VLAN99-LocalPool`:

Descripción: Vincula la subinterfaz al pool de DHCPv6 llamado VLANXX-LocalPool.

Función: Permite que la subinterfaz funcione como servidor DHCPv6 para la VLAN XX, asignando direcciones IPv6 y otras configuraciones a los clientes en esta VLAN a partir del pool VLANXX-LocalPool.


### Confirmación de la configuración en el router:

![image](https://github.com/user-attachments/assets/af9fa67e-c0b8-4e68-b9cd-0c8292851118)

x
### Configuración en el Server

#### Vlan10

![image](https://github.com/user-attachments/assets/5dc5df5e-693e-45f8-b619-8b4c9ff3cb36)

#### Vlan 20

![image](https://github.com/user-attachments/assets/c80ddc96-12b4-494b-97bf-eed20063adae)

#### Vlan 40

![image](https://github.com/user-attachments/assets/b17e8056-1ad5-4051-9325-233d62a0c9db)

#### Vlan 99

![image](https://github.com/user-attachments/assets/c383ce1d-516a-40b8-9426-69d7b94a4a50)


### Paso a Paso para Configurar DHCPv6 Stateful en el Router (Madrid)

Estos son los códigos usados para la configuración:

`ipv6 unicast-routing`

Descripción: Activa el enrutamiento IPv6 en el router.

Función: Permite que el router procese y reenvíe paquetes IPv6 entre sus interfaces.

Configuración de Subinterfaces y VLANs

Subinterfaz para VLAN 10 - Guest

`interface FastEthernet0/0.10`

` description Conexion a VLAN 10 - Guest`

` encapsulation dot1Q 10`

` ipv6 address 2001:1200:B12:10::1/64`

` ipv6 nd managed-config-flag`

` ipv6 dhcp server VLAN10-LocalPool`

Subinterfaz para VLAN 20 - Internal

`interface FastEthernet0/0.20`

` description Conexion a VLAN 20 - Internal`

` encapsulation dot1Q 20`

` ipv6 address 2001:1200:B12:20::1/64`

` ipv6 nd managed-config-flag`

` ipv6 dhcp server VLAN20-LocalPool`

Subinterfaz para VLAN 40 - ServerPrinters

`interface FastEthernet0/0.40`

` description Conexion a VLAN 40 - ServerPrinters`

` encapsulation dot1Q 40`

` ipv6 address 2001:1200:B12:40::1/64`

` ipv6 nd managed-config-flag`

`  ipv6 dhcp server VLAN40-LocalPool`

Subinterfaz para VLAN 99 - Native

`interface FastEthernet0/0.99`

   `description Conexion a VLAN 99 - Native`

   `encapsulation dot1Q 99`
  
   `ipv6 address 2001:1200:B12:99::1/64`

    `ipv6 nd managed-config-flag`


    `ipv6 dhcp server VLAN99-LocalPool`

### Confirmación configuración en el router 

![image](https://github.com/user-attachments/assets/9ceb79fb-e647-40e1-b3a6-52f464cebd20)


### Configuración del MLS en Madrid:

`ipv6 unicast-routing`  

Activa el enrutamiento IPv6 en el MLS, lo cual permite la comunicación entre diferentes VLANs.

`interface Vlan10`

Configura la interfaz VLAN 10 en el MLS.

`ipv6 address 2001:1200:B12:10::1/64`

Asigna una dirección IPv6 estática a la interfaz VLAN 10, que servirá como el gateway para los dispositivos de la VLAN 10.

`ipv6 nd managed-config-flag`

Indica que los clientes de esta VLAN deben obtener configuración adicional a través de DHCPv6.

`ipv6 dhcp relay destination 2001:1200:B12:10::1`

Establece el router (DHCP server) de la VLAN 10 como destino para las solicitudes DHCPv6.

---

`interface Vlan20`

Configura la interfaz VLAN 20 en el MLS.

`ipv6 address 2001:1200:B12:20::1/64`

Asigna una dirección IPv6 estática a la interfaz VLAN 20 para servir como gateway.

`ipv6 nd managed-config-flag`

Indica a los clientes que deben obtener configuración adicional vía DHCPv6.

`ipv6 dhcp relay destination 2001:1200:B12:20::1`

Redirige las solicitudes DHCPv6 de la VLAN 20 al router.

---

`interface Vlan40`

Configura la interfaz VLAN 40 en el MLS.

`ipv6 address 2001:1200:B12:40::1/64`

Asigna una dirección IPv6 al gateway de la VLAN 40.

`ipv6 nd managed-config-flag`

Activa el uso de DHCPv6 para obtener configuración adicional.

`ipv6 dhcp relay destination 2001:1200:B12:40::1`

Redirige las solicitudes DHCPv6 de la VLAN 40 al servidor DHCP en el router.

---

`interface Vlan99`

Configura la interfaz VLAN 99 (nativa) en el MLS.

`ipv6 address 2001:1200:B12:99::1/64`

Asigna la dirección IPv6 para la VLAN 99, permitiendo la gestión y otras funciones.

`ipv6 nd managed-config-flag`

Indica a los dispositivos de esta VLAN que deben usar DHCPv6 para obtener configuración adicional.

`ipv6 dhcp relay destination 2001:1200:B12:99::1`

Establece el router como destino de las solicitudes DHCPv6 para la VLAN 99.

---


### Explicación General:

Esta configuración en el MLS permite:

1. **Asignación y Redirección DHCPv6**: Cada VLAN tiene configurado el relay de DHCPv6 hacia el router, lo que asegura que los dispositivos puedan obtener sus direcciones IPv6 y otros parámetros mediante el router como servidor DHCP.


Esto asegura que todos los dispositivos en las VLANs puedan comunicarse eficientemente dentro de la red de Madrid.

### ¿Por qué realizamos la configuración de las pools de DHCPv6 en el router en lugar de en el Multilayer Switch (MLS)?

1. Funcionalidad de Enrutamiento Centralizado: El router es el dispositivo que maneja el enrutamiento entre VLANs, lo que implica que centraliza la comunicación de red entre los diferentes segmentos. Al asignarle las funciones de servidor DHCPv6, se evita el tráfico adicional hacia el MLS y se simplifica la gestión centralizada de direcciones IP.
Con el router gestionando las pools de DHCPv6, los dispositivos en cada VLAN pueden recibir las configuraciones de IP sin que el MLS tenga que actuar como relay. Esto reduce la complejidad y la posibilidad de conflictos en la red.

2. Optimización de Recursos: En una configuración donde el router administra las pools DHCPv6, se evita la carga adicional en el MLS, permitiendo que este último se enfoque en el conmutado y la gestión del tráfico local en cada VLAN. Esto mejora el rendimiento del MLS, ya que no tiene que procesar solicitudes de DHCPv6 para cada dispositivo de la red.


3. Facilidad para Configurar Políticas de Red: Configurar las pools en el router facilita la implementación de políticas de red, como el control de acceso y las listas de control de acceso (ACLs), basadas en las direcciones IP asignadas. Esto es especialmente útil en una arquitectura donde el router actúa como el gateway predeterminado entre VLANs.
Además, se centraliza el monitoreo y la gestión de clientes conectados, lo que simplifica las auditorías de red y la resolución de problemas relacionados con DHCPv6.

4. Compatibilidad y Reducción de Problemas de SLAAC: Configurando el router como servidor DHCPv6 evita problemas con SLAAC en dispositivos que puedan autoconfigurarse sin necesidad de asignación manual. Esto asegura que cada dispositivo en las VLANs reciba una dirección IPv6 adecuada y evita conflictos con configuraciones de SLAAC no deseadas.


   







