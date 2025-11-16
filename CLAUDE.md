# CLAUDE.md - AI Assistant Guide for Electron Release Server

This document provides comprehensive guidance for AI assistants working with the Electron Release Server codebase.

## Project Overview

**Electron Release Server** is a Node.js web application that hosts and serves releases for Electron applications with full Squirrel auto-updater compatibility. Despite being designed for Electron, it works with any Squirrel-based application.

**Version**: 1.5.2
**License**: MIT
**Repository**: https://github.com/ArekSredzki/electron-release-server

## Technology Stack

### Backend
- **Sails.js 0.12.11** - MVC framework built on Express
- **Node.js 10+** - Runtime environment
- **PostgreSQL** - Production database (sails-disk for development)
- **Waterline ORM** - Database abstraction layer
- **JWT (jsonwebtoken)** - Token-based authentication
- **Passport + LDAP** - Authentication middleware supporting static and LDAP auth
- **Bluebird** - Promise library
- **Semver** - Semantic versioning utilities

### Frontend
- **AngularJS 1.5.9** - Frontend framework
- **Bootstrap 3 (SASS)** - UI framework
- **Angular modules**: angular-route, angular-xeditable, angular-bootstrap, angular-sails, ng-file-upload

### Build Tools
- **Grunt** - Task runner for asset compilation, minification, and watching
- **Bower** - Frontend dependency management
- **ESLint** - JavaScript linting
- **Stylelint** - CSS/SASS linting

### DevOps
- **Docker** - Containerization with docker-compose support
- **db-migrate** - Database migration framework

## Directory Structure

```
electron-release-server/
├── api/                      # Backend application logic
│   ├── controllers/          # Request handlers (AssetController, VersionController, etc.)
│   ├── models/              # Waterline models (Version, Asset, Channel, Flavor)
│   ├── policies/            # Authorization middleware (authToken, noCache)
│   ├── responses/           # Custom response handlers
│   └── services/            # Business logic (AssetService, AuthService, PlatformService, etc.)
├── assets/                  # Frontend source files
│   ├── js/                  # AngularJS application
│   │   ├── admin/          # Admin UI modules (version-table, modals)
│   │   ├── core/           # Core modules (auth, data, dependencies)
│   │   └── download/       # Download page module
│   ├── styles/             # SASS/LESS stylesheets
│   ├── images/             # Image assets
│   └── templates/          # AngularJS HTML templates
├── config/                  # Configuration files
│   ├── env/                # Environment-specific configs
│   │   ├── development.js  # Development settings
│   │   └── production.js   # Production settings (PostgreSQL, migrate: 'safe')
│   ├── local.js            # Local overrides (gitignored, create from local.js.template)
│   ├── docker.js           # Docker environment variable mapping
│   ├── routes.js           # Custom route definitions
│   ├── policies.js         # Policy mappings
│   ├── channels.js         # Available release channels
│   └── flavors.js          # Available app flavors
├── docs/                    # Comprehensive documentation
│   ├── api.md              # API reference
│   ├── authentication.md   # Auth setup guide
│   ├── database.md         # DB setup & migrations
│   ├── deploy.md           # Deployment guide
│   └── docker.md           # Docker guide
├── migrations/              # Database migration scripts
├── tasks/                   # Grunt task definitions
│   ├── config/             # Task configurations
│   └── register/           # Registered tasks
├── views/                   # Pug template files
├── scripts/                 # Utility scripts (wait.sh for Docker)
├── .tmp/                    # Temporary build files (gitignored)
├── releases/                # Uploaded release files (gitignored)
├── app.js                   # Application entry point
├── Gruntfile.js            # Grunt configuration
├── Dockerfile              # Docker container definition
└── docker-compose.yml      # Multi-container setup
```

## Data Models

### Version
**File**: `api/models/Version.js`
**ID Format**: `{name}_{flavor}` (e.g., "1.0.0_default")

```javascript
{
  id: String,              // Composite PK: {name}_{flavor}
  name: String,            // Semver version (required, normalized without 'v' prefix)
  channel: Model,          // Channel reference (required)
  flavor: Model,           // Flavor reference (default: 'default')
  availability: DateTime,  // When version becomes available
  notes: String,           // Release notes (markdown supported)
  assets: Collection       // Associated Asset records
}
```

