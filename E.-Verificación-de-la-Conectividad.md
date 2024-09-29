La verificación se realizó mediante pruebas de conectividad utilizando la herramienta de simulación de Cisco Packet Tracer. Algunas pruebas incluyeron:
- Ping entre dispositivos en diferentes VLANs para verificar la comunicación.
- Acceso a servidores (DNS, Web, DHCP) desde los PCs y dispositivos móviles.
- Verificación de direcciones IP obtenidas a través del servidor DHCP.

1. Configuración de VLANs en los Switches
> > Los switches se configuraron con varias VLANs para segmentar la red de la siguiente manera:
> > > VLAN 99: Administración. Puertos: Fa0/1-5.
> > > VLAN 20: Red Intranet. Puertos: Fa0/6-13.
> > > VLAN 40: Red de Servidores. Puertos: Fa0/14-21.
> > > VLAN 55: DMZ. Puertos: Fa0/22-24.
> >Los enlaces troncales entre los switches permitieron la correcta propagación de las VLANs entre todos los dispositivos conectados.

2. Configuración de los Routers
> Los routers fueron configurados con rutas estáticas y dinámicas para garantizar la conectividad entre las diferentes subredes de la red y la correcta transmisión de datos hacia los servidores y los dispositivos de usuario.
3. Verificación de los Servicios
> Se realizaron diversas pruebas para verificar el correcto funcionamiento de los servicios implementados:
> > Servidor DHCP: Asignación automática de direcciones IP a los PCs y dispositivos móviles. Las direcciones fueron asignadas según la VLAN a la que pertenecían los dispositivos.
> > Servidor DNS: Los PCs y otros dispositivos pudieron resolver nombres de dominio y acceder a los servicios de red.
> > Servidor Web: Todos los dispositivos pudieron acceder al servidor web configurado, probando la accesibilidad a través de direcciones IP y nombres de dominio.







