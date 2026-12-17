
FROM node:22-alpine AS build

WORKDIR /app

RUN apk upgrade --no-cache

COPY package*.json ./

RUN npm ci

COPY . .

ARG VITE_SERVER_HOSTNAME=/api
ENV VITE_SERVER_HOSTNAME=$VITE_SERVER_HOSTNAME

RUN npm run build

FROM nginx:alpine

RUN apk upgrade --no-cache

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
