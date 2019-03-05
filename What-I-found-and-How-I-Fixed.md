# List of Problem I founded on development time and how I fixed it :)

***


**1. Nodemon starting errors on docker-compose.yml**

**Solution:** You need to install nodemon as global in docker container by add command as below to Dockerfile.dev (Nodemon I us for monitor file on development mode only)
- Add 'RUN npm install -g nodemon' after 'RUN npm install' command 

**Ex.**

> FROM node:alpine

> WORKDIR /app


> COPY ./package*.json ./

> RUN npm install 

> RUN npm install -g nodemon


> COPY . .

> CMD ["npm", "run", "dev"]


***
