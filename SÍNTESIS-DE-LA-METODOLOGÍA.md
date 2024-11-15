La metodología seguida en este laboratorio se organizó en diferentes etapas, abarcando desde la planificación y diseño de la topología de red, hasta la implementación y verificación de servicios en entornos IPv4 e IPv6. A continuación se describe detalladamente cada etapa:

## Diseño de la Topología de Red
Planificación del Cableado Estructurado: En esta fase, se definieron las conexiones físicas y lógicas necesarias para el montaje de los equipos en una topología de red coherente. Se incluyeron dispositivos como routers, switches, servidores y terminales de usuario, con conexiones que simulan un ambiente de red realista, emulando condiciones de producción.

Definición de las VLANs y Segmentación de Red: La red se segmentó mediante la creación de VLANs específicas para diferentes departamentos y dispositivos (usuarios, impresoras, servidores, etc.). Esta segmentación permite mejorar la seguridad y el control del tráfico dentro de la red.

Esquema de Direccionamiento IPv6 e IPv4: Para este laboratorio, se desarrolló un esquema de direccionamiento dual (IPv4/IPv6), atendiendo a los requisitos de coexistencia y compatibilidad entre ambos protocolos. En IPv6, se utilizaron prefijos y subredes para cada VLAN, asegurando que cada segmento de la red tenga su propio rango de direcciones IPv6. Para IPv4, se aplicaron técnicas de subneteo con rangos específicos por VLAN.

## Implementación en Cisco Packet Tracer
Montaje Físico y Lógico de la Red: En Cisco Packet Tracer, se implementaron la topología y configuraciones previamente planificadas. Esto incluyó la disposición física y lógica de los equipos y la conexión de cada dispositivo a su respectivo puerto y VLAN.

Configuración de Enlaces y Cableado de los Dispositivos: Los dispositivos fueron conectados usando cables directos y cruzados, según lo requirieran los estándares de red, para crear un entorno de prueba que simule una red funcional. Se configuraron los enlaces entre routers y switches, y entre switches y dispositivos finales.

## Configuración de los Dispositivos de Red
Configuración de VLANs y Switches: En los switches, se configuraron VLANs y se asignaron los puertos a estas, utilizando comandos como switchport mode access y switchport access vlan <ID_VLAN>. Esta configuración segmenta el tráfico y asegura que cada dispositivo esté en su segmento correspondiente.

Configuración de DHCPv6 Stateful en Routers: Los routers se configuraron para actuar como servidores DHCPv6 en cada VLAN, empleando asignación Stateful para administrar el direccionamiento y las configuraciones adicionales. Esta configuración permite que los dispositivos dentro de cada VLAN obtengan automáticamente una dirección IPv6 y parámetros de red como DNS y Gateway.

Configuración del Enrutamiento entre VLANs y Dual-Stack: En los routers, se habilitó el enrutamiento entre VLANs para permitir la comunicación entre dispositivos en diferentes segmentos de red. Además, se configuró un entorno dual-stack para que cada router gestione tráfico tanto en IPv4 como en IPv6, garantizando interoperabilidad.

## Pruebas y Verificación del Funcionamiento
Pruebas de Conectividad entre VLANs: Se realizaron pruebas de conectividad entre dispositivos dentro de la misma VLAN y entre VLANs, usando ping y traceroute para validar la comunicación y la correcta segmentación.

Verificación de Servicios DHCPv6 y DHCPv4: En cada VLAN, se verificó que los dispositivos obtuvieran direcciones IP correctas mediante DHCPv6 Stateful en IPv6 y DHCP en IPv4. Los servidores DHCP fueron configurados para asignar rangos de direcciones adecuados y proporcionar la información de DNS y Gateway.

Validación de Dual-Stack y Conectividad IPv4/IPv6: Se realizaron pruebas de conectividad en ambos protocolos para confirmar que los dispositivos podían comunicarse tanto en IPv4 como en IPv6 de manera fluida. Estas pruebas incluyeron verificaciones de ping y acceso a servicios web configurados.

## Uso de DHCP Stateful (BOG)

Optamos por configurar DHCPv6 Stateful en las redes debido a las siguientes razones:

Control centralizado de la asignación de direcciones IP: DHCPv6 Stateful permite al administrador controlar y distribuir las direcciones IPv6 desde un servidor central. Esto es especialmente útil en un entorno de red donde se requiere que cada dispositivo tenga una dirección única registrada y gestionada centralmente, asegurando así una mayor consistencia y seguridad en la red.

