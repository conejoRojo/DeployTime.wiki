# Getting Started

## Requisitos
- Docker + Docker Compose (para backend)
- Node.js + npm (para desktop)

## Backend (API)
1) Ir a la carpeta del backend:
   cd backend

2) Levantar servicios:
   docker-compose up -d

3) Ejecutar migraciones y seeders:
   docker-compose exec app php artisan migrate --seed

4) API:
   http://localhost:8000

Usuarios de prueba (según README):
- Admin: admin@deploytime.com / admin123
- Colaborador 1: juanchi@deploytime.com / colaborador123
- Colaborador 2: lautaro@deploytime.com / colaborador123

## Desktop (Electron)
1) Ir a la carpeta del desktop:
   cd desktop

2) Instalar dependencias:
   npm install

3) Ejecutar en desarrollo:
   npm run dev

Nota: la app se ejecuta en la bandeja del sistema (system tray).
