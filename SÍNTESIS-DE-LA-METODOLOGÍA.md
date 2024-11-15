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

### **Enrutamiento con EIGRP y OSPF**
Para garantizar una comunicación eficiente entre las redes internas y externas, se configuraron los protocolos **EIGRPv6** y **OSPFv3**:

- **EIGRPv6:** Configurado para manejar la comunicación interna entre VLANs y dispositivos dentro de las intranets. Este protocolo fue activado en las interfaces conectadas a los segmentos de red relevantes. Su diseño permite un enrutamiento rápido y adaptable en redes internas.

- **OSPFv3:** Configurado para conectar las intranets con los ISPs y para redistribuir rutas hacia las redes externas. Se activó en las interfaces de los routers que comunican las redes internas con los ISPs.

- **Redistribución de rutas:** Se habilitó una redistribución bidireccional entre **EIGRP** y **OSPF**, garantizando que las rutas aprendidas en un protocolo sean compartidas con el otro, optimizando la interoperabilidad.

### **Implementación de IPsec y Tunneling**
Para asegurar la comunicación entre las intranets de Bogotá y Madrid, se implementaron los siguientes métodos:

- **Tunneling:** Se configuró un túnel `IPv6 over IPv4` en los routers ISP para permitir el transporte de tráfico IPv6 a través de la infraestructura IPv4 existente. Este método asegura la coexistencia de ambos protocolos mientras se utiliza la red IPv4 como base.

- **VPN IPsec:** Se habilitó IPsec para proteger los datos transmitidos entre las intranets. Se configuró con cifrado **AES** y autenticación mediante ISAKMP con claves precompartidas, asegurando la confidencialidad e integridad de los datos transmitidos. Este método garantiza que toda la información sensible viaje de forma segura.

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
## **8. Configuración del "Tracker App" y Análisis del Flujo Bidireccional**

### **Análisis del Flujo Bidireccional**
El flujo de datos comienza en **PC4** (Intranet Bogotá), donde la aplicación **"Tracker App"** genera valores aleatorios de:
- **Temperatura:** 30°C a 50°C.
- **Velocidad del reloj:** 3.5 GHz a 4.0 GHz.

Estos datos son enviados cada segundo al **Tracker Server** en la DMZ, donde la aplicación **"Tracker Replay"** los reenvía a **PC7** (Intranet Madrid). **PC7** ejecuta **"Tracker Dashboard"**, que:
- Muestra los datos en tiempo real.
- Genera alertas si:
  - Temperatura > 40°C.
  - Velocidad del reloj > 3.8 GHz.

**SLAAC** se utilizó en **PC7** para garantizar una IP fija y evitar problemas de conexión.

---

### **¿Por qué UDP?**
Se eligió UDP por:
- Transmisión rápida y continua, priorizando la velocidad.
- Baja latencia y menor sobrecarga de red.
- Tolerancia a la pérdida de paquetes, ideal para monitoreo constante.

---

### **Resumen de Configuración**
1. **PC4:** Genera datos y los envía al servidor.
2. **Tracker Server:** Reenvía los datos de **PC4** a **PC7**.
3. **PC7:** Recibe, analiza los datos y genera alertas según las condiciones.

Este diseño asegura un monitoreo eficiente en tiempo real, optimizado para la red empresarial.

## **Conclusión**

El laboratorio implementó de manera exitosa una red dual-stack que integró protocolos clave como **EIGRPv6**, **OSPFv3**, y métodos de seguridad avanzados como **IPsec** y **Tunneling**. Esta configuración permitió la coexistencia eficiente de IPv4 e IPv6, garantizando compatibilidad y escalabilidad en el entorno de red empresarial.

La segmentación mediante VLANs y el enrutamiento entre ellas lograron cumplir los objetivos de seguridad y eficiencia, mientras que la redistribución entre EIGRP y OSPF permitió una interoperabilidad fluida entre redes internas y externas. La configuración de un túnel `IPv6 over IPv4` junto con IPsec aseguró una comunicación segura y protegida entre las intranets de Bogotá y Madrid.

La solución de monitoreo remoto implementada con la **Tracker App** demostró la capacidad de la red para manejar flujos bidireccionales de datos en tiempo real, priorizando la velocidad y la baja latencia mediante el uso de **UDP**. La decisión de utilizar SLAAC en dispositivos como **PC7** y DHCPv6 Stateful en otras partes de la red permitió optimizar la estabilidad y simplificar la gestión de direcciones.

Finalmente, la configuración centralizada del router para servicios DHCPv6 y el uso de SNMP con restricciones específicas garantizaron un manejo eficiente de recursos, cumpliendo con los objetivos del laboratorio y ofreciendo una solución robusta y segura para las necesidades de la red empresarial.