**Important**: Auto-PK disabled, custom ID generation in beforeCreate hook.

### Asset
**File**: `api/models/Asset.js`
**ID Format**: `{version}_{platform}_{filetype}` (e.g., "1.0.0_default_osx_64_zip")

```javascript
{
  id: String,               // Composite PK: {version}_{platform}_{filetype}
  name: String,             // Filename (required)
  platform: Enum,           // linux_32, linux_64, osx_64, osx_arm64, windows_32, windows_64
  filetype: String,         // File extension (required)
  hash: String,             // SHA1/SHA512 hash for verification
  size: Integer,            // File size in bytes (required)
  download_count: Integer,  // Analytics counter (default: 0)
  version: Model,           // Parent version reference (required)
  fd: String                // File descriptor/path (required)
}
```

### Channel
**File**: `api/models/Channel.js`
**Default Channels**: stable, rc, beta, alpha (configurable in `config/channels.js`)

```javascript
{
  name: String  // PK: Channel name
}
```

### Flavor
**File**: `api/models/Flavor.js`
**Default Flavor**: 'default' (configurable in `config/flavors.js`)

```javascript
{
  name: String  // PK: Flavor name
}
```

### Relationships
- Version → Channel (many-to-one)
- Version → Flavor (many-to-one)
- Version → Assets (one-to-many)

## API Routes

### Public Download Endpoints (No Auth Required)

```
GET /download/latest/:platform?
GET /download/channel/:channel/:platform?
GET /download/:version/:platform?/:filename?
GET /download/flavor/:flavor/latest/:platform?
GET /download/flavor/:flavor/channel/:channel/:platform?
GET /download/flavor/:flavor/:version/:platform?/:filename?
```

**Platforms**: linux_32, linux_64, osx_64, osx_arm64, windows_32, windows_64, darwin (alias for osx_64), win32 (auto-detected to 32/64)

### Squirrel Auto-Update Endpoints (No Auth Required)

```
GET /update/:platform/:version/:channel?
GET /update/:platform/latest.yml              # electron-updater (Windows)
GET /update/:platform/latest-mac.yml          # electron-updater (Mac)
GET /update/:platform/:version/RELEASES       # Squirrel.Windows
GET /update/flavor/:flavor/:platform/:version/:channel?
```

### Release Notes Endpoint

```
GET /notes/:version/:flavor?
```

### REST API (Blueprint Routes with /api prefix)

**Authentication Required for CUD operations** (Create, Update, Delete):

```
GET    /api/version              # List all versions
GET    /api/version/:id          # Get specific version
POST   /api/version              # Create version (Auth required)
PUT    /api/version/:id          # Update version (Auth required)
DELETE /api/version/:id          # Delete version (Auth required)

GET    /api/asset               # List all assets
GET    /api/asset/:id           # Get specific asset
POST   /api/asset               # Upload asset (Auth required)
PUT    /api/asset/:id           # Update asset (Auth required)
DELETE /api/asset/:id           # Delete asset (Auth required)

GET    /api/channel             # List all channels
POST   /api/channel             # Create channel (Auth required)
DELETE /api/channel/:id         # Delete channel (Auth required)

GET    /api/flavor              # List all flavors
POST   /api/flavor              # Create flavor (Auth required)
DELETE /api/flavor/:id          # Delete flavor (Auth required)
```

### Custom Version Endpoints

```
PUT /version/availability/:version/:timestamp  # Set version availability (Auth required)
GET /versions/sorted                           # Get sorted version list
```

### Authentication Endpoint

```
POST /auth/login    # Returns JWT token
```

