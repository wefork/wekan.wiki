### 1. Customize `docker-compose.yml`

Replace the existing `docker-compose.yml` with a new `docker-compose.yml`. See the example
`docker-compose.yml` file at the bottom of this `README`. *Note:* This may need to be modified
to your requirements.


### 2. Start the required external networks

```
sudo docker network create -d bridge nginx-proxy
```


### 3. Build the images and start containers

```
export NGINX_LETSENCRYPT_VERSION=latest && \
export NGINX_VERSION=latest && \
export LETSENCRYPT_EMAIL=<letsencrypt_email> && \
export WEKAN_DOMAIN=<wekan_domain> && \
sudo docker-compose up -d
```


#### Example ***docker-compose.yml***

```
version: "2"

services:

  nginx-proxy:
    image: jwilder/nginx-proxy:$NGINX_VERSION
    container_name: nginx-proxy
    restart: unless-stopped
    ports:
      - 80:80
      - 443:443
    volumes:
      - nginx-proxy-config:/etc/nginx/
      - nginx-proxy-html:/usr/share/nginx/html/
      - certificates:/etc/nginx/certs/
      - /var/run/docker.sock:/tmp/docker.sock:ro
    networks:
      - proxy-tier

  nginx-letsencrypt:
    image: jrcs/letsencrypt-nginx-proxy-companion:$NGINX_LETSENCRYPT_VERSION
    container_name: nginx-letsencrypt
    restart: unless-stopped
    volumes_from:
      - nginx-proxy
    volumes:
      - certificates:/etc/nginx/certs/
      - /var/run/docker.sock:/var/run/docker.sock:ro
    depends_on:
      - nginx-proxy
    networks:
      - proxy-tier

  wekandb:
    image: mongo:3.2.11
    container_name: wekan-db
    restart: always
    command: mongod --smallfiles --oplogSize 128
    networks:
      - wekan-tier
    expose:
      - 27017
    volumes:
      - wekan-db:/data/db
      - wekan-db-dump:/dump

  wekan:
    image: wefork/wekan
    container_name: wekan-app
    restart: always
    networks:
      - wekan-tier
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - NODE_VERSION=${NODE_VERSION}
        - METEOR_RELEASE=${METEOR_RELEASE}
        - NPM_VERSION=${NPM_VERSION}
        - ARCHITECTURE=${ARCHITECTURE}
        - SRC_PATH=${SRC_PATH}
    expose:
      - 80
    environment:
      - VIRTUAL_HOST=${WEKAN_DOMAIN}
      - VIRTUAL_PORT=80
      - HTTPS_METHOD=nohttp
      - LETSENCRYPT_HOST=${WEKAN_DOMAIN}
      - LETSENCRYPT_EMAIL=${LETSENCRYPT_EMAIL}
      - MONGO_URL=mongodb://wekandb:27017/wekan
      - ROOT_URL=http://localhost
    depends_on:
      - wekandb

volumes:
  nginx-proxy-config:
    driver: local
  nginx-proxy-html:
    driver: local
  certificates:
    driver: local
  wekan-db:
    driver: local
  wekan-db-dump:
    driver: local

networks:
  proxy-tier:
    external:
      name: nginx-proxy
  wekan-tier:
    external:
      name: nginx-proxy
```