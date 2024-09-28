# Laboratorio #2 Redes y Comunicación de datos
## 1. Introducción
El internet se ha vuelto una herramienta fundamental para casi todas las empresas ya que a través de este se realizan muchas de las operaciones más importantes de la empresa, funciones tales como la información de los empleados, información de la empresa y entre otras importantes funciones y a pesar de que esta información se puede guardar en un servidor, las empresas pequeñas no cuentan con ese tipo de presupuesto, así que por esa razón y otras mas existen las redes SOHO (Small Office Home Office).

Una red SOHO se refiere a una conexión de red LAN ethernet por un cable o una combinación de conexiones por cable o inalámbricas estas redes suelen implicar a un número reducido de empleados, normalmente entre 1 y 10. Permite un flujo fluido de información y datos, lo que permite a los empleados colaborar eficazmente y acceder a recursos compartidos.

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

(Foto de la tipología que nos dio el profesor. Cuales solo dispositivos de capa 2, capa 3, etc. Cuales dispositivos son nodos intermedios y cuales terminales. Dentro de que red estan los dispositivos (unos routers pertenecen a 2: por ejemplo ISP_BOG esta en la red de internet y en la wan).) 

### 2.2 Sala de redes
(Que hay en cada rack. Como estan conectados entre si los patchPannels de interconexion. Imagen de racks y de la sala)

### 2.3 Tipología

En este proyecto se usaron tres tipos de red. El primero, son redes LAN donde una de ellas es la red SOHO, y la otra es donde están los servidores. El segundo son las redes VLAN (Virtual Local Area Network) que están dentro de la red SOHO y son 4 de ellas. Se les dio nombre de “Guest” con una ID 20 y están conectados los dispositivos PC1-4 y smarthpone, la siguiente VLAN tiene como nombre “Internal” con id 40 y tiene conectados los dispositivos PC2-4 y tablet, la otra red VLAN tiene como nombre “TI Staff” con ID 55 y tiene conectados los dispositivos server, printer y laptop.

![image](https://github.com/user-attachments/assets/d93fd559-7964-4a89-8f94-424b421ea8a8)

_Figura 5. VLANs_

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

![Imagen de WhatsApp 2024-09-28 a las 11 11 02_810bfd41](https://github.com/user-attachments/assets/b2c938fd-c703-4d0a-8a05-777bc740df73)

_Figura.6 Tablan de Subneteo_

Hay que tener en cuenta que la red es una IPv4 Clase B la cual puede asignar hasta 65534 IPv4, asi que se podían usar los espacios desde 172.19.0.0 hasta 172.19.255.255.
Una vez se tuvieron claros los requerimientos se hizo el siguiente calculo para poder asignar los intervalos de IP a cada VLAN:

![image](https://github.com/user-attachments/assets/3770dff3-4010-438b-b362-06a5f07ccb26)

_Figura.7 VLAN 20 y 40_

Como se puede observar en la _Figura. 6 VLAN 20 y 40_, lo primero que se hizo fue pasar la cantidad de IP requeridas a binario para saber cuántos bits ocupa en este caso ocupa 10 bits, luego con la mascara de subred la pasamos a binario, y como sabemos requerimos 10 bits de espacio en la sub red, y ya que tenemos 16 bits de espacio libre (los bits que están en 0) entonces nos sobran 6 bits, esos bits los cambiamos a unos, estos unos deben ir seguidos, ahora nuestra nueva mascara de subred es 255.255.252.0 y tendrá un incremento de 4 para cada cambio de subred como se puede ver en la _Figura. 6 VLAN 20 y 40_.

Muy bien ahora, para ver cuantas subredes se podían tener lo que se hizo fue calcular 2^6 donde 6 es el número de bits que cambiamos de 0 a 1 y el resultado de esto fue 64, asi que se pueden hacer un total de 64 subredes con 1022 IPv4 disponibles, por cierto, para calcular el espacio o número de IPv4 disponibles en la red es con tomando la cantidad de 0 que tiene la máscara de subred que en este caso son 10, asi que se hace el siguiente calculo (2^10)-2 = 1022 IPv4 disponibles.

Una vez realizado lo anterior, se hizo una lista de las IPv4 de las subredes y se optó por tomar la IPv4 172.19.20.0 – 172.19.23.255 para la VLAN 20 y la IPv4 172.19.40.0 – 172.19.43.255 para la VLAN 40.

![image](https://github.com/user-attachments/assets/43922358-216f-4258-abb2-f9c4332ccd5a)

_Figura.8 VLAN 55 y 99_

Ahora para la VLAN 55 y 99 se hizo el mismo proceso, pero con la diferencia que la máscara de subred ahora es 255.255.255.0 y el incremento es de 1 y se pueden tener hasta 256 subredes del mismo tamaño, pero aquí se tiene que tener cuidado con el incremento ya que no se puede hacer ese incremento para cambiar de subred ya que anteriormente ya se segmento el incremento en un incremento de 4 para cambiar de subred, asi que si hacemos el incremento de 1 en 1 en cada subred puede que cause un error, asi que se tuvo que escoger el rango de IPv4 dentro de los rangos anteriormente establecidos, afortunadamente los rangos que se dieron anteriormente coincidieron con la ID de las VLAN, siendo la IPv4 para la VLAN 55 172.19.55.0 - 172.19.55.255 y para la VLAN 99 172.19.99.0 - 172.19.99.255


(Procedimiento detallado de como se hizo el subneteo. Imagen de la tabla de subneteo)

#### 2.3.2 Direccionamiento
(Tabla de direccionamiento y su explicacion)

## 3. Configuración y verificación
(TODAS las configuraciones. Con las preguntas que hay en procedimiento. (FALTAN SUBTITULOS TODAVIA))

## 4. Resultados y análisis
(TODO lo que pide en el pdf con las instrucciones del laboratorio)

## 5. Retos presentados y recomendaciones
(Con respecto a aspectos tecnicos y de trabajo en equipo)

## 6. Conclusiones
(Conclusiones del laboratorio)

## Referencias
[1] Howard. “Construyendo una red SOHO robusta: dispositivos esenciales y guía de configuración | Comunidad FS”. Knowledge. Accedido el 25 de septiembre de 2024. [En línea]. Disponible: https://community.fs.com/es/article/what-is-a-small-office-home-office-soho-network-and-how-to-set-up-one.html


