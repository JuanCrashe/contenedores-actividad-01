# ============================================================
# Dockerfile - Frontend FinTech Solutions S.A.
# ============================================================
# Estrategia: Multi-stage build (2 etapas)
#   Etapa 1 (build)  → Node.js: instala dependencias y compila
#   Etapa 2 (serve)  → Nginx: sirve los archivos estáticos
# Justificación: React (Create React App) genera archivos
# estáticos (HTML, CSS, JS) con "npm run build". No necesita
# Node.js en producción, solo un servidor web. Multi-stage
# permite descartar Node.js y sus dependencias de la imagen
# final, reduciendo drásticamente su tamaño.
# ============================================================

# -------------------- ETAPA 1: BUILD -----------------------
# Imagen base: node:18-alpine
# Justificación: Misma versión que el backend para consistencia.
# Alpine reduce el tamaño de la etapa de build.
FROM node:18-alpine AS build

# Directorio de trabajo para la compilación.
WORKDIR /app

# Argumento de build para la URL de la API del backend.
# Justificación: React embebe las variables de entorno
# (REACT_APP_*) en el bundle JavaScript durante el proceso
# de build. Por lo tanto, REACT_APP_API_URL DEBE definirse
# en tiempo de compilación, no en tiempo de ejecución.
# Para AWS: docker build --build-arg REACT_APP_API_URL=http://IP-PUBLICA:3001 .
ARG REACT_APP_API_URL

# Convertir el ARG en variable de entorno para que React
# pueda leerla durante el proceso de build.
ENV REACT_APP_API_URL=$REACT_APP_API_URL

# Copiar PRIMERO los archivos de dependencias.
# Justificación: Misma estrategia de caché que en el backend.
# Si el código fuente cambia pero las dependencias no,
# Docker reutiliza la capa de npm install.
COPY package.json ./

# Instalar TODAS las dependencias (incluyendo devDependencies).
# Justificación: A diferencia del backend, aquí se necesitan
# las devDependencies porque react-scripts (incluida en
# dependencies) requiere herramientas de build como webpack,
# babel, etc., que son parte del proceso de compilación.
# Se usa "npm install" en lugar de "npm ci" porque el proyecto
# no incluye un archivo package-lock.json.
RUN npm install

# Copiar el resto del código fuente.
COPY . .

# Ejecutar el build de producción de React.
# Justificación: "react-scripts build" (definido como script
# "build" en package.json) genera la carpeta /app/build con
# los archivos estáticos optimizados y minificados listos
# para producción.
RUN npm run build

# -------------------- ETAPA 2: SERVE -----------------------
# Imagen base: nginx:1.25-alpine
# Justificación: Nginx es un servidor web de alto rendimiento
# ideal para servir archivos estáticos. La variante Alpine
# mantiene la imagen final extremadamente ligera (~40MB).
FROM nginx:1.25-alpine

# Copiar los archivos estáticos generados en la etapa de build
# al directorio predeterminado de Nginx para servir contenido.
# --from=build: Referencia la etapa anterior por su alias.
# /app/build: Carpeta generada por "react-scripts build".
# /usr/share/nginx/html: Directorio raíz de Nginx.
COPY --from=build /app/build /usr/share/nginx/html

# Documentar el puerto que utiliza Nginx.
# Justificación: Nginx por defecto escucha en el puerto 80.
# El README especifica que el frontend debe servirse en el
# puerto 80, coincidiendo con la configuración por defecto.
EXPOSE 80

# Comando de inicio de Nginx.
# Justificación: "daemon off" mantiene Nginx en primer plano,
# lo cual es necesario para que el contenedor no se detenga
# inmediatamente después de iniciar. Docker espera que el
# proceso principal (PID 1) permanezca activo.
CMD ["nginx", "-g", "daemon off;"]
