# api-tareas - GL10 - INF560
 
API REST publica construida con Laravel 13 y PostgreSQL.
 
## Requisitos
- PHP 8.3+
- Composer
- PostgreSQL
 
## Instalacion
```bash
git clone https://github.com/TaniaCruz-mura/api-tareas.git
cd api-tareas
composer install
cp .env.example .env
# Editar .env con tus credenciales de PostgreSQL
php artisan key:generate
php artisan migrate
php artisan serve
```
 
## Endpoints
 
| Metodo | Ruta             | Descripcion                  |
|--------|------------------|------------------------------|
| GET    | /api/tareas      | Listar tareas (paginadas)    |
| POST   | /api/tareas      | Crear una nueva tarea        |
| GET    | /api/tareas/{id} | Ver una tarea especifica     |
| PUT    | /api/tareas/{id} | Actualizar una tarea         |
| DELETE | /api/tareas/{id} | Eliminar una tarea (204)     |
 
## Cabecera requerida
Accept: application/json
