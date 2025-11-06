# Evidencia 3 — IAC (Spring MVC + JDBC + MariaDB)

Aplicación web con patrón **CSR (Controller–Service–Repository)** que calcula el **Índice de Adiposidad Corporal (IAC)**, guarda registros en MariaDB, expone **servicios REST**, tareas **programadas** y **notificaciones asíncronas**, y muestra **gráficas** de distribución (general, hombres, mujeres).

## Tecnologías
- Java 8, Spring 5.3.39 (webmvc, jdbc, aop), Jackson 2.17.2
- MariaDB Driver, JSTL, Chart.js
- GlassFish 5, NetBeans 27

## Estructura (CSR)
- `controller/` JSP MVC
- `rest/` API REST JSON
- `service/` negocio y validaciones
- `repository/` JDBC (DAO)
- `config/` beans y `ViewResolver`

## Validaciones “realistas”
- `altura_m`: 1.2 – 2.5
- `cadera_cm`: 50 – 160
- `sexo`: Masculino/Femenino
- `nombre`: 1–100 caracteres

## Endpoints REST
- `GET  /api/iac` — lista todos
- `GET  /api/iac/{id}` — un registro
- `POST /api/iac` — crea (JSON: nombre, sexo, altura_m, cadera_cm)
- `PUT  /api/iac/{id}` — actualiza (recalcula IAC y categoría)
- `DELETE /api/iac/{id}` — elimina
- `GET  /api/iac/estadisticas` — totales y conteos por categoría (general/hombres/mujeres)

## Vistas
- `/` formulario (HTML5 con min/max)
- `/resultado` detalle post-cálculo (botón **Editar**)
- `/listar` tabla + **3 gráficas de pastel** (general, hombres, mujeres)

## BD
```sql
CREATE DATABASE IF NOT EXISTS evidencia3
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE evidencia3;

CREATE TABLE IF NOT EXISTS iac_registro(
  id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  sexo VARCHAR(20) NOT NULL,
  altura_m DOUBLE NOT NULL,
  cadera_cm DOUBLE NOT NULL,
  iac DOUBLE NOT NULL,
  categoria VARCHAR(30) NOT NULL
);
