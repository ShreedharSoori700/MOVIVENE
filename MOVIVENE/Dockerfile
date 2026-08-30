FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
COPY movies.html /usr/share/nginx/html/
COPY popular.html /usr/share/nginx/html/
COPY upcoming.html /usr/share/nginx/html/
COPY about.html /usr/share/nginx/html/
COPY contact.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
COPY script.js /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx","-g","daemon off;"]