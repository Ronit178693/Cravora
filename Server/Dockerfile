# The prebuild image already having Node.js and npm installed, the Node.js version is the latest one we are using 
FROM node:22-alpine

# Creating the setting the current dir
WORKDIR /app

# Copying and installing all the dependencies 
COPY package.json package-lock.json ./
# ci - Clean install, it deletes the node-modules file and only installs whats inside package-lock.json
RUN npm ci

# Copying the rest of the source code
COPY . .

# Purely documentation/metadata — it tells humans and tools (like docker-compose) "this container listens on 5000,
EXPOSE 5000

CMD ["node", "src/server.js"]

