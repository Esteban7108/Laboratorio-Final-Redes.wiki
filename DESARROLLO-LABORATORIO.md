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




