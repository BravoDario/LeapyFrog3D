# LeapyFrog3D

## Ejecutar con Docker

Necesitas Docker Desktop con Docker Compose habilitado. Desde la carpeta raíz del proyecto:

1. Crea tu archivo local de variables de entorno y cambia la contraseña de ejemplo:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Construye y levanta la aplicación:

   ```powershell
   docker compose up --build
   ```

3. Abre <http://localhost:8080>.

Compose levanta PostgreSQL, la API .NET y el cliente React. La base de datos se conserva en el volumen `postgres_data` aunque detengas los contenedores con `docker compose down`. Para borrar también los datos de la base, usa `docker compose down -v`.

La API recibe su cadena de conexión desde Compose; no se guardan credenciales de base de datos en `appsettings.json`. Para ejecutar el backend directamente en desarrollo, configura la cadena local con User Secrets:

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=leapyfrog3d;Username=TU_USUARIO;Password=TU_CLAVE" --project .\LeapyFrog3D.Server
```
