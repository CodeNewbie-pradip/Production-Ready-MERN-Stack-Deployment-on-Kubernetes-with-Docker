# server/Dockerfile
FROM node:18-alpine

# Create app dir
WORKDIR /usr/src/app

# Install dependencies (use package-lock if present)
COPY package*.json ./
RUN npm install --production

# Copy source
COPY . .

# Expose and run (ensure package.json has "start" script)
ENV NODE_ENV=production
EXPOSE 8000
CMD ["npm", "start"]

