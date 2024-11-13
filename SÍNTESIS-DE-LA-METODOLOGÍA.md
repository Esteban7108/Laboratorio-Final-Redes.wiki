La metodología seguida en este laboratorio se organizó en diferentes etapas, abarcando desde la planificación y diseño de la topología de red, hasta la implementación y verificación de servicios en entornos IPv4 e IPv6. A continuación se describe detalladamente cada etapa:

## 1. Diseño de la Topología de Red
Planificación del Cableado Estructurado: En esta fase, se definieron las conexiones físicas y lógicas necesarias para el montaje de los equipos en una topología de red coherente. Se incluyeron dispositivos como routers, switches, servidores y terminales de usuario, con conexiones que simulan un ambiente de red realista, emulando condiciones de producción.

Definición de las VLANs y Segmentación de Red: La red se segmentó mediante la creación de VLANs específicas para diferentes departamentos y dispositivos (usuarios, impresoras, servidores, etc.). Esta segmentación permite mejorar la seguridad y el control del tráfico dentro de la red.

Esquema de Direccionamiento IPv6 e IPv4: Para este laboratorio, se desarrolló un esquema de direccionamiento dual (IPv4/IPv6), atendiendo a los requisitos de coexistencia y compatibilidad entre ambos protocolos. En IPv6, se utilizaron prefijos y subredes para cada VLAN, asegurando que cada segmento de la red tenga su propio rango de direcciones IPv6. Para IPv4, se aplicaron técnicas de subneteo con rangos específicos por VLAN.

## 2. Implementación en Cisco Packet Tracer
Montaje Físico y Lógico de la Red: En Cisco Packet Tracer, se implementaron la topología y configuraciones previamente planificadas. Esto incluyó la disposición física y lógica de los equipos y la conexión de cada dispositivo a su respectivo puerto y VLAN.

Configuración de Enlaces y Cableado de los Dispositivos: Los dispositivos fueron conectados usando cables directos y cruzados, según lo requirieran los estándares de red, para crear un entorno de prueba que simule una red funcional. Se configuraron los enlaces entre routers y switches, y entre switches y dispositivos finales.

## 3. Configuración de los Dispositivos de Red
Configuración de VLANs y Switches: En los switches, se configuraron VLANs y se asignaron los puertos a estas, utilizando comandos como switchport mode access y switchport access vlan <ID_VLAN>. Esta configuración segmenta el tráfico y asegura que cada dispositivo esté en su segmento correspondiente.

Configuración de DHCPv6 Stateful en Routers: Los routers se configuraron para actuar como servidores DHCPv6 en cada VLAN, empleando asignación Stateful para administrar el direccionamiento y las configuraciones adicionales. Esta configuración permite que los dispositivos dentro de cada VLAN obtengan automáticamente una dirección IPv6 y parámetros de red como DNS y Gateway.

Configuración del Enrutamiento entre VLANs y Dual-Stack: En los routers, se habilitó el enrutamiento entre VLANs para permitir la comunicación entre dispositivos en diferentes segmentos de red. Además, se configuró un entorno dual-stack para que cada router gestione tráfico tanto en IPv4 como en IPv6, garantizando interoperabilidad.

## 4. Pruebas y Verificación del Funcionamiento
Pruebas de Conectividad entre VLANs: Se realizaron pruebas de conectividad entre dispositivos dentro de la misma VLAN y entre VLANs, usando ping y traceroute para validar la comunicación y la correcta segmentación.

Verificación de Servicios DHCPv6 y DHCPv4: En cada VLAN, se verificó que los dispositivos obtuvieran direcciones IP correctas mediante DHCPv6 Stateful en IPv6 y DHCP en IPv4. Los servidores DHCP fueron configurados para asignar rangos de direcciones adecuados y proporcionar la información de DNS y Gateway.

Validación de Dual-Stack y Conectividad IPv4/IPv6: Se realizaron pruebas de conectividad en ambos protocolos para confirmar que los dispositivos podían comunicarse tanto en IPv4 como en IPv6 de manera fluida. Estas pruebas incluyeron verificaciones de ping y acceso a servicios web configurados.

5. Documentación del Proceso
Registro de Configuraciones: Las configuraciones de routers y switches se guardaron usando show running-config para mantener un historial detallado. Estas configuraciones documentan los comandos usados y los cambios aplicados en cada etapa.

Capturas de Pantalla y Análisis de Resultados: Se capturaron pantallas de los resultados de pruebas, configuraciones y errores detectados. Estas capturas permitieron documentar visualmente cada parte del proceso, analizar resultados y hacer ajustes en función de las pruebas realizadas.

