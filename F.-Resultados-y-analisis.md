1. Direcciones globales

> ![image](https://github.com/user-attachments/assets/3f371831-057b-4cc9-af6f-607326019bca)

2. Tablas de subneteo

> ![image](https://github.com/user-attachments/assets/10c6b5e5-c057-489a-8881-39aaa61f1ab9)

3. Tablas de direccionamiento de la SOHO

> ![image](https://github.com/user-attachments/assets/09780b94-efe0-45af-9b9c-a757f0717704)

2. Análisis y proceso de configuración de los servicios de red
- DHCPv4: Este servicio de red se configuro desde el servidor DHCP, creando las pools de IPs necesarias para cada VLAN de dispositivos terminales (20, 40, 55). Luego, a cada subinterfaz de las VLANs en el router se les configuro el comando ip helper-address 172.21.55.254 para que todos los paquetes de DHCP recibidos por estas (producto de los DHCP requests de los nodos terminales) fueran remitidos al servidor DHCP, y realizar correctamente el direccionamiento IPv4.
- NAT: Este servicio se configuró desde el router R_SOHO, configurando cada una de sus subinterfaces con el comando ip nat inside, para que se identifique que todos los paquetes procedentes de estas interfaces (es decir, los paquetes enviados por los distintos dispositivos desde sus VLANs) provienen de la red local. Luego, la interfaz conectada con el internet (Serial 0/2/0) se configuró con el comando ip nat outside, para que el router identifique que, si el destino es una red aparte de la access-list 1, (configurada con el comando access-list 1 permit 172.21.0.0 0.0.255.255), se realice la traducción a la IP de la interfaz serial0/2/0, que es 200.190.5.2. Además, al configurar esta interfaz con la palabra "overload" se configura para que sea NAT a través de puertos.
- DNS: Este servicio se configura desde el DNS Server, asignándole la IP del Web Server (161.130.6.131/25) a la página web apjervc.net. Para que se configure el servidor DNS para cada dispositivo terminal se configuran las pools desde el DHCP Server, colocando la dirección (161.130.6.130/25) del DNS Server. Así, cada usuario podrá acceder al contenido alojado en el Web Server tan solo ingresando el nombre del dominio, ya que el DNS Server hace la traducción.



