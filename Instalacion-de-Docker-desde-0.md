Esta docu viene de [blog de Domotica Solar](https://domotica.solar/instalar-software-gestion-domotica-y-solar-mas-facil-imposible)

[y este vídeo](https://www.youtube.com/watch?v=qINfRMpXOVQ)

Por si en el futuro queremos saber de Docker-compose [ver aquí p.e.](https://dev.to/ebarrioscode/que-demonios-es-docker-docker-compose-y-como-dockerizar-dotnet-core-webapi-y-sql-server-en-un-ambiente-de-desarrollo-ideal-95a)

# Instalar docker
`curl -fsSL https://get.docker.com -o get-docker.sh` descarga el archivo get-doker desde la web

`sudo sh get-docker.sh` Ejecutamos la instalación 

`sudo usermod -aG docker pi` Nos modifica los permisos de acceso para que Pi este en el grupo Docker
 
## Creacion carpetas donde guardar datos 
 
`sudo mkdir /docker`
Creamos la carpeta docker 

`sudo chown pi /docker` Le decimos que sea de pi
Hay que reiniciar antes del próximo comando.


## Algunos comando útiles. 
Para verificar que puede ejecutar los comandos de Docker sin sudo ejecute el siguiente comando que descargará una imagen de prueba, la ejecutará en un contenedor, imprimirá un mensaje "Hola desde Docker":

`docker container run hello-world` 

`docker ps` visualizaría los contenedores activos.

[De esta web](https://es.joecomp.com/how-install-use-docker-raspberry-pi) las siguientes cosas
La mayoría de las imágenes de Docker están disponibles en Docker Hub. Es un servicio de registro basado en la nube que, entre otras funcionalidades, se utiliza para mantener las imágenes de Docker en un repositorio público o privado.

Para buscar una imagen del registro de Docker Hub, use el comando de docker search . Por ejemplo, para buscar una imagen de Debian, escribiría:

`docker search debian` 

`docker stop nodered`   paramos el contenedor.

`docker start nodered`  iniciamos el contenedor.


# instalacion nodered

`mkdir /docker/nodered`

`mkdir /docker/nodered/data` La carpeta de datos de nodered.


`docker run --name nodered -itd --restart=always -p 1880:1880 -v /docker/nodered/data:/data  nodered/node-red`

**Descripción:**

`docker run --name nodered -itd...` ejecutar con nombre nodered en modo terminal y que se vea en la terminal.

`...--restart=always...` Se reinicia tb el servicio si se reinicia la Pi.

`...-p 1880:1880...` Puertos expuestos.

`-v /docker/nodered/data:/data` El directorio /data del contenedor será el directorio/docker/nodered/data de nuestra pi.

`nodered/node-red` Y que la imagen que nos descarque es el de nodered.

`docker ps` visualizaría los contenedores activos
`docker stop nodered`   paramos el contenedor
`docker start nodered`  iniciamos el contenedor


# instalacion influxdb
mkdir /docker/influxdb
mkdir /docker/influxdb/var/
mkdir /docker/influxdb/var/lib/
mkdir /docker/influxdb/var/lib/influxdb
mkdir /docker/influxdb/etc/
mkdir /docker/influxdb/etc/influxdb

#ejecucion del contenedor de influxdb para influx 2.0, solo para raspberry con sistema operativo de 64 bits
docker run --name influxdb -itd  --restart=always -p 8086:8086 -p 8083:8083 -p 2003:2003  -v /docker/influxdb/var/lib/influxdb:/var/lib/influxdb -v /docker/influxdb/etc/influxdb:/etc/influxdb influxdb

#ejecucion del contenedor de influxdb para influx 1.8, obligatorio para versiones de raspbian de 32 bits
docker run --name influxdb -itd --restart=always -p 8086:8086 -p 8083:8083 -p 2003:2003 -v /docker/influxdb/var/lib/influxdb:/var/lib/influxdb -v /docker/influxdb/etc/influxdb:/etc/influxdb influxdb:1.8

# creacion de la base de datos 
docker exec -it influxdb influx -execute 'create database MiCasa' 

# Grafana 
mkdir /docker/grafana 
mkdir /docker/grafana/var 
mkdir /docker/grafana/var/lib 
mkdir /docker/grafana/var/lib/grafana 

Si queremos hacerlo con un Stack de docker-compose [tenemos un buen ejemplo en este vídeo](https://www.youtube.com/watch?v=vq985cyrldQ&t=3s)

# ejecucion grafana 
docker run --name grafana -itd --user $(id -u) --restart=always -p 3000:3000 -v /docker/grafana/var/lib/grafana:/var/lib/grafana grafana/grafana 

# Home Assistant 
OJO SÍ hemos usado este,  Intentamos insinstalar Home Assistan Supervised (Ver siguiente punto) pero dió error y encima nos tira abajo portainer ¿Quizas pq en el vídeo de ejemplo era con una RPi 4???.

`mkdir /docker/homeassistant`

`mkdir /docker/homeassistant/config` 

# Con Comando "docker run".

Notar al final `homeassistant/raspberrypi4-homeassistant:stable` para RPi4.

Y creo que para la 3 ¿con 64bits?  `homeassistant/raspberrypi3-homeassistant`
ATENCIÓN nos ha lanzado un warning, pero parece que se ejecuta:

`WARNING: The requested image's platform (linux/arm/v7) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested`

`docker run --name="Home Assistant" -itd --restart=always -e "TZ=Europe/Madrid" -v /docker/homeassistant/config:/config --net=host homeassistant/raspberrypi3-homeassistant:stable`

# Con docker compose desde portainer (stack)
Hemos tenido que actualizar portainer-ce.
Hemos comfigurado el siguiente código de comfiguración:

`version: '3'`
`services:`
  `homeassistant:`
    `container_name: homeassistant`
    `image: homeassistant/raspberrypi4-homeassistant:stable`
    `volumes:`
      `- /docker/homeassistant/config:/config`
      `- /etc/localtime:/etc/localtime:ro`
    `restart: always`
    `privileged: true`
    `network_mode: host`

# Home Assistant Supervised (Antes HASSIO) y la tienda de plugins HACS
Instalación de Home Assistant Supervised: [Este vídeo](https://www.youtube.com/watch?v=oxQFQTyNN9o) y
los siguientes comandos que hemos copiado [de su blog](https://domotica.solar/instalar-home-assistant-supervised-con-docker-rapido-y-facil)


`sudo apt update` 

`sudo apt upgrade`

`sudo apt install -y software-properties-common apparmor-utils avahi-daemon dbus jq network-manager` 
Instalamos dependencias.

`curl -sL "https://raw.githubusercontent.com/Kanga-Who/home-assistant/master/supervised-installer.sh" > supervised-installer.sh`
con curl descargamos el script de instalación

`chmod 777 supervised-installer.sh`
le damos permisos de ejecución

`sudo ./supervised-installer.sh  -m raspberrypi4 -d /docker/hassio/`    
Ejecutamos
ojo, el comando -m raspberry4 depende de tu equipo o raspberry3
y con el -d la carpeta donde vamos a guardarlo
OJO este comando casca con el siguiente error 
`Job for docker.service failed because the control process exited with error code.`
`See "systemctl status docker.service" and "journalctl -xe" for details.`

y te deja muerto todo el docker..... quizás se soluciona aqui
https://appuals.com/cannot-connect-to-the-docker-daemon-at-unix-var-run-docker-sock/

Era por leer los Mijia Temp que craquee aqui
https://www.pacienciadigital.com/temperatura-humedad-home-assistant/

`clear`


Y la instalación de la tienda HACS: [en este video](https://www.youtube.com/watch?v=xCqtSCo5Kro) 
y los comandos desde el blog [con los comandos](https://domotica.solar/hacs-instalar-en-home-assistant-con-docker-en-5-minutos)

# Portainer
docker run -itd -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v /docker/portainer:/data portainer/portainer-ce

Si pasa mucho timepo quizás haya que relanzarlo con `docker restart portainer`

Podemo lanzar portainer en el navegador
Nos pide que le demos una contraseña
Y luego le diremos que el entorno de contenedores que vamos a usar para Doker es Socket, nos exije nombre, le hemos puesto "DockerEntornoSocket" 

Y el último punto, el de Portainer tiene mucho de usabilidad [en este vídeo](https://www.youtube.com/watch?v=_vvpLnvmITg)
- min 12:46 Crear nuevos contenedores (ejemplo mosquitto) desde portatiner

# Instalando Servidor de MQTT (Mosquito) desde Portainer:
`Add Container` -> 

`Name` -> Mosquitto

`Image` -> eclipse-mosquitto

Publicamos puertos:

`Manual network port publishing` -> 

host 1883 -> container 1883

host 9001 -> container 9001

`Restart Policy` -> Restart Allways

Por si quieremos publicar algun mensaje desde la propia Rpi necesitamos instalar el cliente de MQTT en la Pi
`sudo apt-get install mosquitto-clients`
Si queremos mandar algo:
`mosquitto_pub -h localhost -t "/raspberry/temperatura" -m "hola"`
[Esta enlace](https://domotiqueros.com/como-instalar-node-red-en-portainer/#permisosNodeRed) nos ha ha sido de ayuda.
Con portainer crea el servicio y funciona, pero no he sabido como enlazarlo con noderad para que nodered pueda leer de mqtt. Solo lo he conseguido con un stack que relaciona a ambos:
version: '3'  
services:
  mosquitto:
   image: eclipse-mosquitto:latest
   container_name: mosquitto
   restart: always
   volumes:
      - /docker/mosquitto/config:/mosquitto/config
      - /docker/mosquitto/logs:/mosquitto/log
      - /docker/mosquitto/data:/mosquitto/data
   ###networks:
   ###  - localnet
   ports:
     - 1883:1883
     - 9001:9001
   environment:
     - TZ=Europe/Madrid 
      
  node-red:
   container_name: nodered
   image: nodered/node-red
   volumes:
     - /docker/nodered/data:/data
   restart: always
   ports:
     - 1880:1880
   depends_on:  
     - mosquitto

Y además hemos tenido que crear 
/docker/mosquitto/
y el archivo: 
sudo nano /docker/mosquitto/config/mosquitto.conf
con el siguiente texto:

persistence true
persistence_location /mosquitto/data/
listener 1883
allow_anonymous true

pa si no mqtt no acepta entradas anonimas



Desinstalar Docker.
https://docs.docker.com/engine/install/ubuntu/#uninstall-docker-engine