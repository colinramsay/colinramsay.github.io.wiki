Docker + Compose: https://manre-universe.net/how-to-run-docker-and-docker-compose-on-raspbian/

Pip errors? https://stackoverflow.com/a/37531821/125680

```
//192.168.1.1/volume(sda1)      /mnt/downloads        cifs  x-systemd.automount,noauto,guest,uid=1000,iocharset=utf8,vers=1.0  0       0
```

use armhf images
https://www.linuxserver.io/our-images

```
mkdir -p /home/pi/transmission-config
mkdir -p /home/pi/watch
mkdir -p /home/pi/jackett-config
mkdir -p /home/pi/jackett-blackhole
mkdir -p /home/osmc/radarr-movies
mkdir -p /home/osmc/radarr-config
mkdir -p /home/osmc/sonarr-config:/config 

docker create --name=transmission \
-v /home/osmc/transmission-config:/config \
-v /mnt/downloads:/downloads \
-v /home/osmc/watch:/watch \
-e PGID=1000 -e PUID=1000 \
-e TZ=Europe/London \
-p 9091:9091 -p 51413:51413 \
-p 51413:51413/udp \
--restart unless-stopped \
linuxserver/transmission


docker create \
  --name=jackett \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  -p 9117:9117 \
  -v /home/pi/jackett-config:/config \
  -v /home/pi/jackett-blackhole:/downloads \
  --restart unless-stopped \
  linuxserver/jackett

  docker create \
  --name=radarr \
    -v /home/pi/radarr-movies:/config \
    -v /mnt/downloads:/downloads \
    -v /home/pi/radarr-movies:/movies \
    -e PGID=1000 -e PUID=1000  \
    -e TZ=Europe/London \
    -p 7878:7878 \
  linuxserver/radarr

docker create \
  --name=sonarr \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  -p 8989:8989 \
  -v /home/osmc/sonarr-config:/config \
  -v /mnt/downloads:/tv \
  -v /mnt/downloads:/downloads \
  --restart unless-stopped \
  linuxserver/sonarr
```

Sonarr/Radarr to Transmission - use IP address 172.17.0.1 to get the docker host
OR if using dockercompose, use service name as host name.



Setting hostnames (i.e. osmc.local) - edit pihole /etc/hosts