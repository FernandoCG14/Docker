#Imagen base: Nginx sobre Alpine Linux
FROM nginx:alpine
# Metadatos (cambia por tus datos)
LABEL maintainer="Nombre Apellido <correo@institucion.edu.mx>"
LABEL materia="Sistemas Operativos II" practica="Chatbox en Docker"
# Elimina la página de bienvenida de Nginx
RUN rm -rf /usr/share/nginx/html/*
# Copia tu chatbox al directorio que sirve Nginx
COPY chatbox/ /usr/share/nginx/html/
# Puerto que escucha Nginx dentro del contenedor
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
# Comprobación de salud: el contenedor se marca "healthy" si responde
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
 CMD wget -q --spider http://localhost/ || exit 1