Configuración de opciones adicionales de red: Además de la dirección IP, DHCPv6 Stateful permite configurar parámetros adicionales, como servidores DNS, el nombre de dominio, la puerta de enlace predeterminada, entre otros. Esto facilita que los dispositivos reciban configuraciones clave necesarias para su funcionamiento sin intervención manual.

Adecuado para redes con usuarios y dispositivos diversos: En un entorno como el de este laboratorio, donde se simulan diferentes VLANs para usuarios, servidores, impresoras, y otros dispositivos, DHCPv6 Stateful asegura que cada VLAN y cada dispositivo dentro de ellas obtenga configuraciones específicas. Esto ayuda a manejar la red de forma más controlada y segura, además de simplificar el acceso y la segmentación de la red.

## Uso SLAAC (MAD)

El uso de SLAAC (Stateless Address Autoconfiguration) en redes IPv6 ofrece varios beneficios clave. Primero, permite una configuración automática de direcciones IP sin la necesidad de un servidor DHCPv6, simplificando la administración de la red y reduciendo la necesidad de supervisión constante. SLAAC también facilita la escalabilidad de la red, permitiendo que los dispositivos generen sus propias direcciones basadas en el prefijo anunciado por el router, lo cual es útil en entornos con gran cantidad de dispositivos. Además, facilita el seguimiento de los dispositivos en la red, ya que cada dirección generada incluye una porción derivada de la dirección MAC del dispositivo, proporcionando una manera rápida y eficiente de identificar los dispositivos conectados. Esto resulta ideal en redes con alta movilidad o donde se requiere un monitoreo constante sin necesidad de complejas configuraciones de rastreo.


## ¿Por qué realizamos la configuración de las pools de DHCPv6 en el router en lugar de en el Multilayer Switch (MLS)?

1. Funcionalidad de Enrutamiento Centralizado: El router es el dispositivo que maneja el enrutamiento entre VLANs, lo que implica que centraliza la comunicación de red entre los diferentes segmentos. Al asignarle las funciones de servidor DHCPv6, se evita el tráfico adicional hacia el MLS y se simplifica la gestión centralizada de direcciones IP.
Con el router gestionando las pools de DHCPv6, los dispositivos en cada VLAN pueden recibir las configuraciones de IP sin que el MLS tenga que actuar como relay. Esto reduce la complejidad y la posibilidad de conflictos en la red.

2. Optimización de Recursos: En una configuración donde el router administra las pools DHCPv6, se evita la carga adicional en el MLS, permitiendo que este último se enfoque en el conmutado y la gestión del tráfico local en cada VLAN. Esto mejora el rendimiento del MLS, ya que no tiene que procesar solicitudes de DHCPv6 para cada dispositivo de la red.


3. Facilidad para Configurar Políticas de Red: Configurar las pools en el router facilita la implementación de políticas de red, como el control de acceso y las listas de control de acceso (ACLs), basadas en las direcciones IP asignadas. Esto es especialmente útil en una arquitectura donde el router actúa como el gateway predeterminado entre VLANs.
Además, se centraliza el monitoreo y la gestión de clientes conectados, lo que simplifica las auditorías de red y la resolución de problemas relacionados con DHCPv6.

4. Compatibilidad y Reducción de Problemas de SLAAC: Configurando el router como servidor DHCPv6 evita problemas con SLAAC en dispositivos que puedan autoconfigurarse sin necesidad de asignación manual. Esto asegura que cada dispositivo en las VLANs reciba una dirección IPv6 adecuada y evita conflictos con configuraciones de SLAAC no deseadas.

# Metodología y Configuración del Laboratorio

## **1. Diseño de la Topología de Red**

### **Planificación del Cableado Estructurado**
En esta fase se definieron las conexiones físicas y lógicas necesarias para montar los equipos en una topología coherente. Los dispositivos incluidos fueron routers, switches, servidores y terminales de usuario, con conexiones que emulan un ambiente de red realista y condiciones de producción. Esto asegura una base sólida para la implementación.

### **Definición de las VLANs y Segmentación de Red**
La red se segmentó mediante VLANs específicas para diferentes departamentos y dispositivos como usuarios, impresoras y servidores. Esta segmentación mejora tanto la seguridad como el control del tráfico, reduciendo la congestión y permitiendo políticas específicas por segmento.

