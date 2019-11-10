# Docker - Deployment in Heroku
1. Create Heroku Remote
```
heroku login
heroku create
heroku apps:rename kiwiscout --app intense-sierra-96556
```
* To select a remote
```
heroku git:remote -a thawing-inlet-61413
```
* To test the remote with Linux Stack
```
git push heroku master
```
2. Add and commit heroku.yml file
```
build:
  docker:
    web: Dockerfile.heroku

run:
  web: serve -s build -l $PORT
```
* Dockerfile.heroku
```
FROM node:12.2.0-alpine as build
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH
COPY package.json /app/package.json
RUN npm config set unsafe-perm true
RUN npm install --silent
RUN npm install react-scripts@3.0.1 -g --silent
COPY . /app
RUN npm run build
```
3. Set the stack of the app to container
* Check existing stack
```
heroku apps:info
```
* Select docker container stack
```
heroku stack:set container
```
4. Deploy with command line
* [Deploy from command line](https://medium.com/travis-on-docker/how-to-run-dockerized-apps-on-heroku-and-its-pretty-great-76e07e610e22)
```
heroku container:push web --app mighty-shelf-95578
heroku container:releae web --app mighty-shelf-95578
heroku open
```
5. Deploy with Gitlab
* [deploy with gitlab](https://medium.com/@nieldw/use-gitlab-ci-to-deploy-docker-images-to-heroku-4e544a3a3c38)
# Docker - Deployment in 7 steps
### Step 1 Create image
* [Create Image v1](https://www.youtube.com/watch?v=JxYAFVAKVrc)
* [Create Image v2](https://www.youtube.com/watch?v=Kc2xiAWw3Xg)
* [Create Image Article](https://mherman.org/blog/dockerizing-a-react-app/)
* Dockerfile
```
# base image
FROM node:12.2.0-alpine

# set working directory
WORKDIR /app

# add `/app/node_modules/.bin` to $PATH
ENV PATH /app/node_modules/.bin:$PATH

# install and cache app dependencies
COPY package.json /app/package.json
RUN npm install --silent
RUN npm install react-scripts@3.0.1 -g --silent

# start app
CMD ["npm", "start"]
```
* Build and Run command:
```
docker build -t travel-guide:dev .
docker run -v ${PWD}:/app -v /app/node_modules -p 3001:3000 --rm travel-guide:dev
docker run -it -v ${PWD}:/app -v /app/node_modules -p 3001:3000 --rm travel-guide:dev
```
* The -it runs Docker interactively (so you get a pseudo-TTY with STDIN). The --rm causes Docker to automatically remove the container when it exits.

### Step 2 Production image

* Dockerfile-prod
```
# build environment
FROM node:12.2.0-alpine as build
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH
COPY package.json /app/package.json
RUN npm install --silent
RUN npm install react-scripts@3.0.1 -g --silent
COPY . /app
RUN npm run build

# production environment
FROM nginx:1.16.0-alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
* Build the production image
```
docker build -f Dockerfile-prod -t travel-guide:prod . 
```
* Run he production image
```
docker run -it -p 80:80 --rm sample:prod
```
* With react router use the following instead
```
# build environment
FROM node:12.2.0-alpine as build
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH
COPY package.json /app/package.json
RUN npm install --silent
RUN npm install react-scripts@3.0.1 -g --silent
COPY . /app
RUN npm run build

# production environment
FROM nginx:1.16.0-alpine
COPY --from=build /app/build /usr/share/nginx/html
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx/nginx.conf /etc/nginx/conf.d
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
* Create file in nginx folder called nginx.conf
```
server {

  listen 80;

  location / {
    root   /usr/share/nginx/html;
    index  index.html index.htm;
    try_files $uri $uri/ /index.html;
  }

  error_page   500 502 503 504  /50x.html;

  location = /50x.html {
    root   /usr/share/nginx/html;
  }

}
```
### Step 3 Publish image
* [Publish Image](https://youtu.be/o9G0PJg72UE)
### Step 3 Deploy to Heroku
* [Deploy Heroku](https://youtu.be/tTwGdUTR5h8)

### Step 4 Automate with Jenkins
* [Automatic Deploy with Heroku](https://www.youtube.com/watch?v=kKytd5laE8Q&t=736)

### Step 5 CI/CD with Jenkins Pipeline
* [CI/CD with Jenkins Pipeline](https://youtu.be/gdbA3vR2eDs)

# Docker - enable disk sharing
* Docker settings/Shared Drives/ Select C: drive for sharing
* Test that it works
```
docker run --rm -v c:/Users:/data alpine ls /data
```

# Docker consumes a lot of memory and disk space
```
C:\work\deployment\salsa\api> docker images
REPOSITORY               TAG                 IMAGE ID            CREATED             SIZE
node-docker-tutorial     latest              922222d9d872        2 days ago          184MB  
15_food_trucks_app       latest              f75688cf7059        12 days ago         945MB  
ubuntu                   latest              2ca708c1c9cc        2 weeks ago         64.2MB 
node                     10                  636ef87129d6        3 weeks ago         904MB  
alpine                   latest              961769676411        6 weeks ago         5.58MB 
hello-world              latest              fce289e99eb9        9 months ago        1.84kB 
williamyeh/json-server   latest              ef4eacaae247        11 months ago       78.9MB 
node                     9-slim              e20bb4abe4ee        14 months ago       182MB  
PS C:\work\deployment\salsa\api> docker images
```

```
C:\work\deployment\salsa\api> docker ps
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS              PORTS                    NAMES
38f0e4089001        salsa-server         "json-server --host …"   18 hours ago        Up 18 
hours         0.0.0.0:3001->3000/tcp   zen_spence
c21ccbaa73d7        15_food_trucks_app   "docker-entrypoint.s…"   13 days ago         Up 2 days           0.0.0.0:80->3000/tcp     food-trucks
```
# Docker quick reference
* Docker build: To build a docker image using the Dockerfile
```
docker build . -t salsa-server
```
* Docker images: list all the images available in the system
* Docker ps: Show all the containers that are running
* Docker stop <container id> : stop a running container
* Docker rm <container id> : remove a running container
* Docker run: To Run a container: Map the Local port to the container port
```
docker run -p 3001:3000 salsa-server
```
* Docker run: To run an existing container, map local port, map local data file to the files system inside the container
```
run -p 3001:3000  -v C:/work/deployment/salsa/api:/data williamyeh/json-server --watch db.json
```
* Docker file to use an existing container
```
FROM williamyeh/json-server

COPY db.json /data/db.json

CMD ["--watch", "db.json"] 
```
# Docker for windows
1. Upgrade from Windows 10 to Windows 10 Pro
* Action Center -> Gear Symbol (Settings) -> Update and Security -> Activation -> Store -> Purchase the Update for USD$99
2. Enable HyperV
* Enable Virtualisation in BIOS - ESC-F10 on boot - Select SECURITY TAB - Enable Virtualization
* Enable Virtualisation with Power shell - Launch PowerShell in Admins mode:
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
``` 
3. Download and install Docker for windows: Select option to build Linux Containers (not Windows Containers)
4. Test
* docker --version
* docker run hello-world
* [Reference](https://docs.docker.com/docker-for-windows/)
# Docker for Node JS and Express
1. At root folder: create Dockerfile, docker-compose.yml, .dockerignore
* Dockerfile
```
FROM node:10

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm","start"]
```
* docker-compose.yml
```
version: "3"
services:
  app:
    container_name: food-trucks
    restart: always
    build: .
    ports:
      - "80:3000"
```
* Note: Port 3000 is expose and Port 3000 is mapped to Port 80 
* To view the app just: use URL localhost 
* Port 80 is the default port for http
* [Reference](https://docs.docker.com/config/containers/container-networking/)
* .dockerignore
```
node_module
npm-debug.log
```
2. To Run
```
docker-compose up
```
3. To Run - background
```
docker-compose up -d
```
4. To  Cleanup 
```
docker-compose down
```

* [Traversy Example](https://www.youtube.com/watch?v=hP77Rua1E0c)