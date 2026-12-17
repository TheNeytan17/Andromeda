# Andromeda

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![PHP](https://img.shields.io/badge/API-PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Ollama](https://img.shields.io/badge/AI-Ollama-000000?logo=ollama&logoColor=white)

> Sistema de gestión de tickets de soporte con un asistente de IA (LLM local vía Ollama) para auto-triage.

**Autor:** Neitan Morales

---

## Sobre el proyecto

Andromeda centraliza la atención de soporte técnico: los usuarios crean tickets, los técnicos los atienden y un asistente de IA los clasifica y prioriza automáticamente usando un LLM local servido con [Ollama](https://ollama.com).

## Funcionalidades

- Autenticación con JWT y roles (usuario, técnico, administrador)
- Gestión de tickets: categorías, prioridades, estados y asignación a técnicos
- SLAs y seguimiento de tiempos de respuesta
- Auto-triage con IA: categoría y prioridad sugeridas al crear un ticket
- Notificaciones, adjuntos de imágenes y valoración del servicio

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Frontend (`app/`) | React 19, Vite, Tailwind CSS 4, shadcn/ui, i18next, React Router |
| API (`api/`) | PHP, Composer (firebase/php-jwt), MySQL |
| IA | Ollama (LLM local) |

## Estructura del repositorio

```text
Andromeda/
├── api/          # API REST en PHP (controllers, models, routes, middleware, database)
│   └── database/ # Script SQL de la base de datos
└── app/          # SPA en React (src, i18n, public)
```

## Requisitos previos

- Node.js 20+
- PHP 8+ con Composer
- MySQL
- Ollama con un modelo descargado (para el auto-triage)

## Instalación

### API

```bash
cd api
composer install
# Importar api/database/AndromedaScript.sql en MySQL
# Configurar las credenciales de la base de datos
```

### Frontend

```bash
cd app
npm install
npm run dev
```

## Variables de entorno

El frontend lee su configuración desde `app/.env`. No subas credenciales reales al repositorio: mantené tu `.env` local fuera de git.

## Licencia

Distribuido bajo la licencia MIT. Ver [LICENSE](./LICENSE).
