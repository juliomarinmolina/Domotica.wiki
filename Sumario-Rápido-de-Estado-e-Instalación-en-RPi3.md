## Instalado.
1. Raspberry Pi OS Bulleye (2022-09-22) arm64 en SD de 32Gb.
2. Docker.
3. Portainer.

## Sumario rápido de instalación:
### 1. Raspberry Pi OS Bulleye (2022-09-22) arm64 en SD de 32Gb.
### 2. Docker.
`curl -fsSL https://get.docker.com -o get-docker.sh`

`DRY_RUN=1 sudo sh ./get-docker.sh`

`sudo mkdir /docker`

`sudo chown pi /docker`

`sudo usermod -aG docker pi`

**Reiniciar**  `sudo reboot`
### 3. Portainer.
`mkdir /docker/portainer`

`docker run -itd -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v /docker/portainer:/data portainer/portainer-ce`
