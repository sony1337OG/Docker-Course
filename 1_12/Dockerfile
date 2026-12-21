FROM ubuntu:22.04

WORKDIR /usr/src/app

RUN apt update && apt install -y curl ca-certificates
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt install -y nodejs

COPY package* ./
COPY . .

RUN npm install -g serve && npm install && npm run build

EXPOSE 5001

CMD ["serve","-s","-l","5001","build"]