# ============================================================
# Dockerfile - Backend FinTech Solutions S.A.
# ============================================================
# Imagen base: node:18-alpine
# Justificación: Alpine es una distribución Linux mínima (~5MB),
# lo que reduce significativamente el tamaño de la imagen final.
# Node 18 LTS garantiza estabilidad y soporte a largo plazo.
# ============================================================

FROM node:18-alpine

# Establecer el directorio de trabajo dentro del contenedor.
# Todas las instrucciones posteriores (COPY, RUN, CMD) se
# ejecutarán relativas a este directorio.
WORKDIR /app

# Copiar PRIMERO los archivos de dependencias.
# Justificación: Docker cachea cada capa. Si el código fuente
# cambia pero package.json no, Docker reutiliza la capa de
# npm install, acelerando las reconstrucciones.
COPY package.json ./

# Instalar SOLO las dependencias de producción.
# --omit=dev: Excluye devDependencies (nodemon), ya que no son
# necesarias en el entorno de ejecución del contenedor.
# Se usa "npm install" en lugar de "npm ci" porque el proyecto
# no incluye un archivo package-lock.json.
RUN npm install --omit=dev

# Copiar el resto del código fuente de la aplicación.
# El .dockerignore evita copiar archivos innecesarios como
# node_modules local o archivos de configuración del IDE.
COPY . .

# Documentar el puerto que utiliza la aplicación.
# Justificación: El servidor Express está configurado para
# escuchar en el puerto 3001 (ver server.js línea 6).
# EXPOSE no publica el puerto, solo documenta la intención.
EXPOSE 3001

# Comando de arranque de la aplicación.
# Justificación: El package.json define "start": "node server.js".
# Se usa "node" directamente en lugar de "npm start" para evitar
# un proceso intermedio de npm, lo que permite que Node.js reciba
# directamente las señales del sistema (SIGTERM, SIGINT) para un
# apagado limpio del contenedor.
CMD ["node", "server.js"]
