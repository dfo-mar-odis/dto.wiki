### Creating the Virtual Environment

1. **Ensure Docker Desktop is running**

2. **Open PyCharm Settings**
   - File → Settings → Project: digital_twin_ocean → Python Interpreter
   
   ![Python Interpreter Settings](https://github.com/user-attachments/assets/0586d70d-40d6-4b6f-ac2a-74db0dd9783c)

3. **Add Docker Compose Interpreter**
   - Click "Add Interpreter" → "On Docker Compose"
   
   ![Add Interpreter](https://github.com/user-attachments/assets/0fc07d39-a6d9-47ef-adb6-78c6a5632da8)

4. **Configure Docker Compose Target**
   
   ![Docker Compose Configuration](https://github.com/user-attachments/assets/97a5fa6a-f57f-4bd9-b825-f3345ebffc4d)
   
   - **Configuration file**: Choose based on your needs:
     - Local development: `docker-compose-local.yml`
     - Production data access: `docker-compose.yml`
   
   - **Project name**: Use descriptive names:
     - `dto-local` for local development
     - `dto-remote` for production database access
   
   - **Environment variables**: 
     - Copy the semicolon-separated string below
     - Paste into the Environment variables field
     - Do NOT use quotation marks around values

### Environment Variable Strings

**For Local Development:**
```
DJANGO_LOG_FILE=error.log;DJANGO_LOG_LEVEL=DEBUG;DJANGO_SETTINGS_MODULE=config.django.local;PGDATABASE=postgres;PGPASSWORD=postgres;PGUSER=postgres;POSTGIS_ADDR=dto-postgis;POSTGIS_PORT=5432;POSTGRES_DB=postgres;POSTGRES_PASSWORD=postgres;POSTGRES_USER=postgres;SECRET_KEY=secret
```

⚠️ **Important**: Set environment variables before PyCharm downloads images and creates containers. Missing variables will cause setup to fail.

## Verifying Your Setup

1. **Check Docker containers are running:**
   ```bash
   docker ps
   ```
   You should see containers for the web server and database (if using local).

2. **Test the application:**
   - Local: http://localhost:8000
   - Check logs: `docker-compose logs -f web`

3. **Run Django migrations (local setup only):**
   ```bash
   docker-compose -f docker-compose-local.yml exec web python manage.py migrate
   ```