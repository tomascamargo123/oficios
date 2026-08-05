# Oficios

## Levantar el server

1. Instala las dependencias de PHP:

   ```bash
   composer install
   ```

2. Crea el archivo de entorno:

   ```bash
   cp .env.example .env
   ```

3. Genera la llave de la aplicación:

   ```bash
   php artisan key:generate
   ```

4. Crea la base SQLite local:

   ```bash
   touch database/database.sqlite
   ```

5. Actualiza `DB_DATABASE` en `/home/runner/work/oficios/oficios/.env` para que apunte a la ruta absoluta de ese archivo. Ejemplo:

   ```env
   DB_CONNECTION=sqlite
   DB_DATABASE=/home/runner/work/oficios/oficios/database/database.sqlite
   ```

6. Inicia el servidor:

   ```bash
   php artisan serve
   ```

La aplicación quedará disponible por defecto en `http://127.0.0.1:8000`.
