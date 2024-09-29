La configuración de la red implicó realizar las siguientes tareas:
> Configuración de Routers:
> > R_IPS_BOG, R_IPS_NET y R_Servers: Estos routers fueron configurados para conectar diferentes áreas de la red y proporcionar conectividad a los servidores y la red de usuarios. Además, se configuraron rutas estáticas y se habilitó NAT para proporcionar acceso a Internet a los dispositivos.

> Configuración de Switches:
> > VLANs: Se configuraron varias VLANs en los switches para segmentar la red. Las VLANs definidas son:
> > > - VLAN 99: Gestión.
> > > - VLAN 20: Red Intranet.
> > > - VLAN 40: Red de Servidores.
> > > - VLAN 55: Red DMZ.

> Configuración del Servidor DHCP:
> > Se configuró un servidor DHCP que asigna dinámicamente direcciones IP a los dispositivos en las diferentes VLANs. Esto reduce la necesidad de asignar manualmente las direcciones IP y permite una administración más eficiente de la red.

> Configuración del Servidor DNS:
> > El servidor DNS fue configurado para resolver nombres de dominio, de forma que los usuarios pudieran acceder a servicios en la red mediante nombres amigables en lugar de direcciones IP.

> Configuración del Servidor Web:
> > El Servidor Web fue configurado para proporcionar contenido accesible a los usuarios de la red. Se verificó que los PCs y dispositivos móviles pudieran acceder a este servidor a través de navegadores web.

> Controlador WLC (Wireless LAN Controller):
> > Se configuró un controlador WLC para gestionar los puntos de acceso inalámbricos y permitir la conexión de dispositivos móviles a la red. El WLC proporciona un control centralizado de las conexiones inalámbricas, lo que facilita la administración de la red.














