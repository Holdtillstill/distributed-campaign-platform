FROM node:22-alpine AS build
WORKDIR /app
COPY apps/web-ui/package*.json ./
RUN npm ci --include=dev
COPY apps/web-ui ./
RUN npm run build

FROM nginx:1.30-alpine
# Apply Alpine security fixes published after the base image was built.
RUN apk upgrade --no-cache
ENV CAMPAIGN_API_UPSTREAM=http://campaign-api:8080
COPY apps/web-ui/nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html
COPY apps/web-ui/docker-entrypoint.d/10-env-js.sh /docker-entrypoint.d/10-env-js.sh
RUN chmod +x /docker-entrypoint.d/10-env-js.sh
EXPOSE 80
