## Install from source

Generally, for example Ubuntu 16.04 VM, install Wefork
from source. You need websockets enabled on your VM.
For Caddy webserver, ports 80 and 443 need to be open.

Uses Ubuntu 16.04 server.

```bash
# MongoDB for Ubuntu 16.04
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
# Node.js 0.10.48
sudo apt install build-essential nodejs npm git curl
cd /usr/bin
sudo ln -s nodejs node
sudo npm -g install npm
sudo npm -g install n
sudo n 0.10.48
sudo npm install -g node-gyp
sudo npm install -g fibers
# Meteor 1.3.5.1
mkdir ~/repos
cd ~/repos
git clone --recursive https://github.com/meteor/meteor.git -b release-1.3.5
sudo ln -s ~/repos/meteor/meteor /usr/local/bin/meteor
# Wefork
git clone https://github.com/wefork/wekan
cd wekan
#### OPTIONAL: test pull request
##git checkout -b dwrensha-profile-bugfix devel
##git pull https://github.com/dwrensha/wekan.git profile-bugfix
npm install
rm -rf .build
meteor build .build --directory
cd .build/bundle/programs/server
npm install
cd ~/repos
```

## Run Wefork

```
#### NEXT LINES ARE NEEDED TO START WEKAN EVERY TIME, ADD TO ~/repos/run-wefork.sh
cd ~/repos/wekan/.build/bundle
export MONGO_URL='mongodb://127.0.0.1:27017/admin'
# Production: https://wekan.example.com
# Local: http://localhost
export ROOT_URL='https://wekan.example.com'
export MAIL_URL='smtp://user:pass@mailserver.example.com:25/'
# This is local port where Wekan Node.js runs, same as below on Caddyfile settings.
export PORT=3000
node main.js
```

## Rebuild source after changes

```
cd ~/repos/wekan
# CHANGES ON NEXT LINE: git pull, etc
git pull
# Continue rebuild
npm install
rm -rf .build
meteor build .build --directory
cd .build/bundle/programs/server
npm install
cd ~/repos
```

## Caddy webserver config

I use this Caddyfile on Ubuntu 16.04 server:

```
wekan.example.com {
        proxy / 127.0.0.1:3000 {
                websocket
        }
}
```

And this service file for Caddy:

```bash
# /etc/systemd/system/caddy@.service

; see `man systemd.unit` for configuration details
; the man section also explains *specifiers* `%x`

[Unit]
Description=Caddy HTTP/2 web server %I
Documentation=https://caddyserver.com/docs
After=network-online.target
Wants=network-online.target
Wants=systemd-networkd-wait-online.service

[Service]
; run user and group for caddy
User=user
Group=user
ExecStart=/home/user/caddy/caddy -conf=/home/user/caddy/Caddyfile -agree -email="admin@example.com"
Restart=on-failure
RestartSec=10
; create a private temp folder that is not shared with other processes
PrivateTmp=true
; limit the number of file descriptors, see `man systemd.exec` for more limit settings
LimitNOFILE=8192

[Install]
WantedBy=multi-user.target
```

Service was installed with:

```
sudo systemctl daemon-reload
sudo systemctl start caddy@user
sudo systemctl enable caddy@user
```