# 🌿 ClauNatura — Sistema de Gestión de Ventas e Inventario

Sistema web desarrollado para digitalizar y automatizar la operación comercial de una empresa de productos naturales. Permite gestionar ventas, inventario, clientes, proveedores y reportes administrativos con control de acceso por roles.

---

## 👨‍💻 Datos del equipo

| Campo | Detalle |
|-------|---------|
| **Institución** | Instituto Tecnológico de Zacatepec |
| **Materia** | Ingeniería de Software |
| **Grupo / Equipo** | XB — Equipo 18 |
| **Alumno 1** | Quevedo Enríquez Daniel |
| **Alumno 2** | Aguilar Román José Luis |
| **Docente** | Bustillos Gaytán Claudia Gabriela |
| **Periodo** | 13 de abril – 8 de mayo de 2026 |

---

## 🛠️ Tecnologías utilizadas

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP 8
- **Base de datos:** MySQL 8
- **Servidor local:** XAMPP (Apache + MySQL)
- **Autenticación:** Sesiones PHP + bcrypt (`password_hash` / `password_verify`)

---

## 📁 Estructura del proyecto (Módulo 0)

```
claunatura/
│
├── frontend/
│   ├── index.php               ← Pantalla de selección de rol
│   ├── pin.php                 ← Teclado PIN con validación
│   └── css/
│       └── auth.css            ← Estilos de las pantallas de acceso
│
├── backend/
│   ├── login.php               ← Lógica de autenticación con PDO
│   ├── menu.php                ← Menú principal según rol
│   └── includes/
│       ├── conexion.php        ← Conexión PDO a MySQL
│       ├── auth.php            ← Control de sesión y funciones de rol
│       └── seleccionar_rol.php ← Procesa y valida el rol seleccionado
│
├── database/
│   └── claunatura_bd.sql       ← Script de creación de base de datos
│
└── README.md
```

---

## 🔐 Módulo M0 — Acceso y Autenticación

El módulo de acceso controla quién puede ingresar al sistema y qué funciones puede ver según su perfil.

### Roles disponibles

| Rol | Acceso |
|-----|--------|
| 👤 **Administrador** | Clientes, ventas, inventario, compras, reportes y administración |
| 🛒 **Vendedor** | Ventas, pagos, saldos y comprobantes |
| 📦 **Encargado de Inventario** | Inventario, reposición, proveedores y órdenes de compra |

### Flujo de autenticación

1. El usuario abre el sistema y ve tres botones de selección de rol (`index.php`)
2. Al elegir un rol, este se guarda en sesión (`seleccionar_rol.php`)
3. Se muestra el teclado PIN numérico de 4 dígitos (`pin.php`)
4. El PIN se envía por POST a `login.php`, que lo verifica con `password_verify()` contra el hash bcrypt de la base de datos
5. Si es correcto: se inicia sesión con `session_start()`, se guarda el rol en `$_SESSION` y se redirige al menú
6. Si es incorrecto: se muestra mensaje de error y se bloquea el acceso tras 3 intentos fallidos

---

## 🗄️ Base de datos

La base de datos es `claunatura_db`. Para el módulo M0 se utiliza únicamente la tabla `usuario`:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id_usuario` | INT PK | Identificador único |
| `nombre_usuario` | VARCHAR(100) | Nombre del usuario |
| `rol` | ENUM | ADMIN / VENDEDOR / INVENTARIO |
| `pin` | VARCHAR(255) | Hash bcrypt del PIN |
| `activo` | BOOLEAN | 1 = puede iniciar sesión |

---

## ⚙️ Cómo ejecutar el proyecto

1. Instalar [XAMPP](https://www.apachefriends.org/) y activar **Apache** y **MySQL**
2. Copiar la carpeta `claunatura/` dentro de `C:/xampp/htdocs/`
3. Abrir **phpMyAdmin** en `http://localhost/phpmyadmin`
4. Crear la base de datos `claunatura_db` y ejecutar el script `database/claunatura_bd.sql`
5. Ejecutar `frontend/generar_usuarios.php` una sola vez para crear los usuarios de prueba con PIN encriptado
6. Abrir el sistema en `http://localhost/claunatura/frontend/index.php`

---

## 🎬 Videos de demostración

| Semana | Módulo | Video |
|--------|--------|-------|
| Semana 1 | M0 — Acceso y Autenticación | [Agregar link] |
| Semana 2 | M3 — Clientes / M4 — Inventario | Pendiente |
| Semana 3 | M1 — Ventas / M2 — Pagos | Pendiente |
| Semana 4 | M5 — Reposición / M6 — Compras / M7 — Reportes | Pendiente |

---

## 📋 Avance por semanas

| Semana | Módulos | Estado |
|--------|---------|--------|
| Sem. 1 — 13 al 17 abr | M0 Acceso y Autenticación | ✅ Completado |
| Sem. 2 — 20 al 24 abr | M3 Clientes + M4 Inventario | 🔄 En proceso |
| Sem. 3 — 27 abr al 1 may | M1 Ventas + M2 Pagos | ⏳ Pendiente |
| Sem. 4 — 4 al 8 may | M5 Reposición + M6 Compras + M7 Reportes | ⏳ Pendiente |

---

*Instituto Tecnológico de Zacatepec — Ingeniería de Software — 2026*
