# Client/Dockerfile
# 1) Build stage
FROM node:18-alpine as builder
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
# Allow passing API URL at build time (CRA uses REACT_APP_*)
ARG REACT_APP_API_URL=http://localhost:8000
ENV REACT_APP_API_URL=${REACT_APP_API_URL}
RUN npm run build

# 2) Serve with nginx
FROM nginx:stable-alpine
COPY --from=builder /usr/src/app/build /usr/share/nginx/html
# optional: copy custom nginx.conf if you need proxy rules
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

