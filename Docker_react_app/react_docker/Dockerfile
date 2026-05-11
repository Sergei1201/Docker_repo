# Set the base image to create the image for the app
FROM node:20-alpine

# Create a system user to run the app. It's a goode practice to run an application as a system user instead of root because of security issues
RUN addgroup app && adduser -S -G app app

# Set the user to run the app
USER app

# Set the working directory
WORKDIR /app

# Copy all package.json files to the working directory
COPY package*.json ./

