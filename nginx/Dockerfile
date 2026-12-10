FROM nginx:1.27-alpine

# Remove default Nginx configuration and copy custom reverse proxy config
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

