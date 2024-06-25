**Dockerfile**
```
# Stage 1: Build the application
FROM node:20-alpine AS build

WORKDIR /usr/src/app

COPY package*.json tsconfig.json ./
RUN npm install

COPY . .
RUN npm run build

# Stage 2: Serve the application
FROM node:20-alpine

WORKDIR /usr/src/app

COPY --from=build /usr/src/app ./

EXPOSE 3202

CMD [ "npm", "run", "start" ]
```