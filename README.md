# LiterAlura - Spring Boot + Java 17 + PostgreSQL

## Requisitos
- Java 17
- Maven
- PostgreSQL

## Configuración de la base de datos
```sql
CREATE DATABASE literalura;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE literalura TO postgres;
```

## Ejecución
```bash
./mvnw spring-boot:run
```

## Funcionalidades
1. Buscar libro por título.
2. Listar libros registrados.
3. Listar autores registrados.
4. Listar autores vivos en un año específico.
5. Listar libros por idioma.
