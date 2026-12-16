# Etapa de compilacion.
FROM node:22-alpine AS build

# Carpeta de trabajo de la compilacion.
WORKDIR /app

# Copia las dependencias.
COPY package*.json ./

# Instala y compila la aplicacion.
RUN npm ci

# Copia el codigo fuente.
COPY . .

# Compila la aplicacion.
RUN npm run build

# Etapa final de ejecucion.
FROM nginx:1.27-alpine AS runtime

# Elimina el contenido estatico predeterminado.
RUN rm -rf /usr/share/nginx/html/*

# Copia solo el resultado compilado.
COPY --from=build /app/dist /usr/share/nginx/html

# Documenta el puerto HTTP.
EXPOSE 80

# Ejecuta Nginx en primer plano.
CMD ["nginx", "-g", "daemon off;"]