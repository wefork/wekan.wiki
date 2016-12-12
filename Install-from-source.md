## Install from source

Generally, for example Ubuntu 16.04 VM, install Wefork
from source. You need websockets enabled on your VM.
For Caddy webserver, ports 80 and 443 need to be open.

Status:

https://github.com/wefork/wekan/issues/35

Uses Ubuntu 16.04 server.

(Some user reported that after installing meteor and running command meteor on wekan directory did get it running, it's not tested yet).

```bash
sudo apt install nodejs
cd /usr/bin
sudo ln -s nodejs node
sudo npm -g install npm
sudo npm -g install n
sudo n 0.10.48
sudo npm install -g node-gyp
sudo npm install -g fibers
curl https://install.meteor.com/ | sh
mkdir ~/repos
cd ~/repos
git clone https://github.com/wefork/wekan
cd wekan
#### OPTIONAL: test pull request
##git checkout -b dwrensha-profile-bugfix devel
##git pull https://github.com/dwrensha/wekan.git profile-bugfix


#### NEXT LINES ARE NEEDED TO START WEKAN EVERY TIME
cd ~/repos/wekan
export MONGO_URL='mongodb://127.0.0.1:27017/admin'
export ROOT_URL='https://wekan.example.com'
export MAIL_URL='smtp://user:pass@mailserver.example.com:25/'
export PORT=9595
meteor
```

I use this Caddyfile on Ubuntu 16.04 server:

```
wekan.example.com {
        proxy / 127.0.0.1:9595 {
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