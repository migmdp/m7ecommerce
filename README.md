# TechStore (m7final)

## Repositorio
- **GitHub:** (https://github.com/migmdp/m7ecommerce)

## Ejecución local

### Requisitos
- Java 21
- Maven 3.9+
- PostgreSQL 14+

### Configuración (application.properties)
Ajusta las credenciales si tu entorno es distinto:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/m7final_db
spring.datasource.username=postgres
spring.datasource.password=admin
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

spring.sql.init.mode=always
spring.sql.init.encoding=UTF-8

spring.thymeleaf.cache=false
server.port=8080

spring.security.debug=true
logging.level.org.springframework.security=DEBUG
logging.file.name=logs/app.log
```

### Iniciar la aplicación
```bash
mvn clean compile
mvn spring-boot:run
```

Abrir en el navegador:
- http://localhost:8080

## Rutas principales

### Públicas
- `/` — Catálogo
- `/login` — Login
- `/register` — Registro

### Usuario autenticado (CLIENT)
- `/cart` — Carrito

### Admin (ADMIN)
- `/admin/products` — Listado de productos
- `/admin/products/new` — Crear producto
- `/admin/products/{id}/edit` — Editar producto

## Credenciales de prueba
- **ADMIN:** admin/123456
- **CLIENT:** josefina/123456
