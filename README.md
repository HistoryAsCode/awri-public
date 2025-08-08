# AWRI Public - Public Interface

This repository contains the public-facing API and search interface for the American War Records Index (AWRI) project.

## Purpose
- RESTful API for researchers
- Public search interface
- Data export capabilities
- Source citation system

## Structure
```
awri-public/
├── api/             # RESTful API endpoints
├── frontend/        # Public web interface
├── database/        # Read-optimized views
├── exports/         # Data export tools
└── docs/           # API documentation
```

## API Endpoints
- `/api/v1/search` - Unified search
- `/api/v1/wwii/*` - WWII-specific data
- `/api/v1/korea/*` - Korea-specific data
- `/api/v1/sources/*` - Source documents

## Setup
See SETUP.md for deployment instructions.