**Request Body**:
```json
{
  "username": "admin",
  "password": "password"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## Authentication & Authorization

### Authentication Methods

**Static Authentication** (takes precedence):
- Single username/password pair
- Configure in `config/local.js`:
```javascript
auth: {
  static: {
    username: 'your-username',
    password: 'your-password'
  }
}
```

**LDAP Authentication** (fallback):
- Full LDAP/Active Directory support
- Configure in `config/local.js`:
```javascript
auth: {
  ldap: {
    usernameField: 'uid',
    server: {
      url: 'ldap://localhost:389',
      bindDn: 'cn=admin,dc=example,dc=com',
      bindCredentials: 'admin',
      searchBase: 'ou=people,dc=example,dc=com',
      searchFilter: '(uid={{username}})'
    }
  }
}
```

### JWT Token Usage

**Include token in requests**:
- Header: `Authorization: Bearer <token>`
- Query param: `?token=<token>`

### Policy System

**authToken Policy** (`api/policies/authToken.js`):
- Validates JWT from Authorization header or query param
- Returns 403 if invalid/missing
- Applied to all CUD operations on Asset, Channel, Flavor, Version

**noCache Policy** (`api/policies/noCache.js`):
- Prevents caching of dynamic content
- Applied to download, update, and release notes endpoints

**Authorization Model**:
- No role-based system (single admin level)
- Authenticated = Full admin access
- Unauthenticated = Read-only access to public endpoints

## Key Services

### AssetService
**File**: `api/services/AssetService.js`

- `serveFile(req, res, asset)` - Stream file download, increment download_count
- `getHash(fd, type, encoding)` - Generate SHA1/SHA512 file hash
- `destroy(asset, req)` - Delete asset from database
- `deleteFile(asset)` - Remove file from filesystem

### AuthService
**File**: `api/services/AuthService.js`

- `authenticate(req, options, cb)` - Main authentication entry point
- `_authenticateStatic(username, password, options, cb)` - Static auth
- `_authenticateLDAP(username, password, options, cb)` - LDAP auth

### PlatformService
**File**: `api/services/PlatformService.js`

- `detectFromRequest(req)` - Detect platform from user-agent
- `detect(platformName, strictMatch)` - Normalize platform names
- `sanitize(platforms)` - Handle platform compatibility
- `toType(platform)` - Extract platform type from ID

**Platform Constants**:
```javascript
LINUX_32, LINUX_64, OSX_64, OSX_ARM64, WINDOWS_32, WINDOWS_64
```

### VersionService
**File**: `api/services/VersionService.js`

- `normalizeName(name)` - Strip leading 'v' from version (v1.0.0 → 1.0.0)
- `compare(v1, v2)` - Semver comparison for sorting
- `destroy(version, req)` - Delete version with pubsub notification

### ChannelService
**File**: `api/services/ChannelService.js`

- `availableChannels` - Array from `sails.config.channels`
- `getApplicableChannels(channel)` - Get channel + more stable channels
  - Example: 'beta' returns ['stable', 'rc', 'beta']

### WindowsReleaseService
**File**: `api/services/WindowsReleaseService.js`

- `normVersion(tag)` - Convert semver to Windows version format
- `toSemver(tag)` - Convert Windows version to semver
- `parse(content)` - Parse Squirrel.Windows RELEASES file
- `generate(assets)` - Generate RELEASES file content

## Important Conventions & Patterns

### Custom ID Generation

**Versions**: `{name}_{flavor}`
```javascript
// Example: "1.0.0_default", "2.1.3_pro"
beforeCreate: function(values, cb) {
  values.id = values.name + '_' + (values.flavor || 'default');
  cb();
}
```

**Assets**: `{version}_{platform}_{filetype}`
```javascript
// Example: "1.0.0_default_osx_64_zip"
beforeCreate: function(values, cb) {
  values.id = values.version + '_' + values.platform + '_' + values.filetype;
  cb();
}
```

### Channel Hierarchy

Channels are ordered by stability (configurable in `config/channels.js`):
```javascript
['stable', 'rc', 'beta', 'alpha']
```

**Channel Filtering Logic**:
- When requesting 'beta', you get releases from: stable, rc, beta
- When requesting 'alpha', you get releases from: stable, rc, beta, alpha
- When requesting 'stable', you only get: stable

### Flavor System

- Supports multiple app variants (e.g., free/pro, community/enterprise)
- Default flavor: 'default'
- Same version number can exist across different flavors
- Allows separate update channels per flavor

### Availability System

- Versions have `availability` datetime field
- Future-dated releases won't be served until availability time passes
- Useful for staging releases in advance
- Bootstrap ensures all versions have availability set

### Platform Detection & Compatibility

**Auto-detection from User-Agent**:
```javascript
// User-Agent parsing via express-useragent
// Darwin → osx_64 or osx_arm64
// Win32 → windows_32 or windows_64 (based on arch detection)
// Linux → linux_32 or linux_64
```

**Platform Sanitization**:
- 64-bit systems can fall back to 32-bit builds if no 64-bit available
- OSX_32 requests automatically redirected to OSX_64
- Intelligent platform matching for better compatibility

### Squirrel File Type Requirements

**Mac (Squirrel.Mac)**:
- **Auto-update**: `.zip` file (required)
- **Direct download**: `.dmg` file (preferred for users)

**Windows (Squirrel.Windows)**:
- **Auto-update**: `.nupkg` file (required)
- **Installer**: `.exe` file (full installer)
- **RELEASES file**: Auto-generated by WindowsReleaseService

**electron-updater**:
- **Windows**: `latest.yml` manifest
- **Mac**: `latest-mac.yml` manifest

**Critical**: If appropriate file type is missing, auto-update endpoint returns 404 (no JSON response).

### Version Sorting

- Uses `semver` library for proper comparison
- Descending order (newest first)
- Handles pre-release versions (1.0.0-beta.1, 1.0.0-rc.1)
- Custom comparator in UtilityService

### Asset Prioritization

When multiple assets match a request:
1. Filter by platform
2. Filter by filetype (if specified)
3. Sort by filetype ascending (non-zip preferred for direct downloads)
4. Sort by createdAt descending
5. Return first match

### File Upload Handling

**Configuration** (`config/files.js`):
```javascript
{
  maxBytes: 524288000,  // 500MB limit
  dirname: './releases'  // Storage location
}
```

**Upload Process**:
1. Frontend uses ng-file-upload
2. Skipper-disk handles multipart/form-data
3. Asset record created with fd (file descriptor)
4. Hash generated asynchronously
5. File served via AssetService.serveFile()

### Analytics Tracking

**Download Count**:
- Incremented atomically on each download
- Uses raw SQL when adapter supports it
- Falls back to Waterline update
- Query: `UPDATE asset SET download_count = download_count + 1 WHERE id = $1`

### Error Handling

**Custom Responses** (`api/responses/`):
- `badRequest.js` - 400 errors
- `forbidden.js` - 403 errors
- `notFound.js` - 404 errors
- `serverError.js` - 500 errors

**Consistent Error Format**:
```javascript
return res.forbidden('You are not permitted to perform this action.');
```

## Configuration Guide

### Environment Variables (Docker)

```bash
# Application
APP_USERNAME=admin
APP_PASSWORD=password
APP_URL=http://localhost:5000
TOKEN_SECRET=your-secret-key
LOG_LEVEL=info

