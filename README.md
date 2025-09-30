NOTA: LEER ESCENARIO TP CAMPO FACUNDO.PDF EN EL SE ENCONTRARÁ EL INFORME COMPLETO DE CADA OPCION Y LO QUE SE FUE HACIENDO PARA CONFIGURARLA.

Inventory Management System
Sistema de gestión de inventario desarrollado con Node.js, Express y PostgreSQL, desplegado en AWS EC2.
Tabla de Contenidos

Descripción
Tecnologías Utilizadas
Requisitos Previos
Instalación y Configuración
Despliegue en AWS EC2
Estructura del Proyecto
API Endpoints
Cambios Realizados
Autor

Descripción
Aplicación web Progressive Web App (PWA) para la gestión de inventario de productos. Permite crear, leer, actualizar y eliminar productos, con categorización y seguimiento de stock en tiempo real.
Tecnologías Utilizadas

Backend: Node.js v18.x, Express.js v5.1.0
Base de Datos: PostgreSQL 16
Frontend: HTML5, CSS3, JavaScript (Vanilla)
Infraestructura: AWS EC2 (Ubuntu 24.04 LTS)
Otros: CORS, PWA

Requisitos Previos

Node.js 18.x o superior
PostgreSQL 16.x
npm (incluido con Node.js)
Cuenta de AWS (para despliegue en EC2)

Instalación y Configuración
Instalación Local

Clonar el repositorio

bashgit clone https://github.com/josecastineiras/inventory.git
cd inventory

Instalar dependencias

bashnpm install

Configurar PostgreSQL

Crear la base de datos y usuario:
bashsudo -u postgres psql
Ejecutar los siguientes comandos SQL:
sqlCREATE DATABASE inventory;
CREATE USER ubuntu WITH PASSWORD 'ubuntu';
GRANT ALL PRIVILEGES ON DATABASE inventory TO ubuntu;
\c inventory
GRANT ALL ON SCHEMA public TO ubuntu;
\q

Ejecutar la aplicación

bashnode server.js
La aplicación estará disponible en http://localhost:3001
Despliegue en AWS EC2

Paso 1: Crear y Configurar la Instancia EC2

Acceder a la consola de AWS EC2
Hacer clic en "Lanzar una instancia"
Configurar:

Sistema Operativo: Ubuntu 24.04 LTS (64-bit x86)
Tipo de instancia: t2.medium
Key Pair: Crear nuevo con tipo RSA y formato .pem
Almacenamiento: 40 GB gp3
Security Group: Permitir tráfico SSH (22), HTTP (80)



Paso 2: Conectarse a la Instancia
bashssh -i "tu-clave.pem" ubuntu@tu-ip-publica-ec2

Paso 3: Actualizar el Sistema e Instalar Dependencias
bashsudo apt update && sudo apt upgrade -y
sudo apt install npm -y
sudo apt install postgresql postgresql-contrib -y

Paso 4: Configurar PostgreSQL
bashsudo -u postgres psql
Ejecutar los siguientes comandos SQL:
sqlCREATE DATABASE inventory;
CREATE USER ubuntu WITH PASSWORD 'ubuntu';
GRANT ALL PRIVILEGES ON DATABASE inventory TO ubuntu;
\c inventory
GRANT ALL ON SCHEMA public TO ubuntu;
\q

Paso 5: Clonar el Repositorio y Configurar la Aplicación
bashgit clone https://github.com/josecastineiras/inventory.git
cd inventory
npm install

Paso 6: Configurar Redirección de Puerto 80
Para que la aplicación responda en el puerto 80 (HTTP estándar) sin ejecutar como root:
bashsudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3001

Paso 7: Configurar Security Group en AWS

En la consola EC2, ir a "Security Groups"
Seleccionar el grupo de seguridad de la instancia
Editar "Inbound rules"
Agregar regla:

Type: HTTP
Port: 80
Source: 0.0.0.0/0



Paso 8: Ejecutar la Aplicación
bashnode server.js
La aplicación estará disponible en http://tu-ip-publica-ec2
Estructura del Proyecto
inventory/
├── public/
│   ├── index.html          # Página principal
│   ├── app.js              # Lógica del frontend
│   ├── manifest.json       # Configuración PWA
│   └── sw.js               # Service Worker
├── node_modules/           # Dependencias
├── server.js               # Servidor Express y API
├── package.json            # Configuración del proyecto
├── package-lock.json       # Lock de dependencias
├── LICENSE                 # Licencia del proyecto
└── README.md              # Este archivo
API Endpoints
Productos

GET /api/products - Obtener todos los productos
GET /api/products/:id - Obtener un producto específico
POST /api/products - Crear un nuevo producto
PUT /api/products/:id - Actualizar un producto
DELETE /api/products/:id - Eliminar un producto

Estadísticas

GET /api/stats - Obtener estadísticas del inventario

Ejemplo de Petición POST
json{
  "name": "Laptop Pro",
  "category": "Electronics",
  "quantity": 15,
  "price": 1299.99,
  "description": "High-performance laptop"
}


Cambios Realizados
Migración de SQLite a PostgreSQL
La aplicación original utilizaba SQLite como base de datos en memoria. Se migró a PostgreSQL para:

Mayor robustez y escalabilidad
Persistencia de datos entre reinicios
Mejor manejo de concurrencia
Preparación para entornos de producción

Cambios en el código:

Reemplazo de sqlite3 por pg (PostgreSQL client)
Modificación de queries SQL (sintaxis de parámetros: ? → $1, $2, ...)
Implementación de async/await en lugar de callbacks
Configuración de connection pool

Modificaciones en package.json
Se actualizó el archivo para incluir la dependencia de PostgreSQL:
json{
  "name": "inventory-pwa-demo",
  "version": "1.0.0",
  "description": "Inventory management system with PostgreSQL",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^5.1.0",
    "pg": "^8.11.3"
  },
  "devDependencies": {
    "nodemon": "^3.1.10"
  }
}


Configuración de Puerto 80
Se configuró la aplicación para responder en el puerto HTTP estándar (80) mediante:

Redirección con iptables de puerto 80 → 3001
Configuración del Security Group en AWS para permitir tráfico HTTP
La aplicación corre en 3001 sin permisos de root, pero es accesible en puerto 80

Autor
Facundo Campo


Nota: Este proyecto fue desarrollado con fines educativos como parte del aprendizaje de despliegue de aplicaciones en AWS.