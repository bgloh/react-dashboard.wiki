### Docker files

`web-admin-docker/client/Dockerfile`

```bash
# stage 1
#FROM node:13.12.0-alpine as build
FROM node:13.12.0-alpine
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH

# Install app dependencies
COPY package.json  ./
COPY package-lock.json ./
RUN npm ci 

# copy
COPY .  .

CMD npm start

#RUN npm ci  --loglevel verbose
#RUN npm run build


# stage 2
#FROM nginx:1.16.0-alpine
#COPY --from=build  /app/build /usr/share/nginx/html 
#CMD ["nginx", "-g", "daemon off;"]
```