### **Esquema de Direccionamiento IPv4 e IPv6**
Se desarrolló un esquema dual-stack para soportar la coexistencia de ambos protocolos. Para IPv6, se asignaron prefijos específicos a cada VLAN, mientras que en IPv4 se aplicaron técnicas de subneteo. Este diseño garantiza compatibilidad y escalabilidad.

---

## **2. Implementación en Cisco Packet Tracer**

### **Montaje Físico y Lógico de la Red**
En Cisco Packet Tracer, se implementaron tanto la disposición física como la lógica de los equipos planificados. Cada dispositivo fue conectado a su respectivo puerto y VLAN según los estándares definidos.

### **Configuración de Enlaces y Cableado**
Los dispositivos se conectaron usando cables directos y cruzados según los requisitos, simulando un entorno funcional. Se configuraron enlaces entre routers, switches y dispositivos finales para garantizar la comunicación.

---

## **3. Configuración de los Dispositivos de Red**

### **Configuración de VLANs y Switches**
En los switches, se asignaron puertos a VLANs específicas utilizando comandos como `switchport mode access` y `switchport access vlan <ID_VLAN>`. Esto asegura una correcta segmentación del tráfico y que los dispositivos se comuniquen en sus segmentos designados.

### **Configuración de DHCPv6 Stateful en Routers**
Los routers actuaron como servidores DHCPv6, asignando direcciones IPv6 y parámetros como DNS y Gateway a los dispositivos en cada VLAN. Esto permite una configuración automática de red, reduciendo la carga administrativa.

### **Enrutamiento entre VLANs y Dual-Stack**
Se habilitó el enrutamiento entre VLANs para permitir comunicación entre segmentos. Adicionalmente, se implementó un entorno dual-stack, asegurando que los routers gestionen tráfico IPv4 e IPv6 de manera simultánea.

---

## **4. Pruebas y Verificación del Funcionamiento**

### **Pruebas de Conectividad entre VLANs**
Se realizaron pruebas de conectividad usando `ping` y `traceroute` para verificar que los dispositivos podían comunicarse dentro de la misma VLAN y entre diferentes VLANs.

### **Verificación de Servicios DHCPv6**
En cada VLAN, se comprobó que los dispositivos obtuvieran direcciones IP correctas mediante DHCPv6. Los servidores DHCP se configuraron con rangos específicos y parámetros adicionales como DNS y Gateway.

### **Validación de Dual-Stack y Conectividad IPv4/IPv6**
Se probaron ambos protocolos asegurando que los dispositivos podían comunicarse y acceder a servicios configurados en la red.

---

## **5. Uso de DHCP Stateful (BOG)**

### **Razones para Optar por DHCPv6 Stateful**
- **Control centralizado:** Permite gestionar direcciones IPv6 desde un servidor único.
- **Configuración de opciones adicionales:** Configura parámetros clave como DNS, Gateway y nombre de dominio.
- **Adecuado para redes diversas:** Asigna configuraciones específicas por VLAN en un entorno con múltiples dispositivos y usuarios.

---

## **6. Uso de SLAAC (MAD)**

### **Beneficios de SLAAC**
- **Configuración automática:** Genera direcciones IPv6 sin un servidor DHCPv6.
- **Escalabilidad:** Útil en redes con una gran cantidad de dispositivos.
- **Rastreo simplificado:** Las direcciones incluyen porciones derivadas de la dirección MAC, facilitando el seguimiento.

---

## **7. Configuración de DHCPv6 en el Router**

### **Razones para Configurar el DHCPv6 en el Router en Lugar del MLS**
1. **Enrutamiento centralizado:** El router gestiona la comunicación entre VLANs, lo que simplifica el manejo de direcciones IP.
2. **Optimización de recursos:** Reduce la carga en el MLS, permitiendo que se enfoque en el tráfico local.
3. **Facilidad en la implementación de políticas:** El router permite aplicar ACLs y políticas basadas en direcciones IP asignadas.
4. **Compatibilidad con SLAAC:** Evita conflictos de configuración en dispositivos que utilizan SLAAC.

---

## **Conclusión**

El laboratorio implementó de manera exitosa una red dual-stack con servicios clave como DHCPv6 Stateful y SLAAC, asegurando una coexistencia eficiente de IPv4 e IPv6. Las pruebas de conectividad y servicios confirmaron el correcto funcionamiento, mientras que la segmentación y enrutamiento entre VLANs cumplieron con los objetivos de seguridad y eficiencia. La configuración en el router como servidor DHCPv6 centralizado optimizó los recursos y simplificó la gestión de la red empresarial.






