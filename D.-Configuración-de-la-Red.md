Configuración: 
La configuración de la red implicó realizar las siguientes tareas:
	
1. Configuración de Routers:
	
> > R_SOHO: Se realizó la configuración básica, como cambios en el nombre, contraseñas, y acceso por telnet.. Además, se le configuraron las interfaces fa0/0.20, fa0/0.40, fa0/0.55 y fa0/0.99 con encapsulación dot1q para poder usar el enlace troncal con SW1_Intranet. Su conexión con el internet se realizó a través del cable serial 0/2/0 con dirección IP 200.190.5.2/24. Además, se le configuró los servicios NAT, y de usar un servidor DHCP de ayuda.
	ISP_BOG, ISP_NET, ISP_TX y R_Servers: Todos estos, además de R_SOHO, se configuraron con el protocolo de enrutamiento OSPF.
	
2. Configuración de Switches:
	
> > Se realizó la configuración básica, como cambios en los nombres, contraseñas, y acceso por telnet.
	
3. VLANs: Se configuraron varias VLANs en los switches para segmentar la red. Las VLANs definidas son:
	
> - VLAN 99: Nativa (Gestión)
> - VLAN 20: Guest
> - VLAN 40: Internal
> - VLAN 55: Servidores, Staff (TI)
	
4. Configuración del Servidor DHCP:
	
> > Se configuró un servidor DHCP que asigna dinámicamente direcciones IP a los dispositivos en las diferentes VLANs. Esto reduce la necesidad de asignar manualmente las direcciones IP y su información (puerta de enlace, máscara de subred y servidor DNS) y permite una administración más eficiente de la red.
	
5. Configuración del Servidor DNS:
	
> > El servidor DNS fue configurado para resolver el nombre de dominio apjervc.net con la IP de servidor Web 161.130.6.131/25, de forma que los usuarios pudieran acceder a servicios en la red mediante nombres amigables en lugar de direcciones IP.
	
6. Configuración del Servidor Web:
	
> > El Servidor Web fue configurado para proporcionar contenido accesible a los usuarios de la red. Se verificó que los PCs y dispositivos móviles pudieran acceder a este servidor a través de navegadores web.
	
7. Controlador WLC (Wireless LAN Controller):
	
> > Se configuró un controlador WLC para gestionar los puntos de acceso inalámbricos y permitir la conexión de dispositivos móviles a la red. El WLC proporciona un control centralizado de las conexiones inalámbricas, lo que facilita la administración de la red.














