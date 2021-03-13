# Activar el servicio DuckDNS
* Nos registramos en https://www.duckdns.org
* Allí seleccionamos en nombre del dominio que queramos crear para nuestra Rpi
en nuestro caso será

 `https://pipa961.duckdns.org`
*  en la sección "install" seleccionamos que la instalación que queremos es para la Pi
y nos saldrá los comandos 

`mkdir duckdns`
`cd duckdns`
`vi duck.sh`

* Creamos el directorio y el archivo que vamos a ejecuta  cada 5 min.
el comando que hay que meter dentro es

`echo url="https://www.duckdns.org/update?domains=pipa961&token=470dff74-c2d2-4bd2-925f-c7901da305b4&ip=" | curl -k -o ~/duckdns/duck.log -K -`

* Hacemos que sea ejecutable
`chmod 700 duck.sh`

* Entramos en el crontab con
`crontab -e`
* Y le metemos la ejecución del script duck.sh con 

`*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1`

(Todo esto está en la propia web de duckdns)
y la explicación [aquí](https://luiszambrana.com.ar/2020/06/13/configurar-duck-dns-en-raspberrypi/)

# Ahora necesitamos configurar la VPN
* Quizás haya que crear un redireccionamiento del puerto de VPN??? Sí el UDP 1194
* Fijar la IP de la Rpi
## Configurar PiVPN en la raspberry
Sguiisndo [este video](https://www.youtube.com/watch?v=15VjDVCISj0) y [este blog](https://www.jabenitez.com/2018/10/01/instalar-un-servidor-vpn-en-raspberry-pi-con-openvpn/)

## PiVPN

https://www.youtube.com/watch?v=15VjDVCISj0

https://www.jabenitez.com/2018/10/01/instalar-un-servidor-vpn-en-raspberry-pi-con-openvpn/

https://kvmnet.es/que-es-pivpn/

https://www.jabenitez.com/2018/10/01/instalar-un-servidor-vpn-en-raspberry-pi-con-openvpn/

He decidido seguir este
https://pimylifeup.com/raspberry-pi-vpn-server/


`curl -L https://install.pivpn.io | bash`

Hay un momento que pide un DNS pugloco y te da una lista, he seleccionado Google.
Por otro lado hay un moento que pregunta algo asi como que si los clientes usaran una IP publica on un nombre DNS DNS, le he dicho que pipa961.duckdns.org, espero que funcione.

Pencdiente crear usarios en PiVPN
`sudo pivpn add`



* Ejecutar



