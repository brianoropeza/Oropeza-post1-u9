# Unidad 9 — Seguridad en Aplicaciones Web

Sistema de autenticación con **Spring Security 6**, registro de usuarios con
contraseñas hasheadas con `BCryptPasswordEncoder`, login basado en formulario
con `UserDetailsService` que consulta MySQL y autorización diferenciada por
roles `ADMIN` y `USER`.

---

## 1. Requisitos previos

| Herramienta            | Versión recomendada |
|------------------------|---------------------|
| Java JDK               | 17 o superior       |
| Maven                  | 3.8+ (opcional, puedes usar el wrapper) |
| MySQL Server           | 8.x                 |
| Visual Studio Code     | última              |

### Extensiones de VS Code (instalar antes de abrir el proyecto)

1. **Extension Pack for Java** (Microsoft) — incluye `Language Support for Java`, `Debugger`, `Test Runner`, `Maven`, `Project Manager`.
2. **Spring Boot Extension Pack** (VMware) — incluye `Spring Boot Tools`, `Spring Initializr Java Support`, `Spring Boot Dashboard`.

---

## 2. Configurar MySQL

Abre tu cliente MySQL y ejecuta:

```sql
CREATE DATABASE IF NOT EXISTS estudiantes_db
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'appuser'@'localhost' IDENTIFIED BY 'apppass';
GRANT ALL PRIVILEGES ON estudiantes_db.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

> Si tus credenciales son distintas, edita `src/main/resources/application.properties`.

---

## 3. Abrir el proyecto en VS Code

1. `File → Open Folder…` y selecciona la carpeta `seguridad-app`.
2. Espera a que VS Code descargue las dependencias Maven (esquina inferior derecha).
3. Cuando termine, en el panel **Spring Boot Dashboard** aparecerá `seguridad`.

---

## 4. Ejecutar la aplicación

Tienes tres opciones:

### Opción A — Spring Boot Dashboard (recomendada)
1. Abre el panel **Spring Boot Dashboard** en la barra lateral.
2. Click derecho sobre `seguridad` → **Start**.

### Opción B — Run/Debug en VS Code
1. Abre `SeguridadApplication.java`.
2. Click sobre **Run** encima del método `main`.

### Opción C — Terminal
```bash
# En Linux / Mac
./mvnw spring-boot:run

# En Windows
mvnw.cmd spring-boot:run
```

> Si no tienes el wrapper de Maven, usa `mvn spring-boot:run`.

La aplicación queda disponible en **http://localhost:8080**.

---

## 5. Crear el usuario ADMIN (Paso 7)

Hibernate crea la tabla `usuarios` automáticamente al arrancar.
Después insertamos el ADMIN manualmente.

### Forma rápida (usando el script incluido)

Desde la terminal, en la raíz del proyecto:

```bash
mysql -u appuser -p estudiantes_db < insertar_admin.sql
```

Esto crea el usuario:
- **Email:** `admin@universidad.edu`
- **Contraseña:** `admin123`

### Forma alternativa (generar tu propio hash)

Ejecuta el test `GenerarHashTest`:

- En VS Code: abre `src/test/java/com/universidad/seguridad/GenerarHashTest.java`,
  click derecho sobre el método `generarHashAdmin` → **Run Test**.
- En terminal:
  ```bash
  ./mvnw test -Dtest=GenerarHashTest#generarHashAdmin
  ```

Copia el hash impreso en consola y ejecuta en MySQL:

```sql
USE estudiantes_db;
INSERT INTO usuarios (nombre, email, contrasenia, rol, activo)
VALUES ('Administrador', 'admin@universidad.edu',
        '$2a$12$...[tu hash aquí]...', 'ROLE_ADMIN', 1);
```

---

## 6. Pruebas (Checkpoints)

### Checkpoint 1 — Login personalizado
- Navega a `http://localhost:8080/dashboard`.
- Spring Security debe redirigirte a `/login`.
- Verás el formulario personalizado, **no** el de Spring por defecto.

### Checkpoint 2 — Registro y rol USER
1. Ve a `http://localhost:8080/registro` y registra un usuario nuevo.
2. Verifica en MySQL:
   ```sql
   SELECT email, contrasenia, rol FROM usuarios;
   ```
   La columna `contrasenia` debe iniciar con `$2a$12$` (hash BCrypt).
