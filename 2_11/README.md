Getting started with basic containerization of my node backend api project.
Setting up Dockerfile and Compose file for my personal blog api. 

# Dockerfile - Dockerfile.backend

FROM nginx:latest
WORKDIR /usr/btb_blog_api/
COPY package* .
RUN npm install

# Docker Compose file
services: 
 btb_blog_api:
  build:
   contenxt: ./backend 
   dockerfile: Dockerfile.backend
  command: npm start
  ports:
   - 3000:3000
  volumes:
   - ./backend:/usr/btb_blog_api
   - node_modules:/usr/btb_blog_api/node_modules
  environment:
   - env_file: ./.nev
  depends_on:
   - btb_redis_service
   - btb_mysql_db

volumes:
 - node_modules


 
