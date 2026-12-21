# Use the Node.js 22 LTS image
FROM node:22-alpine

# Application directory inside the container
WORKDIR /app

# Install dependencies first to improve Docker layer caching
COPY package*.json ./
RUN npm install --omit=dev

# Copy the backend source code
COPY . .

# The API listens on port 3000
EXPOSE 3000

# Start the backend (package.json must define a start script)
CMD ["npm", "start"]
