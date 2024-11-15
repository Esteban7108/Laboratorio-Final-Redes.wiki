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

![image](https://github.com/user-attachments/assets/ed8e45e6-5818-4aad-a1ac-a7e9b239ffba)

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

### Verificación DHCP en los computadores e impresora:

Vlan 10:

PC1:

![image](https://github.com/user-attachments/assets/0b0948d7-b491-4c66-b5a2-f2d2a89644f9)

PC3:

![image](https://github.com/user-attachments/assets/fbce47b1-1cfd-437c-a636-f4e2c77ace6c)


Vlan 40:

Printer 0:

![image](https://github.com/user-attachments/assets/9e6b4c35-1fd2-4eda-a41a-84cfe9258958)

Printer 1:

![image](https://github.com/user-attachments/assets/82f7e7d1-da37-46a9-947c-934df27d668d)


Vlan 20:

PC2:

![image](https://github.com/user-attachments/assets/bdac019b-5c06-493a-8a44-6eac2896e7f9)

PC4:

![image](https://github.com/user-attachments/assets/c297d9e0-3ab1-4f25-8583-a3898a696226)


### Paso a Paso para Configurar DHCPv6 SLAAC en el Router (Madrid)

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

`no ipv6 nd other-config-flag`

Desactivación de las banderas DHCPv6 (solo SLAAC)

`ipv6 dhcp relay destination 2001:1200:B12:20::1`

Redirige las solicitudes DHCPv6 de la VLAN 20 al router.

---

`interface Vlan40`

Configura la interfaz VLAN 40 en el MLS.

`ipv6 address 2001:1200:B12:40::1/64`

Asigna una dirección IPv6 al gateway de la VLAN 40.

`ipv6 nd managed-config-flag`

`no ipv6 nd other-config-flag`

Desactivación de las banderas DHCPv6 (solo SLAAC)

`ipv6 dhcp relay destination 2001:1200:B12:40::1`

Redirige las solicitudes DHCPv6 de la VLAN 40 al servidor DHCP en el router.

---

`interface Vlan99`

Configura la interfaz VLAN 99 (nativa) en el MLS.

`ipv6 address 2001:1200:B12:99::1/64`

Asigna la dirección IPv6 para la VLAN 99, permitiendo la gestión y otras funciones.

`ipv6 nd managed-config-flag`

`no ipv6 nd other-config-flag`

Desactivación de las banderas DHCPv6 (solo SLAAC)

`ipv6 dhcp relay destination 2001:1200:B12:99::1`

Establece el router como destino de las solicitudes DHCPv6 para la VLAN 99.

---


### Explicación General:

Esta configuración en el MLS permite:

1. **Asignación y Redirección DHCPv6**: Cada VLAN tiene configurado el relay de DHCPv6 hacia el router, lo que asegura que los dispositivos puedan obtener sus direcciones IPv6 y otros parámetros mediante el router como servidor DHCP.


Esto asegura que todos los dispositivos en las VLANs puedan comunicarse eficientemente dentro de la red de Madrid.


### Verificación DHCP en los computadores e impresora:


VLAN10 (PC 5 y 7)

![image](https://github.com/user-attachments/assets/ab81b12c-3ef3-4868-8f82-cd7ae1141263)

VLAN20 (PC 6 y 8)

![image](https://github.com/user-attachments/assets/a482d8ef-b2f7-4aaa-9f5f-f13810426b4e)

VLAN 40 (PINTER 2 Y 3)

![image](https://github.com/user-attachments/assets/319891a1-f4eb-4939-bc89-2ec5fb733b69)


## Conectividad entre Vlans

Para permitir la comunicación entre dispositivos dentro de la misma VLAN (intra-VLAN), se asignaron los puertos de los switches a las VLANs correspondientes. Esto se logró utilizando el comando switchport mode access y switchport access vlan X, donde X es el número de VLAN correspondiente a cada grupo de dispositivos.

Proceso:

Se configuraron las VLANs para segmentar la red y asignar puertos específicos en el switch a cada VLAN.

Por ejemplo, las PC y otros dispositivos de la VLAN 10 solo podían comunicarse entre sí dentro de esta misma VLAN sin necesidad de pasar por el router.
Esta configuración garantiza que el tráfico intra-VLAN esté aislado de otras VLANs, asegurando mayor seguridad y reduciendo el tráfico innecesario en toda la red.

### Conectividad Inter-VLAN

Para permitir la comunicación entre VLANs (inter-VLAN), se implementó un router-on-a-stick utilizando subinterfaces en el router. Cada subinterfaz representa una VLAN, lo que permite que el router enrute el tráfico entre las VLANs configuradas.

#### Configuración en el Router:

Se crearon subinterfaces en el router para cada VLAN con los siguientes pasos:

Ejemplo de subinterfaz para VLAN XX:

`interface FastEthernet0/0.XX`

`encapsulation dot1Q XX`
 
 `ipv6 address 2001:1200:A12:XX::1/64`

Este mismo proceso se repitió para cada VLAN, asegurando que el router pudiera identificar y enrutar el tráfico entre las VLANs.

Cada subinterfaz configurada en el router actuaba como la puerta de enlace para la VLAN respectiva, permitiendo a los dispositivos de cada VLAN enviar y recibir tráfico de otras VLANs a través de este punto.

#### Configuración Switches:

En los switches realizamos la configuración de los puertos, `switchport mode access` para asignar Vlan a los Host o `switchport mode trunk` si el puerto estaba conectado con otro Switch o con el Router.

### Red BOGOTÁ

SW2:

VLANS:

![image](https://github.com/user-attachments/assets/9c98e1b9-3f5a-43a5-b845-469e16df2bba)

TRUNKS:

![image](https://github.com/user-attachments/assets/9c90ad99-50d9-4780-96c4-d95e30895a32)

SW3:

VLANS:

![image](https://github.com/user-attachments/assets/f6264de0-3483-4ea3-bc06-122522cfa5e0)

TRUNKS:

![image](https://github.com/user-attachments/assets/f9ced030-84de-46b0-be2f-cdd3e698fafd)


SW1:

TRUNKS:

![image](https://github.com/user-attachments/assets/d9c986c1-0b54-4bd4-9bcc-8cb3d62c63ad)


### Prueba de conectividad

Ping PC1 (Vlan 10) a PC4 (Vlan 20)

![image](https://github.com/user-attachments/assets/9db0fea9-0e42-4c62-a68f-40c87076114a)

Ping PC2 (Vlan 20) a PC3 (Vlan 10)

![image](https://github.com/user-attachments/assets/98a17a5a-4e8b-4581-893a-df135aec551e)



### Red MADRID


SW4:

VLANS:

![image](https://github.com/user-attachments/assets/4b08be22-36ac-4e56-a500-8867a28102f8)

TRUNKS:

![image](https://github.com/user-attachments/assets/eea07692-4c02-4447-ab03-fb90c4748390)

SW5:

VLANS:

![image](https://github.com/user-attachments/assets/8a95ddb1-0129-4048-9bb0-bfc0952f0e2a)

TRUNKS:

![image](https://github.com/user-attachments/assets/e729052d-91ab-4278-85ca-b9c0df0c5f5e)


MLS:

VLANS:

![image](https://github.com/user-attachments/assets/e752dab5-cb34-479c-8a85-63405efe6d79)


TRUNKS:

![image](https://github.com/user-attachments/assets/d4028899-0399-40c2-85d9-483e10db233f)



### Prueba de conectividad

Bogotá

Ping PC1 (Vlan 10) a PC4 (Vlan 20)

![image](https://github.com/user-attachments/assets/9db0fea9-0e42-4c62-a68f-40c87076114a)

Ping PC2 (Vlan 20) a PC3 (Vlan 10)

![image](https://github.com/user-attachments/assets/98a17a5a-4e8b-4581-893a-df135aec551e)

Madrid

Ping PC5 (Vlan 10) a PC8 (Vlan 20) 

![image](https://github.com/user-attachments/assets/eae756a8-85eb-417e-a198-2a1e2fb6a564)

Ping PC6 (Vlan 20) a PC7 (Vlan 10)

![image](https://github.com/user-attachments/assets/8360a4ef-0ae1-4823-9a13-9744374e2d38)

## Configuración del "Tracker app" y análisis del flujo bidireccional

### Análisis del flujo bidireccional

El flujo de datos en la solucion de seguimiento remoto comienza con la "Tracker App" que esta instalada en la PC4, ubicada en la  Intranet Bogotá. Esta aplicación usa la función random en python para generar valores aleatorio en un rango entre 30°C y 50°C para la temperatura de y 3.5 GHz y 4.0 GHz para la velocidad del reloj. Estas medidas son transmitidas cada segundo al servidor Tracker en la intranet DMZ, aquí el servidor corre la app "Tracker replay" la cual se encarga de recibir los valores generados por el PC4 y reenviarlos.

El servidor al recibir los datos de PC4 los reenvía al PC7 ubicado en la intranet madrid la cual ejecuta la aplicación "Tracker Dashboard", como este PC recibe los datos de forma pasiva se decidió usar slaac en lugar de DHCP. Al tomar esta decisión minimizamos el riesgo de que se pierda la conexión entre el servidor y la PC7 ya que el servidor siempre tendrá una ip fija para ese equipo en especifico, también estamos evitando la necesidad de actualizar la ip de destino cada vez que el PC7 actualice su ip por el DHCP stateles.

El "Tracker Dashboard" en el PC7 permite al técnico visualizar en tiempo real las lecturas de temperatura y velocidad de los reloj recibidas. Esta aplicación también se encarga de generar alertas si la temperatura supera los 40°C o si la velocidad es mayor a 3.8GHz.

###¿Porque usamos UDP?
Se decidió usar UDP como protocolo para la transmisión de datos entre las aplicaciones porque este permite tener una transmisión rápida y continua sin necesidad de verificar si llego el paquete, lo que ayuda a reducir la latencia y la sobrecarga en la red. Al estar usando una aplicación de monitoreo continuo en tiempo real la transmisión rápida es prioridad y UDP nos permite esto ya que no necesitamos confirmar si llego el paquete al destino. Aunque esto implica que algunos paquetes se pierdan, sin embargo como es monitoreo constante cada segundo, que se pierda un paquete no afecta el análisis general de las condiciones del sistema.

## Configuración del "Tracker APP" ##

PC4: Emisor que genera los valores aleatorios de temperatura y velocidad para enviarlos al servidor tracker.

![image](https://github.com/user-attachments/assets/401dc6d6-837e-4ccc-a952-07865b1c0a3b)

Tracker Server: Renvía el paquete que recibió del PC4 y lo manda a la dirección del PC7 para que analice los datos y mande la alerta de ser necesario.

![image](https://github.com/user-attachments/assets/b6bd77d8-32d0-4f00-b80a-7258e8b7075f)

PC7: Receptor que recibe los datos enviados por el servidor tracker y los analiza, en caso de que la temperatura supere los 40°C o la velocidad de reloj supere los 3.8 GHz.

![image](https://github.com/user-attachments/assets/877473bd-2b3b-4c4f-8ec7-65a17fe6bb76)

# Configuración y Evaluación de Protocolos de Comunicación

## 1. Comunicación Intra e Inter-VLAN

### **Evaluación**
La comunicación entre dispositivos dentro de la misma VLAN (intra-VLAN) no requiere un protocolo de enrutamiento, ya que se maneja a nivel de capa 2 (switching). Sin embargo, para permitir la comunicación entre VLANs (inter-VLAN), es necesario configurar un dispositivo de capa 3 (un router o un switch capa 3) que soporte enrutamiento y enlaces tipo trunk.

### **Configuración**
#### **Trunking y IEEE 802.1q**
- El estándar IEEE 802.1q permite etiquetar el tráfico VLAN en un enlace de trunk. Este enlace transporta tráfico de múltiples VLANs a través de una misma interfaz física.
- **Interfaces configuradas:**
  - En el archivo `R1_BOG` y `R2_ESP`, las interfaces `FastEthernet0/0.x` (subinterfaces) están configuradas con encapsulación `dot1Q`. Ejemplo:
    ```plaintext
    interface FastEthernet0/0.10
      encapsulation dot1Q 10
      ipv6 address 2001:1200:A12:10::1/64
    ```

#### **Enrutamiento entre VLANs**
- Para cada VLAN configurada, se asigna una subinterfaz en el router con:
  - Encapsulación IEEE 802.1q.
  - Dirección IPv6 correspondiente a la subred de la VLAN.
- Ejemplo:
  ```plaintext
  interface FastEthernet0/0.20
    encapsulation dot1Q 20
    ipv6 address 2001:1200:A12:20::1/64

## 2. Protocolo de Enrutamiento en Interfaces Requeridas

### **Evaluación**
Para optimizar el enrutamiento en una red con múltiples subredes y VLANs, es crucial elegir protocolos eficientes como EIGRP o OSPF. RIP no es adecuado debido a sus limitaciones en tamaño de red y convergencia.

### **Configuración**
#### **EIGRPv6 (Enhanced Interior Gateway Routing Protocol para IPv6)**
- **Interfaces requeridas:**
  - Serial interfaces (`Serial0/0/0`) para enlaces entre routers.
  - Ejemplo en `R1_BOG`:
    ```plaintext
    interface Serial0/0/0
      ipv6 address 2001:1200:C12:2::1/64
      ipv6 eigrp 100
    ```
- **Beneficios:**
  - Soporte para múltiples métricas como ancho de banda y retraso.
  - Mejor rendimiento en redes medianas y grandes.

#### **OSPFv2 y OSPFv3**
- **Interfaces requeridas:**
  - Interfaces que conectan redes externas, como las interfaces del ISP.
  - Ejemplo:
    ```plaintext
    router ospf 1
      network 193.0.2.4 0.0.0.3 area 0
    ```

#### **Redistribución entre Protocolos**
- **Necesidad:**
  - Permitir que rutas aprendidas por EIGRP se compartan con OSPF, y viceversa.
- **Configuración:**
  - Redistribución configurada en routers ISP:
    ```plaintext
    router eigrp 100
      redistribute ospf 1 metric 10000 100 255 1 1500
    router ospf 1
      redistribute eigrp 100 subnets
    ```
## 3. Requerimientos de Red

### **Análisis**
- **Trunking:**
  - Es esencial para transportar tráfico de múltiples VLANs a través de un solo enlace físico. Configurado en subinterfaces con `dot1Q`.

- **Protocolos de Enrutamiento:**
  - **EIGRPv6:**
    - Recomendado para redes internas por su eficiencia en redes IPv6.
    - Configurado en routers internos para interconectar subredes.
  - **OSPF:**
    - Útil para integrar redes internas con redes externas o ISP.
    - Configurado en interfaces que se comunican con routers ISP.

- **Redistribución:**
  - Necesaria cuando diferentes protocolos de enrutamiento están en uso en la red. Esto asegura que rutas aprendidas por un protocolo se compartan con el otro.

## Servicios para Comunicación Segura Entre Intranets

### **1. Túneles VPN con IPsec**
- **Descripción:**
  - Los túneles VPN garantizan la seguridad de los datos transmitidos entre las intranets Bogotá y Madrid.
  - IPsec proporciona autenticación, integridad y cifrado para proteger la comunicación.

- **Configuración Requerida:**
  - Configurar túneles IPsec en los routers que conectan las intranets a Internet.
  - Establecer políticas de cifrado y autenticación (ISAKMP y transform sets).

#### **Configuración Actual en los Routers ISP**
1. **Router ISP Bogotá:**
   - Túnel configurado en la interfaz `Serial0/1/0`:
     ```plaintext
     interface Tunnel0
       ipv6 address 2001:1200:A12::1/64
       tunnel source Serial0/1/0
       tunnel destination 193.0.2.14
       tunnel mode ipv6ip
     ```
   - Configuración IPsec:
     ```plaintext
     crypto isakmp policy 10
       encr aes
       authentication pre-share
       group 2
     crypto ipsec transform-set TUNNEL esp-aes esp-sha-hmac
     crypto map VPN_MAP 10 ipsec-isakmp 
       set peer 193.0.2.14
       set transform-set TUNNEL
       match address VPN_IPSEC
     ```

2. **Router ISP Madrid:**
   - Túnel configurado en la interfaz `Serial0/1/1`:
     ```plaintext
     interface Tunnel0
       ipv6 address 2001:1200:A12::2/64
       tunnel source Serial0/1/1
       tunnel destination 193.0.2.1
       tunnel mode ipv6ip
     ```
   - Configuración IPsec similar a la de Bogotá:
     ```plaintext
     crypto isakmp policy 10
       encr aes
       authentication pre-share
       group 2
     crypto ipsec transform-set TUNNEL esp-aes esp-sha-hmac
     crypto map VPN_MAP 10 ipsec-isakmp 
       set peer 193.0.2.1
       set transform-set TUNNEL
       match address VPN_IPSEC
     ```

### **Pasos para Completar la Configuración**

#### **1. Verificar los Túneles VPN**
- **Comando para validar:** 
  ```plaintext
  show crypto isakmp sa
  show crypto ipsec sa
### **2. Configurar Políticas de Seguridad Adicionales**

- Configura listas de acceso (ACL) para limitar el tráfico permitido a través de los túneles.
- **Ejemplo:**
  ```plaintext
  ip access-list extended VPN_IPSEC
    permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
#### **3. Probar la Conectividad**
- Realiza pings desde la red de Bogotá a Madrid a través del túnel para verificar la comunicación.
- Usa el comando `show crypto ipsec sa` para validar la transferencia segura de datos.

# Configuración de Soporte de Gestión de Red con SNMP

## **Evaluación**
- **SNMP (Simple Network Management Protocol):**
  - Es un estándar utilizado para la monitorización y gestión de dispositivos en la red.
  - Permite realizar operaciones como `GET` (lectura) y `SET` (escritura) en dispositivos desde un sistema de gestión.

- **Requisitos:**
  - Solo los PCs de la red interna (VLAN específica) deben tener acceso al uso de SNMP para gestionar dispositivos en sus respectivas intranets.
  - Se debe bloquear el uso de SNMP para las demás VLANs utilizando un mecanismo de control, como ACLs.

---

## **Configuración Requerida**

### **1. Configuración de SNMP en los Routers**
En los routers de las intranets Bogotá y Madrid (`R1_BOG` y `R2_ESP`), se configuran las comunidades SNMP para lectura y escritura.

#### **Ejemplo en `R1_BOG`:**
```plaintext
snmp-server community R1_Public RO
snmp-server community R1_private RW

R1_Public: Permite acceso de solo lectura.
R1_private: Permite acceso de lectura y escritura.

### **2. Restricción del Acceso SNMP**

#### **Servicio para Denegar Acceso a las Demás VLANs**
Se debe configurar una **ACL** para limitar el acceso SNMP únicamente a los PCs de la red interna. La ACL debe aplicarse en la interfaz del router que conecta a la intranet.

#### **Ejemplo de Configuración en `R1_BOG`:**
```plaintext
ip access-list extended SNMP_ACCESS
 permit udp 192.168.1.0 0.0.0.255 any eq snmp
 permit udp 192.168.1.0 0.0.0.255 any eq snmptrap
 deny udp any any eq snmp
 deny udp any any eq snmptrap

### **4. Verificación**

Para verificar la configuración de SNMP:

1. **En los routers o switches:**
   ```plaintext
   show snmp community
   show access-lists





   







