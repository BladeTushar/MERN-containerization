FROM node:24-alpine 

WORKDIR /app 

COPY package.json . 

RUN npm install #installing dependencies

COPY . .  

EXPOSE 5173 

CMD ["npm","run","dev"]
