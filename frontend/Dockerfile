FROM node:16-alpine

WORKDIR /app

COPY package*.json ./

RUN mkdir -p /usr/src/app/package_modules && cp -r ./package_modules/* /usr/src/app/package_modules/ && \
    cd /usr/src/app/package_modules && yarn install