# Set the base image to create the image for the app
FROM node:20-alpine

# Creata a group and add a new user to the group to run the application as a non-system user, because if you run the app as a root user, any vulnerability exposed to the app might be exploited by an attacker who can gain the access to the system user
RUN addgroup app && adduser -S -G app app

# Set the user to run the app
USER app

# Set a working directory
WORKDIR /app

# Copy all package.json files to the working directory
COPY package*.json ./

USER root

RUN chown -R app:app .

USER app

RUN npm install

COPY . .

EXPOSE 5173

CMD npm run dev

