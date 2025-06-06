# Digital Twin Ocean (DTO) Viewer Setup Guide

## Overview
This guide will help you set up the DTO Viewer for local development or production data access.

## Prerequisites

Before you begin, ensure you have:
- Docker Desktop installed and running
- PyCharm Professional (for Docker Compose integration)
- Git
- Access to environment variables (contact team lead for production values)

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/dfo-mar-odis/dto.git
   cd dto
   ```

2. Choose your setup:
   - **Local Development**: Full local environment with database
   - **Production Data Access**: Connect to production database (for data loading only)

## Docker Setup

### Understanding the Docker Compose Files

The project includes three Docker Compose configurations:

| File | Purpose | When to Use |
|------|---------|-------------|
| `docker-compose.yml` | Production webserver | Loading data to production DB |
| `docker-compose-local.yml` | Local development | Testing and development |
| `docker-compose-[third].yml` | [Describe the third one] | [When to use it] |

⚠️ **Warning**: Never modify `docker-compose.yml` - it's for production use only.

### Environment Variables

Create a `.env` file in the project root with these variables:

```env
# Django Settings
SECRET_KEY=your-secret-key-here
DJANGO_LOG_FILE=error.log
DJANGO_LOG_LEVEL=DEBUG
DJANGO_SETTINGS_MODULE=config.django.local  # or config.django.production

# Database Settings
PGUSER=postgres
PGPASSWORD=postgres
PGDATABASE=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=postgres

# PostGIS Settings
POSTGIS_ADDR=dto-postgis  # for local, or production address
POSTGIS_PORT=5432
```

💡 **Tip**: For local development, you can use the default PostgreSQL values shown above.

## PyCharm Setup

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

## Loading Initial Data

See [Data Loading Guide](./Data-Loading) for instructions on:
- Loading GLORYS12V1 temperature data
- Importing MPA polygons
- Setting up species thermal data

## Troubleshooting

### Common Issues

**Docker containers won't start:**
- Ensure Docker Desktop is running
- Check environment variables are set correctly
- Review logs: `docker-compose logs`

**Database connection errors:**
- Verify POSTGIS_ADDR matches your setup
- Check database credentials
- Ensure database container is running (for local setup)

**PyCharm can't find interpreter:**
- Rebuild containers: `docker-compose down && docker-compose up --build`
- Invalidate PyCharm caches: File → Invalidate Caches

## Next Steps

- [Understanding the Architecture](./Architecture)
- [Working with the Frontend](./Frontend-Guide)
- [API Documentation](./API-Reference)

## Getting Help

- Check existing [issues](https://github.com/dfo-mar-odis/dto/issues)
- Contact the development team
- Review [troubleshooting guide](./Troubleshooting)

