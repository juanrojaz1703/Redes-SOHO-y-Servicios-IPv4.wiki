1. ¿Se requiere asignación dinámica y/o estática?,¿Dónde?
> > Se requiere tanto asignación dinámica cómo estática. Por ejemplo, en las interfaces de la VLAN nativa 99 se requiere siempre asignación estática, ya que así será más sencillo el manejo de la red, y se podrá acceder fácilmente a direcciones como el default gateway de la vlan 99, las interfaces de vlan de los switches, y el WLC y el LAP, que necesitan siempre tener la misma dirección.
> > Así, el servicio de DHCP se configura desde el servidor local DHCP, creando pools de direcciones IP para las VLANs 20, 40 y 55, conteniendo la información de default gateway, el servidor DNS con IP estática 161.130.6.130/25, y la máscara de subred correspondiente. Sin embargo, también se debe configurar desde las subinterfaces del router R_SOHO con el comando ip helper-address 172.21.55.254, para que siempre los paquetes DHCP que lleguen a estas interfaces puedan saber que la asignación ocurre desde el servidor DHCP, y no desde el router.

> > > ![image](https://github.com/user-attachments/assets/be1490f7-26c4-4906-b4a2-4d3192f36cd6)

2. ¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos?, ¿En qué terminales se deben configurar los servicios requeridos?
> > La traducción de direcciones se realizó por puertos, ya que todas las direcciones que tienen que acceder en algún momento afuera de la red son los nodos terminales, y al ser tantos, es más eficiente realizar la traducción por puertos. El servicio NAT se configura en el router R_SOHO, ya que este es el que cambia de direcciones IP privadas (172.21.0.0/16) a públicas (200.190.5.0/24). Así, se configuran las subinterfaces de R_SOHO con el comando ip nat inside, y la interfaz serial 0/2/0 con ip 200.190.5.2/24 con una lista de acceso de la red 172.21.0.0/16 y el comando ip nat outside

> > > ![image](https://github.com/user-attachments/assets/ac390419-13d2-4578-9f89-2e6adb791d1c)

> > > ![image](https://github.com/user-attachments/assets/99f9693f-407a-4db3-b445-07493ddd31a6)

> > ![image](https://github.com/user-attachments/assets/ee31bc78-7c14-4422-be2c-f5ca8289b7b6)

3. ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas?,¿Por qué?
> > Los dispositivos terminales tienen conectividad con su puerta de enlace, ya que los switches están configurados con tener distintos puertos para las distintas VLANs. Por ejemplo, el PC1 está conectado a fa0/6 del Switch 2, la cual fue configurada para ser un puerto de acceso a la VLAN 20. Por eso, PC1 puede recibir la información de IP desde el servidor DHCP (incluyendo su puerta de enlace). Luego, para acceder a esta, envía un mensaje ARP Request broadcast para hallar la dirección física de la puerta de enlace (ya que ya tiene la IP). Con la dirección física, ya se puede conectar directamente a la puerta de enlace, por medio de los enlaces troncales y la configuración en el router del encapsulamiento dot1q.
> > También hay conectividad entre PCs de VLAN distintas, ya que primero se conectan a la puerta de enlace. Luego, con la tabla ARP del router y la tabla de enrutamiento, se si existe una red hacia esa IP (tabla de enrutamiento) y cual es al dirección física de esa IP (tabla ARP). Así, a través de los enlaces troncales y el encapsulamiento dot1q se puede usar el enrutamiento entre VLANs

> > > ![image](https://github.com/user-attachments/assets/cace4954-e224-47b2-827d-37a20d3eb25a)

4. Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.
> > EL Switch que fue asignado como puente raíz fue el SW1_Intranet, como es ve en la imagen, ya que es el conectado mediante fa0/1. Este fue elegido como el puente raíz ya que, al todos tener la misma prioridad por defecto de 32769, se escoge el de menor dirección MAC, que en este caso es la dirección 0001.4217.5157 de la interfaz de VLAN 99 (La nativa) del switch 1.

> > > ![image](https://github.com/user-attachments/assets/2a884c00-3505-4cc6-ad51-85264f570ab6)
 
5. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)?
> > Se deben configurar en las interfaces conectadas a cada una de las redes que se crearon. Esto es, siendo la mayoría seriales, menos el fa0/0 de R_SOHO a la red local y el fa0/0 de R_Servers a la red de servidores.

> > > ![image](https://github.com/user-attachments/assets/2cd684c5-5de8-4e3a-b61a-5df4a70dba21)

> > > ![image](https://github.com/user-attachments/assets/ba1fe650-57f8-4199-a813-2b30d484ffd5)








