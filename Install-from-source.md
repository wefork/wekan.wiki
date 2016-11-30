## Install from source

IN PROGRESS, NOT READY YET.

Generally, for example Ubuntu 16.04 VM, install Wefork
from source. You need websockets enabled on your VM.
For Caddy webserver, ports 80 and 443 need to be open.

Status:

https://github.com/wefork/wekan/issues/35

Uses Ubuntu 16.04 server.

(Some user reported that after installing meteor and running command meteor on wekan directory did get it running, it's not tested yet).

```bash
# wefork-build.sh

git clone https://github.com/wefork/wekan
cd wekan
## OPTIONAL: test pull request
#git checkout -b dwrensha-profile-bugfix devel
#git pull https://github.com/dwrensha/wekan.git profile-bugfix

# THESE 2 ONLY ON FIRST INSTALL
#sudo npm install -g node-gyp
#sudo npm install -g fibers
npm install
meteor update --release 1.3.5.1
rm -rf .build
meteor build .build --directory
cd .build/bundle/programs/server
npm install
cd ../../../../..
echo "Build done. Starting wefork server."
./wefork.sh

# wefork.sh

cd ~/repos/wekan/.build/bundle
export MONGO_URL='mongodb://127.0.0.1:27017/admin'
export ROOT_URL='https://wekan.example.com'
export MAIL_URL='smtp://user:pass@mailserver.example.com:25/'
export PORT=9595
node main.js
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