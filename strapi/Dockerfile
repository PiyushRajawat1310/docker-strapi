FROM node:18-alpine

WORKDIR /srv/app

# Copy Strapi application (your real folder)
COPY my-strapi/ .

# Required native deps + PostgreSQL driver
RUN apk add --no-cache python3 make g++ \
    && npm install pg \
    && npm install

EXPOSE 1337

CMD ["npm", "run", "develop"]