# Database
DB_HOST=db
DB_PORT=5432
DB_USERNAME=postgres
DB_NAME=electron_release_server
DB_PASSWORD=postgres

# File Storage
ASSETS_PATH=/app/releases
```

### Configuration Cascade

1. Base config files (`config/*.js`)
2. Environment-specific (`config/env/development.js` or `config/env/production.js`)
3. Docker config (`config/docker.js`) - if using Docker
4. Local config (`config/local.js`) - overrides all, gitignored

### Required Local Configuration

**Create `config/local.js`** (copy from `config/local.js.template`):

```javascript
module.exports = {
  appUrl: 'http://localhost:1337',

  auth: {
    static: {
      username: 'admin',
      password: 'admin'
    }
  },

  token_secret: 'your-random-secret-key',

  // Optional: PostgreSQL connection
  connections: {
    postgresql: {
      adapter: 'sails-postgresql',
      host: 'localhost',
      port: 5432,
      user: 'postgres',
      password: 'postgres',
      database: 'electron_release_server'
    }
  },

  models: {
    connection: 'postgresql',
    migrate: 'safe'  // Use 'alter' for development, 'safe' for production
  }
};
```

### Database Configuration

**Template File**: `database.json.template`

**Create `database.json`** for migrations:
```json
{
  "dev": {
    "driver": "pg",
    "host": "localhost",
    "port": 5432,
    "user": "postgres",
    "password": "postgres",
    "database": "electron_release_server"
  }
}
```

## Development Workflow

### Initial Setup

```bash
# Install dependencies
npm install  # Also runs bower install via postinstall

# Configure database
cp database.json.template database.json
# Edit database.json with your credentials

# Configure application
cp config/local.js.template config/local.js
# Edit config/local.js with your settings

# Run migrations
npm run migrate up

# Start development server
npm start
```

### Running with Docker

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f web

# Run migrations
docker-compose exec web npm run migrate up

# Stop services
docker-compose down
```

### Asset Compilation (Grunt)

```bash
# One-time build
grunt build

# Watch for changes
grunt watch

# Available tasks
grunt clean      # Remove .tmp and assets
grunt compileAssets  # Compile LESS, SASS, CoffeeScript
grunt syncAssets     # Copy assets to .tmp
grunt linkAssets     # Inject asset tags into templates
```

### Code Quality

```bash
# Lint JavaScript
npm run eslint

# Lint CSS/SASS
npm run stylelint
```

### Database Migrations

```bash
# Create migration
npm run migrate create migration-name

# Run pending migrations
npm run migrate up

# Rollback last migration
npm run migrate down

# Reset database
npm run migrate reset
```

## Testing

**Current Status**: No automated tests configured.

**Manual Testing Checklist**:
1. Authentication (static and LDAP)
2. Version upload and management
3. Asset upload (all platforms and filetypes)
4. Download endpoints (latest, version, channel, flavor)
5. Update endpoints (Squirrel.Mac, Squirrel.Windows, electron-updater)
6. Release notes endpoint
7. Admin UI functionality
8. Platform detection
9. Channel hierarchy
10. Availability filtering

## Common Tasks for AI Assistants

### Adding a New Route

1. Define route in `config/routes.js`
2. Create/modify controller in `api/controllers/`
3. Add policy mapping in `config/policies.js` if auth required
4. Update this CLAUDE.md if it's a significant addition

### Adding a New Model

1. Create model file in `api/models/`
2. Define attributes and associations
3. Create migration in `migrations/` if modifying schema
4. Update bootstrap in `config/bootstrap.js` if initial data needed
5. Add to relevant services if business logic required

### Modifying Authentication

1. Edit `config/local.js` for credentials
2. Modify `api/services/AuthService.js` for logic changes
3. Update `api/policies/authToken.js` for policy changes
4. Test both static and LDAP auth flows

### Adding a New Platform

1. Add platform constant to `api/services/PlatformService.js`
2. Update platform enum in `api/models/Asset.js`
3. Add detection logic in `PlatformService.detect()`
4. Update user-agent parsing if needed
5. Test file uploads and downloads
6. Update documentation

### Debugging Download Issues

1. Check Asset exists: `GET /api/asset/:id`
2. Verify platform detection: Check user-agent parsing
3. Check version availability: Ensure `availability` <= now
4. Verify channel hierarchy: Check applicable channels
5. Inspect asset priority: Check filetype and createdAt
6. Review logs: Check Sails logs for errors

### Handling File Upload Errors

1. Check file size: Max 500MB (configurable in `config/files.js`)
2. Verify directory permissions: `releases/` must be writable
3. Check disk space: Ensure sufficient storage
4. Validate file descriptor: Asset.fd should be populated
5. Verify hash generation: Should complete asynchronously

## Security Considerations

### Secrets Management

- **NEVER commit** `config/local.js`
- Use environment variables for production
- Rotate JWT secrets regularly
- Use strong passwords for static auth

### File Upload Security

- File size limits enforced (500MB default)
- Files stored outside web root
- No direct file access (served via AssetService)
- Content-Type validation based on filetype

### Authentication Security

- JWT tokens expire (configurable)
- HTTPS required for production
- CSRF protection available (configurable)
- CORS configurable per environment

### Database Security

- Use 'safe' migration mode in production
- Parameterized queries via Waterline
- Connection pooling configured
- Session storage in PostgreSQL (production)

## Troubleshooting

### Common Issues

**Issue**: Angular 1.6.0 breaking changes
**Solution**: Use electron-release-server >= 1.4.2

**Issue**: Database schema out of sync
**Solution**: Run migrations: `npm run migrate up`

**Issue**: Assets not downloading
**Solution**:
- Check Asset.fd path exists
- Verify file permissions
- Check availability datetime

**Issue**: Auto-update not working
**Solution**:
- Ensure correct filetype (.zip for Mac, .nupkg for Windows)
- Verify RELEASES file generated for Windows
- Check update URL format
- Confirm channel configuration

**Issue**: Authentication failing
**Solution**:
- Verify `config/local.js` credentials
- Check JWT secret configured
- Test LDAP connectivity
- Review AuthService logs

**Issue**: Docker container won't start
**Solution**:
- Check database connectivity
- Verify environment variables
- Review docker-compose logs
- Ensure volumes mounted correctly

## File Naming Conventions

### Controllers
- PascalCase: `AssetController.js`, `VersionController.js`
- Actions: camelCase methods

### Models
- PascalCase: `Asset.js`, `Version.js`
- Attributes: camelCase

### Services
- PascalCase: `AssetService.js`, `PlatformService.js`
- Methods: camelCase

### Policies
- camelCase: `authToken.js`, `noCache.js`

### Frontend
- Modules: kebab-case directories
- Controllers: PascalCase: `VersionTableController.js`
- Services: PascalCase: `DataService.js`
- Templates: kebab-case: `version-table.html`

## Frontend Architecture

### AngularJS Module Structure

**Main Module** (`assets/js/app.js`):
```javascript
angular.module('app', [
  'app.core',
  'app.admin',
  'app.home',
  'app.releases',
  'app.download'
])
```

**Module Organization**:
- `app.core` - Shared services, directives, filters
- `app.admin` - Admin UI (version table, modals)
- `app.home` - Homepage
- `app.releases` - Release browsing
- `app.download` - Download page

### Data Service Pattern

**DataService** (`assets/js/core/data/data.service.js`):
- Centralized API communication
- Wraps Sails.io.js socket connections
- Real-time updates via pubsub
- Methods: `getVersions()`, `getAssets()`, `createVersion()`, etc.

### Authentication Flow

1. User enters credentials in login form
2. `AuthService.login(username, password)` posts to `/auth/login`
3. Server returns JWT token
4. Token stored in localStorage via ngStorage
5. AuthInterceptor adds token to subsequent requests
6. Admin routes protected by route resolver

## Migration Guide

### Database Schema Changes

When modifying models that affect database schema:

1. **Create Migration**:
```bash
npm run migrate create descriptive-name
```

2. **Edit Migration** (`migrations/YYYYMMDDHHMMSS-descriptive-name.js`):
```javascript
exports.up = function(db, callback) {
  db.addColumn('tablename', 'columnname', {
    type: 'string',
    length: 255
  }, callback);
};

exports.down = function(db, callback) {
  db.removeColumn('tablename', 'columnname', callback);
};
```

3. **Test Migration**:
```bash
npm run migrate up    # Apply
npm run migrate down  # Rollback
npm run migrate up    # Re-apply
```

4. **Update Model** (`api/models/ModelName.js`)

5. **Update Bootstrap** (`config/bootstrap.js`) if needed

6. **Commit Migration** (include both migration file and model changes)

### Updating from Older Versions

**From < 1.4.2** (Angular 1.6.0 compatibility):
```bash
git fetch upstream
git merge upstream/master
npm install
bower install
npm start
```

**From < 1.5.0** (Flavor support):
```bash
git fetch upstream
git merge upstream/master
npm install
bower install
npm run migrate up  # Critical: adds flavor support
npm start
```

## Performance Optimization

### Database

- Ensure indexes on frequently queried fields (version.name, asset.version)
- Use connection pooling (configured in `config/connections.js`)
- Use 'safe' migrate mode in production
- Consider read replicas for high-traffic deployments

### File Serving

- Use nginx/Apache reverse proxy for static files
- Enable gzip compression
- Consider CDN for global distribution
- Use S3 adapter for cloud storage (requires modification)

### Caching

- noCache policy prevents caching of dynamic endpoints
- Static assets served with cache headers
- Consider Redis for session storage at scale

### Frontend

- Production builds minified via Grunt
- Assets concatenated to reduce requests
- Lazy loading of AngularJS modules
- Consider upgrading to modern framework for better performance

## API Client Examples

### Download Latest Release

```bash
# Auto-detect platform from user-agent
curl -L -o app-update.zip http://localhost:1337/download/latest

# Specific platform
curl -L -o app-update.zip http://localhost:1337/download/latest/osx_64

# Specific channel
curl -L -o app-update.zip http://localhost:1337/download/channel/beta/osx_64

# Specific flavor
curl -L -o app-update.zip http://localhost:1337/download/flavor/pro/latest/osx_64
```

### Check for Updates (Squirrel)

```bash
# Mac
curl http://localhost:1337/update/osx_64/1.0.0

# Windows
curl http://localhost:1337/update/windows_64/1.0.0

# Response (if update available):
{
  "url": "http://localhost:1337/download/1.2.0/osx_64/app-1.2.0.zip",
  "name": "1.2.0",
  "notes": "Release notes here",
  "pub_date": "2023-10-15T10:00:00.000Z"
}
```

### Upload Asset (Authenticated)

```bash
# Get token
TOKEN=$(curl -X POST http://localhost:1337/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password"}' \
  | jq -r '.token')

# Upload file
curl -X POST http://localhost:1337/api/asset \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@/path/to/app-1.0.0.zip" \
  -F "version=1.0.0_default" \
  -F "platform=osx_64" \
  -F "filetype=zip"
```

### Create Version (Authenticated)

```bash
curl -X POST http://localhost:1337/api/version \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "1.0.0",
    "channel": "stable",
    "flavor": "default",
    "notes": "Initial release"
  }'
```

## Resources

### Documentation
- **Official Docs**: `/docs` directory
- **API Reference**: `/docs/api.md`
- **Deployment Guide**: `/docs/deploy.md`
- **Docker Guide**: `/docs/docker.md`
- **Database Guide**: `/docs/database.md`

### External Resources
- **Sails.js Docs**: https://sailsjs.com/documentation
- **Waterline ORM**: https://waterlinejs.org/documentation
- **Squirrel.Mac**: https://github.com/Squirrel/Squirrel.Mac
- **Squirrel.Windows**: https://github.com/Squirrel/Squirrel.Windows
- **electron-updater**: https://www.electron.build/auto-update

### Community
- **GitHub Issues**: https://github.com/ArekSredzki/electron-release-server/issues
- **Gitter Chat**: https://gitter.im/ArekSredzki/electron-release-server

## Key Files Reference

### Essential Reading
1. `README.md` - Project overview and quick start
2. `config/routes.js` - All API endpoints
3. `api/models/` - Database schema
4. `api/controllers/AssetController.js` - Download logic
5. `api/controllers/VersionController.js` - Update logic
6. `config/policies.js` - Security policies

### Configuration Templates
- `config/local.js.template` - Local configuration template
- `database.json.template` - Database configuration template
- `.env.template` - Environment variables template (if exists)

### Entry Points
- `app.js` - Application entry point
- `config/bootstrap.js` - Startup logic
- `assets/js/app.js` - Frontend entry point

---

## AI Assistant Guidelines

When working with this codebase:

1. **Always check existing patterns** before implementing new features
2. **Follow Sails.js conventions** for controllers, models, and services
3. **Respect the custom ID generation** for Version and Asset models
4. **Test both authentication methods** when modifying auth logic
5. **Consider channel hierarchy** when working with version queries
6. **Verify platform compatibility** when modifying download logic
7. **Update migrations** when changing model schemas
8. **Maintain backward compatibility** for API endpoints
9. **Document configuration changes** in this file
10. **Test Docker deployment** after infrastructure changes

### Code Style
- Use JavaScript ES5 (Sails 0.12 limitation)
- 2-space indentation
- camelCase for variables and functions
- PascalCase for constructors and models
- Follow ESLint rules in `.eslintrc`

### Commit Messages
- Use conventional format: `feat:`, `fix:`, `docs:`, `refactor:`, etc.
- Reference issues: `fix: resolve download issue (#123)`
- Be descriptive: explain why, not just what

### Pull Request Guidelines
- Update this CLAUDE.md for significant changes
- Include migration files for schema changes
- Test both Docker and local deployments
- Update relevant documentation in `/docs`

---

**Last Updated**: 2025-11-16
**Codebase Version**: 1.5.2
**Maintainer**: AI Assistant Documentation
