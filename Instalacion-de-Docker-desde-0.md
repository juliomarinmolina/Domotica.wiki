Esta docu viene de [blog de Domotica Solar](https://domotica.solar/instalar-software-gestion-domotica-y-solar-mas-facil-imposible)

[y este vídeo](https://www.youtube.com/watch?v=qINfRMpXOVQ)



# Instalar docker
curl -fsSL https://get.docker.com -o get-docker.sh  
graba el archivo get-doker desde la web

sudo sh get-docker.sh        
Ejecutamos la instalación 

sudo usermod -aG docker pi
Nos modifica los permisos de acceso para que Pi este en el grupo Docker
 
# creacion carpetas donde guardar datos 
sudo mkdir /docker
Creamos la carpeta docker 
sudo chown pi /docker
Le decimos que sea de pi
mkdir /docker/nodered
mkdir /docker/nodered/data
La carpeta de datos de nodered
Hay que reiniciar antes del próximo comando.

# instalacion nodered
docker run --name nodered -itd --restart=always -p 1880:1880 -v /docker/nodered/data:/data  nodered/node-red

comando_ejecutar_con nombre nodered_en modo terminal y que pueda verlo_Se reinicia si se reinicia la Pi_Puertos expuestos_
_el directorio /data del contenedor será docker/nodered/data de nuestra pi
_Y que la imagen que nos descarque es el de nodered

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

# ejecucion grafana 
docker run --name grafana -itd --user $(id -u) --restart=always -p 3000:3000 -v /docker/grafana/var/lib/grafana:/var/lib/grafana grafana/grafana 

# Home Assistant 
mkdir /docker/homeassistant 
mkdir /docker/homeassistant/config 
#ejecucion home assistant 
docker run --name="home-assistant" -itd --restart=always -e "TZ=Europe/Madrid" -v /docker/homeassistant/config:/config --net=host homeassistant/raspberrypi4-homeassistant:stable

# Portainer
docker run -itd -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v /docker/portainer:/data portainer/portainer-ce

Podemo lanzar portainer en el navegador
Nos pide que le demos una contraseña
Y luego le diremos que en eltorno de contenedores que vamos a usar es Doker

Y el último punto, el de Portainer tiene mucho de usabilidad [en este vídeo](https://www.youtube.com/watch?v=_vvpLnvmITg)
- min 12:46 Crear nuevos contenedores (ejemplo mosquitto) desde portatiner