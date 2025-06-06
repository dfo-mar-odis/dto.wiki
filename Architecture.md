# Architecture

This document provides an overview of the DTO Viewer's technical architecture, including system components, data flow, and key design decisions.

## System Overview

The DTO Viewer is a Django-based web application that visualizes marine temperature data and species thermal emergence patterns. It combines geospatial data processing, time-series analysis, and interactive web mapping.

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
        Leaflet[Leaflet.js Maps]
        Bootstrap[Bootstrap UI]
    end
    
    subgraph "Application Layer"
        Django[Django Server]
        GeoServer[GeoServer]
        Static[Static Files]
    end
    
    subgraph "Data Layer"
        PostGIS[(PostGIS Database)]
        NetCDF[NetCDF Files]
        CSV[CSV Data]
    end
    
    Browser --> Django
    Browser --> GeoServer
    Browser --> Static
    Leaflet --> GeoServer
    Django --> PostGIS
    GeoServer --> PostGIS
    GeoServer --> NetCDF
```

## Technology Stack

### Backend
- **Django 4.2**: Web framework providing MVC architecture
- **Python 3.11**: Core programming language
- **GeoDjango**: Spatial extensions for geographic data
- **Celery**: Asynchronous task processing (future implementation)

### Database
- **PostgreSQL 15**: Primary database
- **PostGIS 3.3**: Spatial database extensions
- **TimescaleDB**: Time-series optimization (optional)

### Geospatial Services
- **GeoServer 2.24**: Map tile server for WMS/WFS services
- **GDAL/OGR**: Geospatial data processing libraries
- **Proj**: Coordinate transformation library

### Frontend
- **Leaflet 1.9**: Interactive map library
- **Bootstrap 5**: UI framework
- **jQuery**: DOM manipulation and AJAX
- **Chart.js**: Data visualization

### Infrastructure
- **Docker**: Containerization
- **Docker Compose**: Multi-container orchestration
- **Nginx**: Reverse proxy (production)
- **Gunicorn**: WSGI server (production)

## Core Components

### 1. Django Application

```
dto-django/
├── config/              # Django configuration
│   ├── settings/        # Environment-specific settings
│   ├── urls.py          # URL routing
│   └── wsgi.py          # WSGI entry point
├── core/                # Main application
│   ├── models.py        # Data models
│   ├── views.py         # View controllers
│   ├── api.py           # REST endpoints
│   └── services/        # Business logic
├── static/              # Static assets
│   ├── js/              # JavaScript files
│   ├── css/             # Stylesheets
│   └── images/          # Image assets
└── templates/           # HTML templates
```

### 2. Data Models

```mermaid
erDiagram
    Species ||--o{ SpeciesThermalRange : has
    MPA ||--o{ TemperatureTimeseries : contains
    MPA ||--o{ SpeciesOccurrence : hosts
    Species ||--o{ SpeciesOccurrence : found_in
    
    Species {
        int id
        string scientific_name
        string common_name
        json metadata
    }
    
    SpeciesThermalRange {
        int species_id
        float temp_min
        float temp_max
        float depth_min
        float depth_max
    }
    
    MPA {
        int id
        string name
        geometry polygon
        float area_km2
    }
    
    TemperatureTimeseries {
        int mpa_id
        date date
        float temperature
        float depth
        string data_source
    }
```

### 3. GeoServer Integration

GeoServer provides WMS (Web Map Service) layers for:
- Ocean temperature rasters
- MPA boundaries
- Species distribution data
- Bathymetry layers

Configuration stored in:
```
geoserver/
├── data_dir/
│   ├── workspaces/      # Layer definitions
│   ├── styles/          # SLD styling
│   └── gwc/             # Tile cache
└── config/              # Server configuration
```

## Data Flow

### 1. Temperature Data Pipeline

```mermaid
sequenceDiagram
    participant NetCDF as GLORYS NetCDF
    participant R as R Script
    participant CSV as CSV Files
    participant Django as Django Loader
    participant DB as PostGIS
    
    NetCDF->>R: Read temperature data
    R->>R: Extract MPA regions
    R->>R: Calculate statistics
    R->>CSV: Write timeseries
    CSV->>Django: Load CSV files
    Django->>DB: Store in database
```

### 2. Map Visualization Flow

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Django
    participant GeoServer
    participant PostGIS
    
    User->>Browser: Select date/layer
    Browser->>Django: Request page data
    Django->>PostGIS: Query metadata
    Django->>Browser: Return HTML/JSON
    Browser->>GeoServer: Request WMS tiles
    GeoServer->>PostGIS: Query spatial data
    GeoServer->>Browser: Return map tiles
    Browser->>User: Display updated map
```

### 3. Species Analysis Flow

```mermaid
flowchart LR
    A[Temperature Data] --> B[Calculate Exceedance]
    C[Species Ranges] --> B
    B --> D[Thermal Emergence Score]
    D --> E[Visualization]
    E --> F[Map Overlay]
    E --> G[Time Series Chart]
```

## API Design

### RESTful Endpoints

```
/api/v1/
├── species/                 # Species list and details
├── mpas/                    # MPA boundaries and metadata
├── temperature/             # Temperature timeseries
│   ├── timeseries/         # Raw data
│   └── statistics/         # Aggregated stats
├── analysis/               # Computed results
│   ├── thermal-emergence/  # Species risk scores
│   └── trends/            # Temperature trends
└── layers/                # Map layer configuration
```

### Response Format

```json
{
    "status": "success",
    "data": {
        "type": "FeatureCollection",
        "features": [...]
    },
    "metadata": {
        "count": 100,
        "timestamp": "2024-01-01T00:00:00Z"
    }
}
```

## Security Architecture

### Authentication & Authorization
- Django's built-in authentication system
- Session-based authentication for web interface
- Token authentication for API access (future)
- Role-based permissions (admin, researcher, public)

### Data Security
- HTTPS encryption in production
- Database credentials in environment variables
- Input validation and sanitization
- CORS configuration for API access

## Performance Considerations

### Database Optimization
- Spatial indices on geometry columns
- Time-based partitioning for temperature data
- Materialized views for complex queries
- Connection pooling

### Caching Strategy
- GeoServer tile caching for map layers
- Django cache framework for API responses
- Browser caching for static assets
- CDN for production deployment

### Scalability
- Horizontal scaling via Docker Swarm/Kubernetes
- Read replicas for database
- Async processing with Celery
- Load balancing with Nginx

## Deployment Architecture

### Development
```mermaid
graph LR
    Dev[Developer] --> PyCharm[PyCharm Pro]
    PyCharm --> Docker[Docker Compose]
    Docker --> LocalDB[(Local PostGIS)]
    Docker --> LocalGeo[Local GeoServer]
```

### Production
```mermaid
graph TB
    subgraph "Internet"
        Users[Users]
        CDN[CDN]
    end
    
    subgraph "DMZ"
        LB[Load Balancer]
        Nginx[Nginx Proxy]
    end
    
    subgraph "Application Tier"
        Django1[Django Instance 1]
        Django2[Django Instance 2]
        GeoServer1[GeoServer 1]
    end
    
    subgraph "Data Tier"
        PGMaster[(PostgreSQL Master)]
        PGReplica[(PostgreSQL Replica)]
        FileStore[File Storage]
    end
    
    Users --> CDN
    CDN --> LB
    LB --> Nginx
    Nginx --> Django1
    Nginx --> Django2
    Nginx --> GeoServer1
    Django1 --> PGMaster
    Django2 --> PGReplica
    GeoServer1 --> PGReplica
    GeoServer1 --> FileStore
```

## Development Patterns

### Code Organization
- **Models**: Domain logic and data validation
- **Views**: HTTP request handling
- **Services**: Business logic layer
- **Serializers**: Data transformation
- **Utils**: Shared utilities

### Testing Strategy
- Unit tests for models and services
- Integration tests for API endpoints
- Selenium tests for UI functionality
- Performance tests for data queries

### Version Control
- Git-flow branching strategy
- Feature branches for development
- Pull requests for code review
- Semantic versioning for releases

## Configuration Management

### Environment Variables
```bash
# Database
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=dto_viewer

# Django
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost

# GeoServer
GEOSERVER_URL=http://localhost:8080/geoserver
GEOSERVER_ADMIN_USER=admin
GEOSERVER_ADMIN_PASSWORD=geoserver
```

### Settings Structure
```
config/
├── settings/
│   ├── base.py      # Common settings
│   ├── local.py     # Development
│   ├── staging.py   # Staging environment
│   └── production.py # Production
```

## Monitoring and Logging

### Application Monitoring
- Django Debug Toolbar (development)
- Sentry for error tracking
- Prometheus metrics
- Health check endpoints

### Logging Configuration
```python
LOGGING = {
    'version': 1,
    'handlers': {
        'file': {
            'class': 'logging.FileHandler',
            'filename': 'logs/django.log',
        },
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file', 'console'],
            'level': 'INFO',
        },
    },
}
```

## Future Architecture Considerations

### Planned Enhancements
1. **Microservices Migration**: Separate temperature processing service
2. **Real-time Updates**: WebSocket support for live data
3. **Machine Learning Pipeline**: Species prediction models
4. **Mobile API**: React Native companion app

### Technology Upgrades
- Migrate to Django 5.0 when stable
- Implement GraphQL API
- Add Elasticsearch for full-text search
- Integrate cloud storage (S3/Azure Blob)

## References

- [Django Documentation](https://docs.djangoproject.com/)
- [GeoServer User Manual](https://docs.geoserver.org/)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Development Credits

This application was developed by Patrick Upson/ODIS with architectural design 
and implementation assistance from Claude (Anthropic). The modular JavaScript 
architecture, API design, and documentation structure were developed through 
collaborative sessions in December 2024.