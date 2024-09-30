# Laboratorio #2 Redes y Comunicación de datos
## 1. Introducción
El internet se ha vuelto una herramienta fundamental para casi todas las empresas ya que a través de este se realizan muchas de las operaciones más importantes de la empresa, funciones tales como la información de los empleados, información de la empresa y entre otras importantes funciones y a pesar de que esta información se puede guardar en un servidor, las empresas pequeñas no cuentan con ese tipo de presupuesto, así que por esa razón y otras mas existen las redes SOHO (Small Office Home Office).

Una red SOHO se refiere a una conexión de red LAN ethernet por un cable o una combinación de conexiones por cable o inalámbricas estas redes suelen implicar a un número reducido de empleados, normalmente entre 1 y 10. Permite un flujo fluido de información y datos, lo que permite a los empleados colaborar eficazmente y acceder a recursos compartidos [1].

Comprendido lo anterior en este proyecto se encontrará el cómo se hizo y configuro una red SOHO, y como se conectó está a internet para llegar a un servidores en otro lugar, en otras palabras la configuración de una red WAN en la herramienta Cisco Packet Tracer y como se implemento el cableado estructurado, subneteo y la configuración de los dispositivos de internet.

## 2. Montaje
### 2.1 Elementos de red

![image](https://github.com/user-attachments/assets/d15c4a64-c459-4dcc-a26b-037d1ecd709f)

_Figura 1. Topología de red_

En este proyecto se utilizaron los siguientes dispositivos:

• Red SOHO
 - Nodos intermedios:
  - 3 Switch – Capa 2
  - Access Point – Capa 2
  - 1 WLC (Wireless LAN Controler) – Capa 3
  - Router – Capa 3
 - Nodos terminales:
  - 4 Desktop
  - 1 Laptop
  - 1 Tablet
  - 1 Smartphone
  - 2 Impresoras
  - 1 Servidor DHCP

![image](https://github.com/user-attachments/assets/3d392ce9-bb38-4f47-b7e0-1d61030da555)

_Figura 2. Red SOHO_

• Servers
 - Nodos intermedios:
  - 1 Switch – Capa 2
  - 1 Router - Capa 3
 - Nodos terminales: 
  - Servidor Web
  - Servidor DNS

![image](https://github.com/user-attachments/assets/980064ea-d8b0-4c4c-824d-f08a4c1e1a4c)

_Figura 3. Servers_

• Internet
 - Nodos intermedios:
  - 3 Router ISP – Capa 3 

![image](https://github.com/user-attachments/assets/cd1aa1f3-6b38-46c6-9191-25e7d584434c)

_Figura 4. Internet_

### 2.2 Sala de redes

<img width="858" alt="Screenshot 2024-09-29 at 3 29 03 PM" src="https://github.com/user-attachments/assets/ef3b5a15-4864-4cf1-a4c4-38e2c26968e8">

_Figura 5. Sala de redes_

<img width="1435" alt="Screenshot 2024-09-29 at 3 31 19 PM" src="https://github.com/user-attachments/assets/033fb741-8a41-4a87-aedc-8765bff3610e">

_Figura 6. Main Wiring Closet_

Como se puede observar en la _Figura 6. Main Wiring Closet_ los elementos que se tienen en los rack son los siguientes:

RACK 1

 • Switch Red Unisabana

 • WLC1

 • Patch panel - A

 • Patch panel - B

 • Patch panel - C

 • Router (R_SOHO)

 • Switch Intranet

 • Patch Panel Interconexión 1

RACK 2

 • Acess point (LAP)

 • Router (ISP_BOG)

 • Switch Intranet 2

 • Patch Panel interconexión 2

RACK 3

 • Servidor (DHCP Server) 

 • Router (ISP_NET)

 • Switch Intranet 3

 • Patch Panel interconexión 3

RACK 4

 • Servidor (Web Server) 

 • Router (ISP_TX)

 • Router Servers

 • Switch DMZ

 • Patch Panel interconexión 4

Cabe aclarar que no todos los dispositivos de red que están en el rack que se utilizaron

![image](https://github.com/user-attachments/assets/2313205d-aadc-45cc-82bd-c9a4f456f0d4)
![image](https://github.com/user-attachments/assets/f0f07672-adb6-4be7-a586-1fcdcd82abf5)

_Figura 7. Dispositivos y conexiones_

### 2.3 Tipología

En este proyecto se usaron tres tipos de red. El primero, son redes LAN donde una de ellas es la red SOHO, y la otra es donde están los servidores. El segundo son las redes VLAN (Virtual Local Area Network) que están dentro de la red SOHO y son 4 de ellas. Se les dio nombre de “Guest” con una ID 20 y están conectados los dispositivos PC1-4 y smarthpone, la siguiente VLAN tiene como nombre “Internal” con id 40 y tiene conectados los dispositivos PC2-4 y tablet, la otra red VLAN tiene como nombre “TI Staff” con ID 55 y tiene conectados los dispositivos server, printer y laptop.

![image](https://github.com/user-attachments/assets/d93fd559-7964-4a89-8f94-424b421ea8a8)

_Figura 8. VLANs_

Y por ultimo la tipologia WAN, que es toda la red incluyendo los ISP que simularon lo que es la red de internet
(Que redes hay(WANs, LANs, SOHO, Interntet, Servidores))

#### 2.3.1 Subneteo

Ahora necesitábamos diferentes redes para que ciertos grupos pudieran a acceder a ciertos permisos dentro de la red, pero en un caso real seria demasiado caro hacer tantas redes, asi que aquí entro el uso de las VLAN. Una VLAN es una colección de computadoras en una o varias LAN que se agrupan en un solo dominio de difusión, independientemente de su ubicación física, oh descrito de otra forma es una red LAN (o WLAN) dentro de una red LAN (o WLAN) osea una red virtual, asi que de una red LAN se pueden formar varias redes VLAN.
Se configuraron las siguientes 5 VLAN en nuestra red SOHO:

 • Guest (Invitados) VLAN ID 20
 • Internal (Interno) VLAN ID 40
 • TI Staff VLAN ID 55
 • Native (Nativa) VLAN ID 99

Como se puede intuir a partir de los nombres de cada VLAN, la VLAN Guest, esta destinada para que puedan acceder todas las personas externas a la empresa y tendrán un acceso limitado a la red. La VLAN internal esta destinado para los empleados de la empresa y por ultimo la VLAN TI Staff esta destinada para los trabajadores que se encargan del mantenimiento y manejo de la red.

En cuanto a la VLAN Native mantiene la compatibilidad con el tráfico sin etiquetar de modelos anteriores común a las situaciones de LAN antiguas. 
Ahora cada una de estas redes tenía un requerimiento de cantidad de clientes por cada red:

<img width="673" alt="Screenshot 2024-09-29 at 12 58 07 PM" src="https://github.com/user-attachments/assets/2a8f8363-1a8a-4166-9083-736b78189e0d">

_Figura 9. Tabla de subneteo_

Hay que tener en cuenta que la red es una IPv4 Clase B la cual puede asignar hasta 65534 IPv4, asi que se podían usar los espacios desde 172.19.0.0 hasta 172.19.255.255.

Una vez se tuvieron claros los requerimientos se hizo el siguiente cálculo para poder asignar los intervalos de IP a cada VLAN:

**VLANs 20 y 40:**

Lo primero que se hizo fue tomar el numero de usuarios o de IP que se requería para la red y pasarlo a binario 

1022 = 1111111110

Y como se puede observar cuando pasamos ese numero a binario se puede notar que tiene una longitud de 10 bits.

Ya que se estaba trabajando sobre una IPv4 clase B entonces se tenia la siguiente mascara de subred

255.255.0.0 = 11111111.11111111.00000000.00000000

Una vez se tuvo la mascara de subred en binario, se pudo observar que se tenia un espacio libre de 16 bits (los bits que están en 0) y ya que solo se necesitaban 10 bits los 6 bits restantes se pasaron a 1

11111111.11111111.11111100.00000000 = 255.255.252.0

Una vez se realizó ese paso se nuestra mascara de subred cambio, ahora para averiguar el tamaño de la subred se elevo dos a la cantidad de 0 en la mascara de subred, en este caso 10 y se le resto 2

(2^10)-2 = 1022

En este caso el resultado fue exactamente lo que se requería, pero no en todos los casos puede ser exacto, pero eso no es un problema ya que las IPv4 restantes se pueden dejar para un crecimiento futuro en la red.

Ahora para saber cuantas subredes del mismo tamaño se podían tener se elevo 2 al numero de 1 que se agregaron a la subred, en este caso se agregar 6 unos a la máscara de subred

2^6 = 64 subredes

El resultado obtenido fueron 64 subredes, ahora para el rango entre una subred y otra se toma el ultimo 1 de la mascará de subred y ese número se pasa a binario, el número que dé será el incremento para el cambio de una subred a otra

11111111.11111111.11111100.00000000

En, este caso el ultimo uno traducido a decimal es 4, asi que el incremento para cambiar de una subred a otra fue de 4.
Una vez claro eso, se paso a escoger los rangos de IPv4 para la VLAN 20 y 40

172.19.0.0 – 172.19.3.255

172.19.4.0 – 172.19.7.255

172.19.8.0 – 172.19.11.255

172.19.12.0 – 172.19.15.255

172.19.16.0 – 172.19.19.255

172.19.20.0 – 172.19.23.255 -> VLAN 20

.

.

.

172.19.40.0 – 172.19.43.255 -> VLAN 40

172.19.44.0 – 172.19.47.255

172.19.48.0 – 172.19.51.255

.

.

.

Ese mismo proceso se tuvo que hacer para la VLAN 55 y 99 pero en el caso de esas dos VLAN se dio un requerimiento de espacio diferente, que fue de 254 IPv4, a continuación, se mostrara el proceso que se hizo.

254 = 11111110 -> 8 Bits

Vieja mascara de subred = 255.255.0.0 = 11111111.11111111.00000000.00000000

Nueva mascara de subred = 255.255.255.0 = 11111111.11111111.11111111.00000000

Incremento para cambio de subred = 11111111.11111111.11111111.00000000

El incremento para cambiar entre subredes es de 1

Tamaño de la subred = (2^8)-2 = 254

Cantidad de subredes = 2^8 = 256 Subredes

**VLANs 55 y 99:**

Luego de ese proceso nuevamente se paso a escoger los rangos de IPv4 de la VLAN 55 y 99

172.19.0.0 – 172.19.0.255

172.19.1.0 – 172.19.1.255

172.19.2.0 – 172.19.2.255

.

.

.

172.19.55.0 – 172.19.55.255 VLAN 55

.

.

.

172.19.99.0 – 172.19.99.255 VLAN 99

Ahora, una vez terminado la designación de IP de las redes VLAN de la red SOHO se hizo el subneteo de la red de internet y la red de los servidores. Esto se hizo porque en un mismo router no puede tener más de una interfaz dentro de la misma subred, debido a que esto sería ineficiente y evitaría que cada interfaz tuviera su propio dominio broadcast, además de que el subneteo permitió disminuir el desperdicio de espacio de red, ya que tanto la red de internet como la de los servidores usan direcciones IPv4 públicas. El proceso que se llevó a cabo fue exactamente el mismo que en los ejercicios anteriores pero nuevamente el requerimiento y la red inicial cambiaron, por lo que la IPv4 y la máscara de subred también cambiaron.

**Internet 1 y 2:**

IPv4 = 11.31.8.0/24

Vieja Mascara de subred = 255.255.255.0

Aquí se requerían solamente 2 IPv4 ya que era una conexión de punto a punto entre router.

2 = 10 -> 2 Bits 

Aquí solamente se requerían dos bits de espacio

255.255.255.0 = 11111111.11111111.11111111.00000000

Nueva mascara de subred = 255.255.255.252 = 11111111.11111111.11111111.11111100

Subredes = 2^6 = 64

Tamaño de la subred = (2^2)-2 = 2 IPv4

Incremento de 4 para cambiar entre una subred y otra

Ya realizado este procedimiento ahora se procedió a escoger los rangos de IPv4.

11.31.8.0 - 11.31.8.3 -> ISP_BOG con ISP_NET

11.31.8.4 - 11.31.8.7 -> ISP_NET con ISP_BOG

11.31.8.8 - 11.31.8.11

11.31.8.12 - 11.31.8.15

.

.

.

11.31.8.252 - 11.31.8.255

Ya teniendo el subneteo del internet lo siguiente que se paso a hacer fue el subneteo a la red de servidores ya que estos también tienen una IPv4 publica siguiendo los mismos pasos.

En este caso, se requerían dos subredes: una con 4 direcciones disponibles (conexión entre R_Servers y SW_DMZ, y servidores DNS y WEB) y otra con 2 (conexión entre R_Servers y ISP_TX).

**Servers1:**

IPv4 = 161.130.4.0/24

Vieja mascara de subred = 255.255.255.0

2 = 10 -> 3 Bits

Nueva mas cara de subred = 255.255.255.252 = 11111111.11111111.11111111.11111000

Tamaño de la red = (2^3)-2 = 6 IPv4

Subredes = 2^5 = 32

Incremento de 8 para cambiar entre una subred y otra

Ya realizado este procedimiento ahora se procedió a escoger los rangos de IPv4.

161.130.4.0 - 161.130.4.7 -> R_Servers con SW_DMZ y servidores DNS y WEB

161.130.4.8 - 161.130.4.15

.

.

.

**Servers2:**

IPv4 = 161.130.4.0/24

Vieja mascara de subred = 255.255.255.0

2 = 10 -> 2 Bits

Nueva mas cara de subred = 255.255.255.252 = 11111111.11111111.11111111.11111100

Tamaño de la red = (2^2)-2 = 2 IPv4

Subredes = 2^6 = 64

Incremento de 4 para cambiar entre una subred y otra

Ya realizado este procedimiento ahora se procedió a escoger los rangos de IPv4.

161.130.4.0 - 161.130.4.3

161.130.4.4 - 161.130.4.7

.

.

.

161.130.4.252 - 161.130.4.255 -> R_Servers con ISP_TX


Una vez que se realizó el subneteo a todas las redes lo siguiente es configurar los switches para para poder hacer las VLAN y configurar el subneteo, ese procedimiento se encuentra a continuación en la sección _#3. Configuración y verificación._

#### 2.3.2 Direccionamiento

Teniendo en cuenta el subneteo realizado y la asignación de VLANs a los dispositivos en la red SOHO que se puede observar en la _Figura 2._, se procedió a hacer la asignación de direcciones IPv4, máscaras de subred, puertas de enlace predeterminadas y dirección IP del servidor DNS, a cada uno de los elementos de red de la tipología. Sin embargo, antes de hacer estas asignaciones en la simulación de Cisco Packet Tracer, se realizo una tabla de direccionamiento con toda la información, con el fin de planear con anterioridad y tener la información organizada para evitar posibles errores a la hora de configurar los dispositivos. Vale la pena aclarar que los hosts dentro de la red SOHO reciben dinámicamente toda esta información desde el servido DHCP. Por esta razón, estos dispositivos no tienen una dirección IPv4 asignada sino que tienen un mensaje como "DHCP_Server VLAN #". Aun así, las máscaras de subred, puertas de enlace predeterminadas y dirección IP del servidor DNS no cambian dentro de la misma VLAN, por lo que esas si se pueden observar en la tabla de la _Figura 10._

<img width="619" alt="Screenshot 2024-09-29 at 3 08 58 PM" src="https://github.com/user-attachments/assets/3f127ce9-6200-4edd-b837-18bad8818457">

_Figura 10. Tabla de direccionamiento_

## 3. Configuración y verificación

### 3.1 Configuración básica

Para la configuración básica, en primer lugar, para los switches y routers se siguió la lista de pasos propuesta en las notas de clase que se observa a continuación. [2]

<img width="484" alt="Screenshot 2024-09-29 at 3 51 37 PM" src="https://github.com/user-attachments/assets/214fba45-1478-43e9-9eaf-8ecbb534e8c8">

_Figura 11. Pasos para configuración básica de switches y routers_

En segundo lugar, tanto para el controlador de LAN inalámbrica, el access point y los servidores, se les asignó de manera estática sus respectivas direcciones IPv4, máscaras de subred, puertas de enlace predeterminadas y dirección IP del servidor DNS, las cuales se habían establecido anteriormente en la tabla de direccionamiento. Por último, se activo el DHCP de los hosts para que recibieran esta información de manera dinámica.

#### 3.1.1 Controlador de switches y routers

Debido a que los switches y los routers, en la vida real, no tienen una interfaz de linea de comando, para configurar estos dispositivos fue necesario utilizar un computador personal y contectarlo con un cable de consola al dispositivo. Una vez hecha la conexión, se abrió la terminal del computador, en donde se ingresaron unos comandos como los que se pueden ver a continuación para hacer las configuraciones básicas necesarias para los switches y routers. De esta manera se les asignó a los dispositivos un hostname, una contraseña de consola, una contraseña de Telnet, una contraseña de Enable, un banner y una puerta de enlace predeterminada. Así mismo, también se activaron los puertos necesarios, se le asignaron direcciones IP y máscaras de subred a los puertos de los routers y guardo la configuración. [2]

enable

config terminal

hostname "Nombre"

enable secret Cisco1

line console 0 

password Cisco1

login

line vty 0 15

password Cisco1

login

exit

banner motd #Soy el switch/router "Nombre"#

interface range fa0/1-24

no shutdown

**Para switches:**

ip default-gateway 161.130.4.1

**Para routers:**

interface Se0/0/0

no shutdown

ip address 161.130.4.1 255.255.255.248

**Guardar cambios:**

copy running-config startup-config

Esto es una idea muy general de los comandos necesarios para hacer la configuración básica de los switches y routers, sin embargo en la tarea habrá un archivo txt con los comandos más específicos. [2]

#### 3.1.2 Controlador de LAN inalámbrica y access point

Para configurar el WLC o controlador de LAN inalámbrica, se le asignó su dirección IPv4, máscara de subred, puerta de enlace predeterminada y dirección IP del servidor DNS en la sección de _management_ en la ventana de _config_ del dispositivo.

<img width="692" alt="Screenshot 2024-09-29 at 4 23 47 PM" src="https://github.com/user-attachments/assets/6961be08-e523-4540-9839-930070e7aedd">

_Figura 12. Configuración básica WLC_

El LAP o lightweight access point se configuró de manera muy similar, ingresando la puerta de enlace predeterminada en la sección de _Global settings_ de la ventana de _config_, y la dirección IPv4 y máscara de subred en la sección de _Interface GigabitEthernet0_ en la ventana de _config_.

<img width="692" alt="Screenshot 2024-09-29 at 4 28 31 PM" src="https://github.com/user-attachments/assets/439ab2dd-5bb9-4335-b3d8-82851f42e4e0">

_Figura 13. Asignación de puerta de enlace predeterminada LAP_

<img width="687" alt="Screenshot 2024-09-29 at 4 29 25 PM" src="https://github.com/user-attachments/assets/4661438d-52fb-40a8-a25d-97fdd0fb0522">

_Figura 14. Asignación de IP y máscara de subred LAP_

#### 3.1.3 Servidores

La configuración básica de los servidores de DHCP, DNS y web, se realizó de manera muy similar a la del LAP. Se asignó la puerta de enlace predeterminada en la sección de _Global settings_ de la ventana de _config_, y la dirección IPv4 y máscara de subred en la sección de _Interface FastEthernet0_ en la ventana de _config_.

<img width="691" alt="Screenshot 2024-09-29 at 4 32 37 PM" src="https://github.com/user-attachments/assets/c5310079-40fc-41b4-9d8a-6f9559c591e4">

_Figura 15. Asignación de puerta de enlace predeterminada servidor DHCP_

<img width="693" alt="Screenshot 2024-09-29 at 4 32 50 PM" src="https://github.com/user-attachments/assets/605b5df0-adbb-4c86-9098-7640b4fd6316">

_Figura 16. Asignación de IP y máscara de subred servidor DHCP_

<img width="694" alt="Screenshot 2024-09-29 at 4 34 31 PM" src="https://github.com/user-attachments/assets/94a5a4e9-ede8-48de-bfb1-bc054b73e07a">

_Figura 17. Asignación de puerta de enlace predeterminada servidor DNS_

<img width="697" alt="Screenshot 2024-09-29 at 4 34 42 PM" src="https://github.com/user-attachments/assets/ca9b9b93-6284-43ed-a8ca-d7cf35c37f1b">

_Figura 18. Asignación de puerta de enlace predeterminada servidor DNS_

<img width="693" alt="Screenshot 2024-09-29 at 4 37 01 PM" src="https://github.com/user-attachments/assets/0431b637-6485-4ebc-b36e-1b892bf557fe">

_Figura 19. Asignación de puerta de enlace predeterminada servidor web_

<img width="684" alt="Screenshot 2024-09-29 at 4 37 29 PM" src="https://github.com/user-attachments/assets/eaeaad34-a4f6-434d-ba06-fc1e94764d42">

_Figura 20. Asignación de puerta de enlace predeterminada servidor web_

#### 3.1.4 Hosts

Debido a que a los hosts que se encuentran dentro de la red SOHO se les asignó dinámicamente la dirección IPv4, máscara de subred, puerta de enlace predeterminada y dirección IP del servidor DNS. Gracias a esto, la configuración básica de los hosts consistió simplemente en activar el DHCP en la aplicación de _IP Configuration_ que se encuentra en el desktop de cada uno de los dispositivos.

<img width="692" alt="Screenshot 2024-09-29 at 4 45 35 PM" src="https://github.com/user-attachments/assets/49ed769b-b185-4021-9a4c-42556018bc7f">

_Figura 21. Activación DHCP hosts_

Para las impresoras, sin embargo, debido a que no tienen una pestaña de desktop, el DHCP se les activó en la ventana de _config_ en la sección de _Global settings_.

<img width="694" alt="Screenshot 2024-09-29 at 4 48 20 PM" src="https://github.com/user-attachments/assets/967ce35e-e8b8-45b8-96c8-b78e93a85084">

_Figura 22. Activación DHCP impresoras_

### 3.2 Configuración avanzada y creación de VLANs

#### 3.2.1 Configuración avanzada controlador de LAN inalámbrica y access point

Para configurar el WLC se tuvo que acceder a la dirección IPv4 del dispositivo desde un computador e iniciar sesión con el usuario admin y la contraseña Cisco1. De esta manera se puede acceder a la herramienta de configuración avanzada del WLC. Estando dentro de la herramienta, el primer paso fue crear las 3 VLANs a las que se iban a conectar la tablet, la laptop y el celular (VLAN20, VLAN40 y VLAN55). Esto se hizo ingresando a la sección _Interfaces_ en la ventana de _Controller_. Ahí se crearon 3 interfaces nuevas a las que se les asignó el identificador de VLAN, la dirección IP, la máscara de subred y la puerta de enlace predeterminada de la VLAN, y la dirección IP del servidor DHCP. [5]

Después de haber creado las VLANs, se abrió la sección _WLANs_ de la ventana con el mismo nombre y se crearon 3 WLANs, una por VLAN. El proceso de la creación de WLANs consistió, primero, en asignarle un nombre de perfil y un SSID, así mismo como poner el estado de la WLAN en habilitado. Después, se seleccionó como la interfaz una de las VLANs que se crearon anteriormente y se habilitó el _FlexConnect_. Finalmente, se activó la seguridad de capa 2 tipo WPA2-PSK, se configuró como clave o _pre-shared key_ "Holamundo" y se guardo cada una de las WLANs.

Habiendo hecho este procedimiento, la tablet, la laptop y el celular, finalmente, se pudieron conectar exitosamente a las WLANs respectivas según la VLAN a la que pertenecía el dispositivo.

<img width="269" alt="Screenshot 2024-09-29 at 6 53 52 PM" src="https://github.com/user-attachments/assets/8a279616-b822-41d6-9777-c81a625a3252">

_Figura 23. Conexiones al LAP_

#### 3.2.2 Configuración avanzada servidor DHCP

La configuración avanzada del servidor DHCP se hizo, inicialmente, habilitando el servicio de DHCP en la ventana de _Services_ y deshabilitando todos los demás. Una vez habilitado el servicio, se crearon 3 server pools, una para cada una de las VLANs a las que se conectan los hosts (20, 40 y 55). En la siguiente imagen se puede observar la interfaz en donde se configuro el DHCP y la tabla con los 3 pools. [6]

<img width="996" alt="Screenshot 2024-09-29 at 7 03 23 PM" src="https://github.com/user-attachments/assets/22126b4e-fd6f-47be-a122-42fa7eb3346b">

_Figura 24. Configuración avanzada servidor DHCP_

Vale la pena aclarar, que el servicio que provee el servidor DHCP solo fue utilizado por los hosts dentro de la red SOHO.

#### 3.2.3 Configuración avanzada servidor DNS y servidor web

Por un lado, para configurar el servidor DNS, se desactivaron todos los servicios en la ventana de _Services_ excepto por el servicio de DNS. En la sección de DNS se creó un _A Record_ con la dirección IPv4 del servidor web y el nombre de la página web lfcz.net.

<img width="693" alt="Screenshot 2024-09-29 at 7 13 25 PM" src="https://github.com/user-attachments/assets/db69b299-3a1f-4f83-b271-c8c7346ae9b5">

_Figura 25. Configuración avanzada servidor DNS_

Por otro lado, en el servidor web solo se dejo activado el servicio de http, en el cual se ingresó el archivo html de la página web lfcz.net, como se puede ver en las siguientes imágenes.

<img width="697" alt="Screenshot 2024-09-29 at 7 16 25 PM" src="https://github.com/user-attachments/assets/8b659556-31dd-42ee-b806-7b4c1a17fd01">

_Figura 26. Configuración avanzada servidor web_

<img width="695" alt="Screenshot 2024-09-29 at 7 18 45 PM" src="https://github.com/user-attachments/assets/378119ab-35e2-4827-867e-241ed98c6e70">

_Figura 27. Sitio web lfcz.net_

#### 3.2.4 Configuración avanzada switches

La configuración avanzada de los switches consistió en crear las VLANs 20, 40, 55 y 99, y asignarle algunos puertos a cada una. Esto fue posible con unos comandos como los que se pueden ver a continuación, sin embargo, vale la pena aclarar que la VLAN 99 al ser una VLAN troncal, no se le asigna directamente a puertos sino que, a los puertos que utilicen esa misma VLAN se les configura como puertos troncales. [8]

vlan 20

name Guest

vlan 99

name troncal

exit

interface range fa0/6-10

switchport access vlan 20

interface vlan 99

ip address 172.19.99.2 255.255.255.0 

no shutdown

<img width="693" alt="Screenshot 2024-09-29 at 7 24 29 PM" src="https://github.com/user-attachments/assets/dec1805f-0f26-4893-ab59-c40a7239556d">

_Figura 28. Switch 1 configurado_

Además, también se activo el protocolo Per VLAN Rapid Spanning Tree en los switches 1, 2 y 3 para evitar que se formaran bucles en la red a la hora de los switches comunicarse entre sí. Para activar el protocolo se utilizaron los siguientes comandos. [8]

spanning-tree mode rapid-pvst

spanning-tree 20-99

#### 3.2.5 Configuración avanzada routers (NAT y EIGRP)

Para la traducción de direcciones IPv4 públicas a privadas y vice versa, se utilizaron dos métodos: NAT estático y PAT. El NAT estático se utilizó para la red de los servidores, ya que estos servidores necesitaban una dirección pública fija debido a debía ser posible posible acceder a ellos desde el exterior y si la dirección IP siempre esta cambiando es más difícil poder acceder. El nat estático se configuró declarando el puerto Fa0/0 del router R_Servers con interno (con el comando ip nat inside) y el puerto Serial0/0/0 como externo (con el comando ip nat outside). [9]

Por otro lado, para la red SOHO se utilizó PAT o NAT sobrecargado, debido a que este tipo de traducción es más eficiente y gasta menos IPs públicas gracias a que permite que varios dispositivos utilicen una misma dirección IP pública dividiéndola por puertos. Se escogió este tipo de traducción porque dentro de la red SOHO hay varios dispositivos que necesitan acceder simultáneamente al internet. Esto se configuró con comandos como los que se pueden ver a continuación. 

acces-list 1 permit 172.19.0.0 0.0.255.255

ip nat inside source list 1 interface Se0/0/0 overload

inter Se0/0/0

ip nat outside

inter fa0/1

ip nat inside

end

Además de la traducción de direcciones, también fue necesario seleccionar y activar un protocolo de enrutamiento entre OSPF y EIGRP. Para el caso de este laboratorio se eligió el protocolo EIGRP debido a que no es una red extremadamente grande y tampoco esta en crecimiento. Además, este protocolo es un poco más fácil de configurar y manejar, y converge rápidamente. La configuración de este protocolo en los routers se hizo con comandos como los siguientes: [10]

router eigrp 1

network 172.19.0.0 0.0.255.255

network 200.190.3.0 0.0.0.255

no auto-summary

### 3.3 Verificación

#### 3.3.1 Switches y routers

Para hacer una verificación general de la configuración de los routers y switches, nuevamente se conecto un computador por consola a los dispositivos y dentro de la terminal se utilizó el comando _show running-config_, el cual mostró los siguientes resultados.

<img width="388" alt="Screenshot 2024-09-29 at 8 32 38 PM" src="https://github.com/user-attachments/assets/51406141-0d42-45ab-abf0-95d7f0221710">

_Figura 29. Verificación información de direccionamiento switch_

<img width="594" alt="Screenshot 2024-09-29 at 8 34 57 PM" src="https://github.com/user-attachments/assets/c7f8b57c-35ef-491f-b41d-b33f44a24cb5">

_Figura 30. Verificación información de direccionamiento router_

Estos resultados se compararon con la tabla de direccionamiento para hacer la verificación de que todo estuviera correcto.

#### 3.3.2 Verificación DHCP

La verificación del protocolo DHCP se hizo revisando detalladamente la configuración IP de cada uno de los dispositivos utilizaban ese servicio. Se revisó que la VLAN de cada nodo terminal coincidiera con su dirección IP, máscara de subred, puerta de enlace predeterminada y dirección del servidor DNS.

<img width="676" alt="Screenshot 2024-09-29 at 8 42 36 PM" src="https://github.com/user-attachments/assets/dcdf47a5-bb1d-4d12-8d36-c8b1c0a36eb2">

_Figura 31. Verificación información de direccionamiento nodos terminales_

#### 3.3.3 Asignación de VLANs

Para verificar que la asignación de VLANs fuera correcta se utilizó el comando _show vlan brief_ en cada uno de los switches de la red SOHO y se comparó la respuesta de este comando tanto con la tabla de direccionamiento como con la tabla de asignación de VLANs de la _Figura 2._ Además, también se verificó que en cada server pool del servidor DHCP tuviera la información correcta para su respectiva VLAN.

<img width="409" alt="Screenshot 2024-09-29 at 8 53 29 PM" src="https://github.com/user-attachments/assets/ba14c6f1-1519-4de4-b27c-22a309603930">

_Figura 32. Verificación asignación de VLANs_

<img width="745" alt="Screenshot 2024-09-29 at 8 56 47 PM" src="https://github.com/user-attachments/assets/f837a246-ad72-4997-b03f-b6928eaf9ef8">

_Figura 33. Verificación asignación de VLANs en servidor DHCP_

#### 3.3.4 Conectividad VLANs

Primero que todo, se verificó que los dispositivos dentro de una misma VLAN se pudieran comunicar entre sí. Esta verificación se realizó utilizando el el comando TCP/IP _ping_, como se puede ver a continuación.

<img width="690" alt="Screenshot 2024-09-29 at 9 12 43 PM" src="https://github.com/user-attachments/assets/6015ba7b-d8d8-418d-8627-5c90dcf5deab">

_Figura 34. Verificación conectividad dentro de la misma VLAN_

Como se puede observar en la imagen, no hubo perdidas a la hora de mandar paquetes entre la PC1 y la PC3, por lo que se comprobó que hay conectividad.

En segundo lugar, también se utilizó el mismo comando _ping_ para verificar que hubiera conectividad entre VLANs diferentes. Además, al verificar la conectividad entre dos VLANs, también se comprobó si tienen acceso a su puerta de enlace predeterminada, ya que los paquetes tuvieron que haber pasado por ahí para salir de una VLAN y entrar a la otra. El resultado de este proceso se puede observar en la siguiente imagen.

<img width="689" alt="Screenshot 2024-09-29 at 9 18 45 PM" src="https://github.com/user-attachments/assets/2af8a91c-4d10-435e-ab8f-5103ffd3caba">

_Figura 35. Verificación conectividad diferentes VLANs_

Nuevamente se pudo observar que los paquetes llegaron de un dispositivo a otro (PC1 y PC4), lo que permitió comprobar que que hay conectividad entre VLANs y a sus respectivas puertas de enlace.

#### 3.3.5 Protocolo STP

Para verificar que el protocolo STP estuviera configurado, se utilizó el comando _show spanning-tree_ en los switches de la red SOHO, el cual da como resultado algo como lo que se puede ver en la siguiente imagen.

<img width="692" alt="Screenshot 2024-09-29 at 9 29 46 PM" src="https://github.com/user-attachments/assets/25a6b170-0dfb-4a5a-bee4-9ba8e2ea3a72">

_Figura 36. Verificación protocolo STP_

Esto permitió hacer la confirmación de que el protocolo STP efectivamente estaba configurado, pero además, mostró cual switch que fue asignado como puente raíz. Debido a que en la verificación que se realizó con el switch 1 salió el mensaje "This bridge is the root", se pudo saber que el switch SW1_Intranet fue asignado como puente raíz.

#### 3.3.6 Telnet de PC a switches y router R_SOHO

Finalmente, la última verificación que se hizo fue comprobar si era posible hacer Telnet desde una de las PCs hasta todos los switches y routers de la red SOHO. Para esto se utilizó el comando TCP/IP Telnet seguido de cada una de las direcciones IP de los switches y routers, y el resultado fue satisfactorio como se puede observar en la siguiente imagen.

<img width="279" alt="Screenshot 2024-09-29 at 9 45 08 PM" src="https://github.com/user-attachments/assets/e89d47a8-2623-4ac9-b615-2dafab982415">

_Figura 37. Verificación Telnet_

## 4. Resultados y análisis

Como se pudo notar en la sección anterior la comunicación entre la red SOHO y la red de servidores fue exitosa, y para confirmar una vez más esto se envió un PDU desde el PC 3 hacia el servidor web, y lo que hace esto es enviar el PDU a todos los dispositivos dentro de la red.

![image](https://github.com/user-attachments/assets/8015fe19-ee7b-46a1-b1b2-84cf4193f21c)

_Figura 38. Tabla PDU_

Al momento de cambiar de red VLAN el PDU fue enviado al router de la red para ser redirigido a otra VLAN dentro de la red SOHO

![image](https://github.com/user-attachments/assets/f6f998f2-205d-4395-bfaf-cc2efe98d704)

_Figura 39. Tabla PDU 2_

Una vez que termina de enviar el PDU a todos los dispositivos de la red y que estos rechazen el PDU el PDU saldrá de la red, y aquí sucedió la traducción de IPv4 privada a pública.

![image](https://github.com/user-attachments/assets/52de7d9b-6956-4e93-beff-8e82836d60e8)

_Figura 40. IPv4 Publica_

Una vez traducida la IPv4 el PDU saltara de router en router en la red de internet para llegar a la red de servidores

![image](https://github.com/user-attachments/assets/4341ef24-e00d-492a-a939-cdc54c371181)

_Figura 41. PDU en la red_

Una vez que entra a la red de servidores el PDU fue enviado directamente al servidor web donde es recibido exitosamente

![image](https://github.com/user-attachments/assets/cb785884-b819-46f1-bea5-e71d06ba4166)

_Figura 42. PDU recibido por servidor web_

![image](https://github.com/user-attachments/assets/8ae41da2-1673-429f-8336-9715ab48b54a)

_Figura 43. PDU desempaquetado_

Una vez que el servidor web recibió el PDU, lo devolvió nuevamente y a la red SOHO mediante la red de internet y una vez que llego a la red SOHO el PDU inunda a toda la red, pero solamente es recibido por PC3 quien inicialmente envió el PDU

![image](https://github.com/user-attachments/assets/4644f0ce-9ffb-45dc-b682-7d99fb03bc2f)

_Figura 44. PDU recibida por PC3_

## 5. Conclusiones, retos y recomendaciones

En este se enfocaba en dos principales objetivos, construir una red SOHO y VLAN por medio del subneteo y comunicar la red SOHO con la red de servidores convirtiendo la IPv4 privada de la red SOHO a una IPv4 Publica por medio de NAT.

El objetivo propuesto se alcanzó exitosamente ya que la red SOHO se pudo comunicar con la red de Servidores y a la hora de comunicarse la red SOHO con la red de servidores la IPv4 Privada de servidores es traducida con NAT a una red pública antes de salir de la red SOHO.

Algunos retos técnicos que se presentaron a la hora de realizar este laboratorio fueron en el Subneteo a la hora de asignar los rangos, este problema se identificó ya que algunos dispositivos no se podían comunicar con la red de servidores, una vez identificado este problema se procedió a elegir otro rango de IPv4.

A pesar de algunos problemas técnicos a la hora de la elaboración de este el equipo logro de manera satisfactoria el cometido.

## Referencias
[1] Howard. “Construyendo una red SOHO robusta: dispositivos esenciales y guía de configuración | Comunidad FS”. Knowledge. Accedido el 25 de septiembre de 2024. [En línea]. Disponible: https://community.fs.com/es/article/what-is-a-small-office-home-office-soho-network-and-how-to-set-up-one.html

[2] J. M. Aranda, "Lecture#3-Part-2", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[3] VEYHURDAM Training. How to Setup Cisco WLC 3504 on Packet Tracer. (20 de agosto de 2020). Accedido el 29 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=AHgIiFax9t4

[4] Dhulfiqar Zoltan. (CCNP ENCOR v8) 20.2.1 Packet Tracer - Configure a Basic WLAN on the WLC. (21 de julio de 2021). Accedido el 29 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=DXe4WymPApI

[5] Keith Barker - The OG of IT. Cisco Wireless LAN Controller (WLC) Interface Groups. (1 de agosto de 2020). Accedido el 29 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=BYL5Ud8ABvM

[6] Network for you. DHCP Lab for Multiple VLAN in Packet Tracer | Networkforyou | CCNA 200-301. (28 de agosto de 2022). Accedido el 30 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=FvNVaEJc1xo

[7] Expertvision. Simulating HTTP and DNS Server using Cisco Packet Tracer. (16 de marzo de 2022). Accedido el 30 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=rwdskbgypuo

[8] CURSO CCNA CISCO. Per Vlan Spanning-Tree (PVST+) Secrets of Solution for Packet PVST 3.3.2.2. (12 de octubre de 2023). Accedido el 30 de septiembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=S_jacYYvoiE

[9] “CCNA 3 v7.0 Curriculum: Module 6 - NAT for IPv4”. ITExamAnswers.net. Accedido el 30 de septiembre de 2024. [En línea]. Disponible: https://itexamanswers.net/ccna-3-v7-0-curriculum-module-6-nat-for-ipv4.html

[10]“EIGRP vs OSPF: Which Routing Protocol Is Best For Your Network?” NetSecCloud - Premium Network & Cloud Security Courses Online. Accedido el 30 de septiembre de 2024. [En línea]. Disponible: https://netseccloud.com/eigrp-vs-ospf#:~:text=EIGRP%20offers%20speed%20and%20simplicity,best%20fits%20your%20network's%20needs.

[11] “Uso de telnet para probar puertos abiertos”. Acronis. Accedido el 30 de septiembre de 2024. [En línea]. Disponible: [https://www.acronis.com/es-mx/blog/posts/telnet/#:~:text=La%20herramienta%20Telnet%20permite%20el,a%20través%20de%20un%20teclado.]