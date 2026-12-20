# 🦀 MVC Proyecto Cangrejo 2001

Sistema de gestión de préstamos desarrollado con **PHP, MySQL, POO y el patrón de diseño MVC**, siguiendo la metodología y buenas prácticas del curso de Carlos Alfaro.

## 🚀 Tecnologías Utilizadas
- **Backend:** PHP 8.x (POO, PDO, Encriptación AES-256-CBC)
- **Base de Datos:** MySQL / MariaDB
- **Frontend:** HTML5, CSS3, Bootstrap Material Design, Font Awesome 5
- **JavaScript:** jQuery, AJAX, SweetAlert2
- **Control de Versiones:** Git + GitHub (SSH)

## 📂 Estructura del Proyecto
- `/config`: Constantes y configuración del servidor/BD.
- `/controladores`: Lógica de negocio y manejo de peticiones.
- `/modelos`: Conexión a BD y consultas (heredan de `mainModel`).
- `/vistas`: Plantillas, contenidos dinámicos y assets (CSS/JS).
- `/ajax`: Peticiones asíncronas para una experiencia sin recargas.

## ⚙️ Instalación Local
1. Clonar el repositorio en `/opt/lampp/htdocs/`
2. Configurar la base de datos en `config/SERVER.php` (crear archivo a partir de ejemplo).
3. Importar el esquema SQL en phpMyAdmin.
4. Acceder a `http://localhost/MVC2/`

## 🔐 Seguridad
- Contraseñas encriptadas con OpenSSL (AES-256-CBC).
- Protección contra inyección SQL mediante consultas preparadas (PDO).
- Limpieza de cadenas de entrada para prevenir XSS.

---
*Desarrollado con 🦀 por cangrejo2001*
*Siguiendo un tutorial de Carlos Alfaro*
