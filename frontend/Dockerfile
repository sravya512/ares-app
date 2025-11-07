FROM node:16-alpine

ADD . /app

ENV BACKEND_URL="http://0.0.0.0:3000"

WORKDIR /app

RUN npm install

ENTRYPOINT [ "npm" ]

CMD [ "start" ]