Siguiendo principalmente [este video "del suizo"](https://youtu.be/a6mjt8tWUws) que lo que hace es instalar IOTstack 
Aunque el proyecto salió de [IOTstack](https://github.com/gcgarner/IOTstack/wiki)
https://github.com/gcgarner/IOTstack/wiki/Getting-Started

Él se ha clonado el proyecto y parece que lo tiene algo más actualizado.
Seguimos mejor [con su manual.](https://sensorsiot.github.io/IOTstack/Getting-Started/)

Por diversas razones al final hemos probado de la forma automática y la manual
## Instalación Manual

Ejecutaremos los siguientes comandos

`sudo apt-get install git`
`git clone https://github.com/gcgarner/IOTstack.git ~/IOTstack`
## Instalación Automática
`curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash`
## Ejecutar el menú
`cd ~/IOTstack`
`./menu.sh`
E instalamos Docker
Select "Native Installs"
Select "Install Docker and Docker-Compose"
Rebootamos y entramos de nuevo en el menú para seleccionar los contenedores que necesitemos.
OJO!! he usado `sudo ./menu.sh` espero no haberme equivocado, si sudo me salia una GUI nueva más pequeña que no me ha funcionado
 
y ahora se descargarán e "instalarán" con

En este menu seleccionamos los contenedores que nos interesan.

Después 
`docker-compose up -d se `



# Para configurar (y usar) las Aplicaciones (Docker) instaladas.
## Portainer
## Pihole
https://youtu.be/i4dScdc2HEs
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



## NodeRed

## NextCloud
Siguiendo [el blog del "suizo"](https://www.sensorsiot.org/wireguard-and-nextcloud/)
Pendiente echar un vistazo a otra zona [aquí](https://sensorsiot.github.io/IOTstack/Containers/NextCloud/)
Tenemos que conectar MariaDB con nextcloudDB
en el doker-compose.yml

    nextcloud_db:
    environment:
       - MYSQL_ROOT_PASSWORD=stronger_password
       - MYSQL_PASSWORD=strong_password
       - MYSQL_DATABASE=nextcloud
       - MYSQL_USER=nextcloud

    mariadb:
    environment:
      - MYSQL_ROOT_PASSWORD=stronger_password
      - MYSQL_PASSWORD=strong_password
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud

tienen que coincidir

Hay que editar docker-compose.yml y añadirle la línea del nuevo disco
    nextcloud:
        volumes:
          - /Disk1:/Disk1
Crear en el raiz el directorio del disco
    mkdir /Disk1
Con 
    sudo blkid podremos ver cual es la PARTUID para crearle una entrada en el fstab

Antes de insertar nada:

    pi@raspberrypi:~/IOTstack $ sudo blkid
    /dev/sda1: LABEL_FATBOOT="boot" LABEL="boot" UUID="4AD7-B4D5" TYPE="vfat" PARTUUID="b6fe4316-01"
    /dev/sda2: LABEL="rootfs" UUID="2887d26c-6ae7-449d-9701-c5a4018755b0" TYPE="ext4" PARTUUID="b6fe4316-02"

Le inserto un disco sin particionar:

    pi@raspberrypi:~/IOTstack $ sudo blkid
    /dev/sda1: LABEL_FATBOOT="boot" LABEL="boot" UUID="4AD7-B4D5" TYPE="vfat" PARTUUID="b6fe4316-01"
    /dev/sda2: LABEL="rootfs" UUID="2887d26c-6ae7-449d-9701-c5a4018755b0" TYPE="ext4" PARTUUID="b6fe4316-02"
    /dev/sdb: PTUUID="89ec2981" PTTYPE="dos"

Una vez particinoado en Ext4

    pi@raspberrypi:~/IOTstack $ sudo blkid
    /dev/sda1: LABEL_FATBOOT="boot" LABEL="boot" UUID="4AD7-B4D5" TYPE="vfat" PARTUUID="b6fe4316-01"
    /dev/sda2: LABEL="rootfs" UUID="2887d26c-6ae7-449d-9701-c5a4018755b0" TYPE="ext4" PARTUUID="b6fe4316-02"
    /dev/sdb1: LABEL="Externo" UUID="a9d47058-3367-4a4f-9c98-984cb3838285" TYPE="ext4" **PARTUUID="89ec2981-01"**
    pi@raspberrypi:~/IOTstack $ 

Luego
    sudo nano /etc/fstab
    PARTUUID="89ec2981-01" dev/Disk1           ext4    defaults,auto,users,rw,nofail 0 0

Hay que cambiar los permisos de acceso al disco:

    sudo chown -R www-data:www-data /Disk1
    sudo chmod -R 0750 /Disk1

Quizás haya que rebootar la Pi

Ya podemos entrar a la dirweb de nextcloud
en mi caso:

    http://192.168.0.110:9321
rellenamos el cuadro de administrador con usuario admin y la contraseña que vayamos a querer como administrador.
en los 4 campos de abajo:

    nextcloud
    "la contraseña que hayamos puesto en docker-compose.yml"
    nextcloud
    nextcloud_db

Hay que habilitar el disco externo en la config de la APP Web:
navegar y activar:
    Aplicaciones -> Apps Destacadas -> External Storage support 

Encontraremos una nueva línea en Administración
    Configuarción -> Almacenamiento Externo:

    Nombre de la carpeta: "El que nosotros queramos"
    Tipo de almacenamiento: Local
    Configuración: /Disk1

    