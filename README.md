# Proyecto API REST - Spring Boot (POO)

##  Nombre del proyecto
API REST en Spring Boot con arquitectura en capas (sin base de datos)

## Descripción
Este proyecto es una API REST desarrollada con Spring Boot, aplicando programación orientada a objetos (POO). Los datos se manejan en memoria usando Map (HashMap), sin base de datos. Incluye módulos de Usuarios y Productos con separación en capas (Controller, Service, Repository y DTO).

## Tecnologías utilizadas
- Java 17+
- Spring Boot
- Spring Web
- Maven
- DTOs
- HashMap en memoria
- Arquitectura en capas

## Cómo ejecutar el proyecto
Clonar el repositorio:
git clone https://github.com/TU-USUARIO/TU-REPO.git

Abrir en IntelliJ IDEA y ejecutar la clase:
DemoApplication.java

La API queda disponible en:
http://localhost:8080

##  Endpoints

### Usuario
- GET /usuarios
- GET /usuarios/{id}
- POST /usuarios
- PUT /usuarios/{id}
- DELETE /usuarios/{id}

###  Producto
- GET /productos
- GET /productos/{id}
- POST /productos
- PUT /productos/{id}
- DELETE /productos/{id}

## 📥 Ejemplos JSON

### Usuario (entrada)
{
  "nombre": "Juan",
  "email": "juan@gmail.com"
}

### Usuario (salida)
{
  "id": 1,
  "nombre": "Juan",
  "email": "juan@gmail.com"
}

### Producto (entrada)
{
  "nombre": "Laptop",
  "precio": 2500.0,
  "stock": 5
}

### Producto (salida)
{
  "id": 1,
  "nombre": "Laptop",
  "precio": 2500.0,
  "stock": 5
}

##  Evidencia del uso de IA

### Prompts usados
- Crear proyecto Spring Boot con arquitectura en capas usando Map en memoria
- CRUD de Usuario y Producto con DTOs
- Manejo de errores 400 y 404 con GlobalExceptionHandler
- Documentación de endpoints y JSON

### Qué generó la IA
- Estructura base del proyecto
- Controladores, servicios y repositorios
- DTOs
- Ejemplos de endpoints

### Qué ajustó el grupo
- Organización de paquetes
- Validaciones y nombres
- Ajustes de lógica
- Pruebas en Postman

## 🧪 Evidencia de pruebas

![Postman 1](https://github.com/toxico292008-afk/akeno1212/blob/9aded6b20e9af8bcdf371e2ff64fbc412ae6590c/Captura%20de%20pantalla%202026-04-17%20002139.png)

![Postman 2](https://github.com/toxico292008-afk/akeno1212/blob/9aded6b20e9af8bcdf371e2ff64fbc412ae6590c/Captura%20de%20pantalla%202026-04-17%20002237.png)

![Postman 3](https://github.com/toxico292008-afk/akeno1212/blob/9aded6b20e9af8bcdf371e2ff64fbc412ae6590c/Captura%20de%20pantalla%202026-04-17%20002139.png)

##  Autor
Juan Jose Rodriguez -
Juan David Narvaez-
Fredy Alejandro Olaya-

Proyecto realizado por el grupo de desarrollo - Spring Boot API REST
