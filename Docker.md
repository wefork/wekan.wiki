#### Shortest version: Run newest Wekan from Docker Hub

```
docker run -d --restart=always --name wekan-db mongo:3.2.11

docker run -d --restart=always --name wekan --link "wekan-db:db" -e "MONGO_URL=mongodb://db" -e "ROOT_URL=http://localhost:8080" -p 8080:80 mquandalle/wekan:latest
```

#### Running from remote dockerhub images with `docker-compose`
```
sudo docker-compose pull & sudo docker-compose up -d --no-build
```

#### Running from locally built dockerhub images with `docker-compose`
```
sudo docker-compose up -d --build
```

The above command will use the `mongo:3.2.11` image and will build the `wefork/wekan` image.
Then it will start the containers.


#### Build the image and start the containers with custom parameters ***(not recommended)***

```
echo 'NODE_VERSION=v6.6.0' >> .env && \
echo 'METEOR_RELEASE=1.4.2.3' >> .env && \
echo 'NPM_VERSION=4.1.2' >> .env && \
echo 'ARCHITECTURE=linux-x64' >> .env && \
echo 'SRC_PATH=./' >> .env && \
sudo docker-compose up -d --build
```

#### Complete First Registration

```
http://localhost/
```

Click on the register button.
![Click on the register button](https://github.com/stephenmoloney/wekan/wiki/images/wekan1.png)



Add your username and password.
![Add your username and password](https://github.com/stephenmoloney/wekan/wiki/images/wekan2.png)


#### Block further signup for security reasons.

```
sudo docker exec -ti wekan-app sed -i "s|'signIn', 'signUp'|'signIn'|" /build/programs/server/app/app.js;
sudo docker exec -ti wekan-app sed -i "s|showForgotPasswordLink: true,|showForgotPasswordLink: true, forbidClientAccountCreation: true,|" /build/programs/server/app/app.js;
sudo docker restart wekan-app;
```

***Note:*** If you completely remove the container using a command such as `sudo docker-compose down` then it
would be necessary to block signin again.


#### Verify signup is blocked by running the following checks:

`sudo docker exec -ti wekan-app cat /build/programs/server/app/app.js | grep signUp` should return an empty string (nothing)

`sudo docker exec -ti wekan-app  cat /build/programs/server/app/app.js | grep showForgotPasswordLink` should return the
  string ` showForgotPasswordLink: true, forbidClientAccountCreation: true,`