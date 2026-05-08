# 🎫 HelpDesk TI — Sistema de Tickets de Soporte

Sistema web de gestión de incidencias de soporte técnico nivel 1, desarrollado como herramienta para el registro, seguimiento y resolución de tickets en entornos corporativos.

![Estado](https://img.shields.io/badge/estado-funcional-brightgreen)
![Tecnología](https://img.shields.io/badge/tech-HTML%20%7C%20CSS%20%7C%20JavaScript-blue)
![Nivel](https://img.shields.io/badge/nivel-soporte%20N1-orange)

---

## 📋 Descripción

Aplicación de una sola página (SPA) que simula un sistema de mesa de ayuda real, con funcionalidades de creación, seguimiento y cierre de tickets de soporte técnico. Los datos se persisten en `localStorage`, por lo que no requiere servidor ni base de datos.

## ✨ Funcionalidades

- ✅ **Crear tickets** con título, descripción, usuario, área, categoría y prioridad
- ✅ **Dashboard de estadísticas** en tiempo real (total, abiertos, en proceso, resueltos)
- ✅ **Filtrar y buscar** tickets por estado, prioridad y texto libre
- ✅ **Panel de detalle** lateral con toda la información del ticket
- ✅ **Cambiar estado** del ticket (Abierto → En proceso → Resuelto → Cerrado)
- ✅ **Eliminar tickets**
- ✅ **Persistencia local** con localStorage

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la aplicación |
| CSS3 | Estilos, variables CSS, layout responsivo |
| JavaScript (Vanilla) | Lógica, DOM, localStorage |
| Google Fonts (IBM Plex) | Tipografía |

## 🚀 Cómo usar

1. Clona el repositorio:
```bash
git clone https://github.com/sebastiansalas/helpdesk-ti.git
cd helpdesk-ti
```

2. Abre `index.html` en tu navegador:
```bash
# En Linux/Mac
open index.html

# O simplemente arrastra el archivo al navegador
```

> No requiere instalación ni servidor. Funciona directamente en el navegador.

## 📁 Estructura del proyecto

```
helpdesk-ti/
├── index.html      # Aplicación completa (HTML + CSS + JS)
└── README.md       # Documentación
```

## 📸 Capturas de pantalla

> Panel principal con estadísticas y listado de tickets
> Panel de detalle con opciones de cambio de estado

## 🎯 Contexto de desarrollo

Proyecto personal desarrollado para aplicar conocimientos de soporte técnico de primer nivel. Refleja flujos reales de una mesa de ayuda: creación de incidencias, asignación de prioridades, seguimiento y cierre de tickets.

## 👤 Autor

**Sebastián David Salas Macia**
Estudiante de Ingeniería de Sistemas — Fundación Universitaria de Compensar
📧 saladsebastian3@gmail.com
