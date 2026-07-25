# Hotel Proyect

Sitio web de gestión hotelera: páginas públicas de reservas y habitaciones, panel de administración y módulo de limpieza, con backend en PHP.

## Funcionalidades

**Público**
- Página principal, habitaciones y contacto
- Login, registro y recuperación de contraseña

**Admin**
- Gestión de habitaciones y usuarios
- Reportes

**Limpieza**
- Estado de habitaciones, productos y reabastecimiento

**Backend (PHP)**
- Conexión a base de datos, login/logout, registro y reservas

## Stack

- HTML / CSS / JavaScript
- PHP (`php/`) para autenticación y reservas
- Base de datos vía `php/conexion.php`

## Estructura

```
index.html
pages/            # contacto, habitaciones, login, registro, recuperar, limpieza*
admin/            # admin, habitaciones, usuarios, reportes
includes/         # header, footer
css/              # estilos por página
php/              # conexion, login, logout, registro, reservas
imagenes/
```

## Ejecutar localmente

Requiere un servidor con PHP (ej. XAMPP/MAMP o `php -S`) y una base de datos configurada en `php/conexion.php`.

```bash
php -S localhost:8000
```