3. Inicia sesión con ese usuario → ver el dashboard con su nombre.
4. Intenta acceder a `http://localhost:8080/admin` → **error 403 Forbidden**.

### Checkpoint 3 — Rol ADMIN y logout
1. Cierra sesión y entra como `admin@universidad.edu` / `admin123`.
2. Visita `/admin` → ves la lista de usuarios.
3. Pulsa **Cerrar Sesión** → vuelves a `/login?logout`.
4. Intenta `/dashboard` → te redirige a `/login`.

---

## 7. Usuarios de prueba

| Rol   | Email                        | Contraseña |
|-------|------------------------------|------------|
| ADMIN | `admin@universidad.edu`      | `admin123` |
| USER  | *(el que registres tú)*      | *(la que elijas)* |

---

## 8. Estructura del proyecto

```
seguridad-app/
├── pom.xml
├── insertar_admin.sql
├── README.md
└── src/
    ├── main/
    │   ├── java/com/universidad/seguridad/
    │   │   ├── SeguridadApplication.java
    │   │   ├── config/
    │   │   │   └── SecurityConfig.java
    │   │   ├── controller/
    │   │   │   └── AuthController.java
    │   │   ├── model/
    │   │   │   └── Usuario.java
    │   │   ├── repository/
    │   │   │   └── UsuarioRepository.java
    │   │   └── service/
    │   │       ├── UsuarioService.java
    │   │       └── UsuarioDetailsService.java
    │   └── resources/
    │       ├── application.properties
    │       ├── static/css/styles.css
    │       └── templates/
    │           ├── dashboard.html
    │           ├── admin/panel.html
    │           └── auth/
    │               ├── login.html
    │               └── registro.html
    └── test/java/com/universidad/seguridad/
        └── GenerarHashTest.java
```

---

## 9. Solución de problemas

| Problema | Causa probable | Solución |
|----------|----------------|----------|
| `Access denied for user 'appuser'` | Credenciales MySQL incorrectas | Ajusta `application.properties` |
| `Communications link failure` | MySQL no está corriendo | Inicia el servicio MySQL |
| `Whitelabel Error Page` al iniciar | Tabla `usuarios` aún no existe | Reinicia la app, Hibernate la crea |
| Login da `error=true` siempre | Hash BCrypt mal copiado | Re-genera con `GenerarHashTest` |
| 403 al entrar como ADMIN | Rol guardado sin prefijo `ROLE_` | Verifica que en BD diga `ROLE_ADMIN` |

---

## 10. Capturas (✅ INCLUIDAS en `capturas/`)

Todas las capturas obligatorias de la rúbrica ya están en la carpeta `capturas/`.
Ver `EVIDENCIAS.md` para el detalle de cada una.

| # | Archivo | Demuestra |
|---|---------|-----------|
| 1 | `01_login_personalizado.png` | Formulario de login propio |
| 2 | `02_dashboard_user.png` | Dashboard como USER |
| 3 | `03_error_403_forbidden.png` | USER bloqueado en `/admin` |
| 4 | `04_hash_bcrypt_mysql.png` | Contraseña hasheada con BCrypt en MySQL |
| 5 | `05_panel_admin.png` | ADMIN accede y ve la lista de usuarios |
| 6 | `06_dashboard_admin.png` | *(bonus)* Dashboard ADMIN con botón extra |

---

## 11. Commits sugeridos

```bash
git init
git add pom.xml src/main/resources/application.properties
git commit -m "feat: dependencias Spring Security y configuracion base"

git add src/main/java/com/universidad/seguridad/model
git add src/main/java/com/universidad/seguridad/repository
git add src/main/java/com/universidad/seguridad/service
git add src/main/java/com/universidad/seguridad/config
git commit -m "feat: entidad Usuario, repositorio, servicios y SecurityConfig"

git add src/main/java/com/universidad/seguridad/controller
git add src/main/resources/templates src/main/resources/static
git add src/test insertar_admin.sql README.md .gitignore
git commit -m "feat: controladores, vistas Thymeleaf y documentacion"
```
