FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

RUN npm uninstall -g npm

EXPOSE 3000

CMD ["node", "./server"]
