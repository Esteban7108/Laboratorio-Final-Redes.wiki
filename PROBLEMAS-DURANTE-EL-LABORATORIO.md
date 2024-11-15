Al principio del laboratorio, tuvimos el problema de la configuración del MLS, al no saber configurarlo, buscamos en diversas páginas y videos que nos ayudaron a la configuración.

Después nos encontramos con problemas al momento de realizar el direccionamiento donde habíamos planeado dejar ambas redes en DHCP Stateful, sin embargo, obtenían direcciones por SLAAC o no recibian el direccionamiento de la VLan adecuada. Para solucionar eso, en el router de BOG configuramos las pools y usamos el comando `ipv6 helper address` para tener las solicitudes al servidor DHCP de esta red. En MAD, tuvimos el problema al intentar configurar las Pools en el MLS, sin embargo no se obtenía dirección, entre el equipo decidimos realizar las pools en el Router, dejando el MLS encargado solo de la comunicación entre VLANS. Después de esto, las direcciones se generaban con SLAAC, gracias a la configuración de las flags, logramos hacer que se generaran las direcciones por DHCP Stateful

En cuanto al enrutamiento, realizamos la configuración de EIGRP y OSPF, sin embargo, no era funcional, después de una revisión en la configuración, nos dimos cuenta que el problema provenía de una mala tunelización ya que se había realizado desde R1_Bog y R2_Mad además de que el túnel estaba en IPv4, debido a esto, las ACL para el SMNP no eran funcionales. Los cambios realizados fueron: 

-  Cambiar el inicio y fin del tunel, realizandolo en ISP_BOG e ISP_ESP y viceversa
-  Cambiar la IPv4 del túnel a IPv6 para el manejo de paquetes



Durante la programación del tracker, el socket fue configurado dos veces en la programación general lo que hacía que se generaran conflictos tanto en el envío y la recepción de los paquetes.

También tuvmos el problema de la necesidad de la IP del PC7 para poder realizar el seguimiento, sin embargo, este dato es estático y en algunos casos, la IP de la PC7 cambiaba debido al DHCP Stateful. Decidimos usar SLAAC ya que al estar generada cpn la MAC del dispositivo, no cambiará y recibira del DHCP el prefijo de la Vlan a la que pertenece, manteniendo la comunicación Inter e Intra Vlan de MAD y permitiendo el seguimiento en el tracker
