# 🏫 Práctica: Servidores Web para un Centro Educativo

> **Despliegue y administración de Apache2 y Nginx en Ubuntu Server (Proxmox VE)**  
> **Entrega:** 11 de diciembre · **Estado:** Completado y listo para exposición

---

## 📌 Datos del Proyecto

| Campo | Detalle |
| :--- | :--- |
| **Módulo / Asignatura** | Servicios en Red e Internet / Implantación de Aplicaciones Web |
| **Curso** | 1.er Trimestre |
| **Entorno de virtualización** | Proxmox VE — Máquina Virtual Ubuntu |
| **Servidores web** | Apache2 (puerto `80`) y Nginx (puerto `8080`) |
| **Dominios configurados** | `centro.intranet` · `departamentos.centro.intranet` · `servidor2.centro.intranet` |
| **Fecha de entrega** | 11 de diciembre |

---

## 🎯 Resumen de lo Implementado

* **Resolución de nombres local (`/etc/hosts`):** Mapeo de los dominios internos del instituto hacia la máquina virtual.
* **Pila LAMP y WordPress (`centro.intranet`):** Instalación de Apache2, PHP, MySQL (`wordpress_db`) y despliegue de WordPress.
* **Aplicación Python con WSGI y seguridad (`departamentos.centro.intranet`):** Ejecución de `app.wsgi` mediante `mod_wsgi` protegida con autenticación básica (`.htpasswd`).
* **Análisis de tráfico con AWStats:** Procesamiento de registros de acceso (`centro_access.log`) y consulta de estadísticas vía CGI.
* **Segundo servidor en Nginx (`servidor2.centro.intranet:8080`):** Configuración en el puerto `8080`, ejecución de PHP mediante `PHP-FPM` y acceso a `phpMyAdmin`.

---

## 📂 Estructura del Repositorio

```text
.
├── TRABAJO.md          # Documentación técnica paso a paso de la práctica
└── PORTADA.md         # Portada y resumen ejecutivo del repositorio
