Getting started with basic containerization of my node backend api project, for development.
Setting up Dockerfile and Compose file for my personal blog api. 

# Dockerfile - Dockerfile.backend

FROM node:26-alpine
WORKDIR /usr/btb_blog_api/
COPY package* .
RUN npm install

# Docker Compose file
services: 
 btb_blog_api:
  build:
   context: ./backend 
   dockerfile: Dockerfile.backend
  command: npm start
  ports:
   - 3000:3000
  volumes:
   - ./backend:/usr/btb_blog_api
   - node_modules:/usr/btb_blog_api/node_modules
   env_file:
    - ./.env
  depends_on:
   - btb_redis_service
   - btb_mysql_db

 btb_redis_service: 
  image: redis:8-alpine
 
 btb_mysql_db:
  image: mysql:8.4
  env_file: 
   - ./.env.mysql
  volumes:
   - mysql_data:/var/lib/mysql

volumes:
 node_modules: 
 mysql_data:
 
