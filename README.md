# 🧩 Despliegue de Aplicación Dockerizada en AWS - Arquitectura de 3 Capas
#EVIDENCIAS:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
## 📌 Descripción del Proyecto

Este proyecto implementa una arquitectura de 3 capas desplegada en AWS utilizando Docker:

- **Frontend (Capa de presentación)**
- **Backend (API REST)**
- **Base de Datos (SQL Server en Docker)**

La comunicación entre servicios se realiza mediante IP privada dentro de AWS, asegurando seguridad, escalabilidad y separación de responsabilidades.

---

## ☁️ Arquitectura del Sistema

            USUARIO
               ↓
    FRONTEND (EC2 Pública)
    44.213.148.222
               ↓
    BACKEND (EC2 AWS)
    172.31.13.78
               ↓

BASE DE DATOS (SQL SERVER DOCKER)
172.31.31.18


---

## 🖥️ Instancias EC2 Utilizadas

| Capa       | Nombre EC2          | IP                | Acceso |
|------------|--------------------|------------------|--------|
| Frontend   | EC2-Frontend-T07   | 44.213.148.222   | Público |
| Backend    | EC2-Backend-T07    | 172.31.13.78     | Privado |
| Database   | EC2-DB-T07         | 172.31.31.18     | Privado |

---

## 🧱 Tecnologías Utilizadas

- Docker & Docker Compose
- AWS EC2
- SQL Server 2022 (Docker)
- Node.js / Spring Boot (Backend)
- React / Angular (Frontend)
- GitHub
- Ubuntu Server

---

## 🐳 Base de Datos - SQL Server en Docker

### Contenedor utilizado:

```bash
docker run -e "ACCEPT_EULA=Y" \
-e "SA_PASSWORD=Admin12345" \
-e "MSSQL_PID=Express" \
-p 1433:1433 \
--name sql-server \
-d mcr.microsoft.com/mssql/server:2022-latest
Base de datos creada:
Nombre: AgroDB
Tabla principal: Productos
CREATE DATABASE AgroDB;
GO

USE AgroDB;
GO

CREATE TABLE Productos (
    id INT IDENTITY(1,1) PRIMARY KEY,
    nombre VARCHAR(100),
    precio DECIMAL(10,2),
    stock INT
);
⚙️ Backend (API REST)

El backend se ejecuta en Docker y se conecta a SQL Server mediante IP privada.

Variables de entorno:
DB_HOST=172.31.31.18
DB_USER=sa
DB_PASSWORD=Admin12345
DB_NAME=AgroDB
DB_PORT=1433
Funcionalidades:
Conexión a SQL Server
API REST
CRUD de productos
Comunicación con frontend
🌐 Frontend

El frontend consume la API del backend.

Configuración:
API_URL=http://44.213.148.222:3000
Funciones:
Listar productos
Consumir API REST
Interfaz web responsiva
🔐 Configuración de Seguridad (AWS)
Frontend:
HTTP (80)
HTTPS (443)
SSH (22)
Backend:
Puerto API (3000)
Acceso desde frontend
Base de Datos:
Puerto 1433
Acceso solo desde backend (IP privada)
🔄 Comunicación entre Capas
Frontend → Backend → SQL Server
Frontend consume API del backend
Backend consulta SQL Server
SQL Server no expuesto a internet
🐛 Problemas encontrados y soluciones
Problema	Causa	Solución
Backend no conectaba a BD	Security Group bloqueado	Se habilitó puerto 1433
Error Docker build	Dockerfile faltante	Se corrigió estructura
SQL Server no accesible	Encrypt SSMS	Se activó Trust Certificate
Error de red Docker	Red no creada	Se creó my-network
🚀 Comandos utilizados
Docker SQL Server:
docker run -d -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
Crear red Docker:
docker network create my-network
Backend:
docker-compose up -d --build
📸 Evidencias (para entrega)
EC2 en AWS funcionando
Contenedores Docker activos (docker ps)
SQL Server operativo
Backend funcionando
Frontend consumiendo API
Pruebas de conectividad
Capturas de Security Groups
👨‍💻 Autor
Proyecto: ASE251S3_T07
Curso: Despliegue de Aplicaciones en la Nube
Tema: Arquitectura de 3 capas con Docker en AWS
📌 Conclusión

Se implementó exitosamente una arquitectura de 3 capas en AWS utilizando Docker, asegurando comunicación segura entre servicios mediante redes privadas, aplicando buenas prácticas de despliegue, seguridad y contenedores en la nube.