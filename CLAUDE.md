# CLAUDE.md - AI Assistant Development Guide

## Project Overview

**Project Name**: Diploma REST API
**Type**: Django REST Framework API
**Purpose**: Social profile and status feed application
**Student ID**: s17289
**License**: MIT
**Repository**: https://github.com/MarkoPolietaiev/diploma-rest-api.git

This is a Django REST Framework-based API providing user profile management and status feed functionality with token-based authentication.

---

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Project Structure](#project-structure)
3. [Key Components](#key-components)
4. [Development Workflow](#development-workflow)
5. [Database Schema](#database-schema)
6. [API Endpoints](#api-endpoints)
7. [Authentication & Permissions](#authentication--permissions)
8. [Deployment](#deployment)
9. [Code Conventions](#code-conventions)
10. [Common Tasks](#common-tasks)
11. [Important Notes](#important-notes)

---

## Technology Stack

### Core Framework
- **Django 2.2** - Web framework with ORM
- **Django REST Framework 3.9.2** - REST API toolkit
- **Python 3** - Programming language
- **SQLite3** - Default database (development)

### Production Stack
- **uWSGI** - WSGI application server
- **Nginx** - Reverse proxy and web server
- **Supervisor** - Process control system

### Development Tools
- **Vagrant** - VM-based development environment
- **Ubuntu Bionic 64** - Base OS for VM

### Key Dependencies
```txt
django==2.2
djangorestframework==3.9.2
uwsgi
```

---

## Project Structure

```
diploma-rest-api/
├── manage.py                          # Django CLI entry point
├── requirements.txt                   # Python dependencies
├── Vagrantfile                        # Vagrant VM configuration
├── README.md                          # Basic project documentation
├── LICENSE                            # MIT License
│
├── diploma_project/                   # Django project configuration
│   ├── settings.py                   # Main settings file
│   ├── urls.py                       # Root URL configuration
│   └── wsgi.py                       # WSGI application entry point
│
├── diploma_api/                       # Main API application
│   ├── models.py                     # Database models
│   ├── views.py                      # API views and viewsets
│   ├── serializers.py                # DRF serializers
│   ├── permissions.py                # Custom permission classes
│   ├── urls.py                       # API URL routing
│   ├── admin.py                      # Django admin configuration
│   ├── apps.py                       # App configuration
│   ├── tests.py                      # Test suite
│   └── migrations/                   # Database migrations
│       ├── 0001_initial.py          # UserProfile model
│       └── 0002_profilefeeditem.py  # ProfileFeedItem model
│
└── deploy_v2/                         # Production deployment scripts
    ├── setup.sh                       # Initial server setup
    ├── update.sh                      # Update/deployment script
    ├── nginx_profiles_api.conf       # Nginx configuration
    └── supervisor_profiles_api.conf  # Supervisor configuration
```

---

## Key Components

### Models (`diploma_api/models.py`)

#### UserProfile (Custom User Model)
- **Location**: `diploma_api/models.py:36`
- **Purpose**: Custom user authentication model
- **Key Features**:
  - Extends `AbstractBaseUser` and `PermissionsMixin`
  - Uses email as USERNAME_FIELD (not username)
  - Fields: `email`, `name`, `is_active`, `is_staff`
  - Custom manager: `UserProfileMannager` (note: typo in original code)

```python
# Authentication uses email instead of username
USERNAME_FIELD = 'email'
REQUIRED_FIELDS = ['name']
```

#### ProfileFeedItem
- **Location**: `diploma_api/models.py:61`
- **Purpose**: User status updates/feed items
- **Key Features**:
  - ForeignKey to UserProfile (CASCADE delete)
  - Fields: `user_profile`, `status_text`, `created_on`
  - Auto-timestamp on creation

### Views (`diploma_api/views.py`)

#### HelloApiView (Test Endpoint)
- **Type**: APIView
- **Purpose**: Simple test endpoint demonstrating HTTP methods
- **Methods**: GET, POST, PUT, PATCH, DELETE

#### HelloViewSet (Test ViewSet)
- **Type**: ViewSet
- **Purpose**: Demonstrate ViewSet auto-routing and CRUD actions

#### UserProfileViewSet
- **Type**: ModelViewSet
- **Purpose**: User profile CRUD operations
- **Features**:
  - Search filtering on `name` and `email`
  - Token authentication required
  - Custom permission: `UpdateOwnProfile`

#### UserLoginApiView
- **Type**: ObtainAuthToken (extended)
- **Purpose**: Token-based authentication endpoint
- **Returns**: Auth token for API access

#### UserProfileFeedViewSet
- **Type**: ModelViewSet
- **Purpose**: Status feed CRUD operations
- **Features**:
  - Token authentication required
  - Custom permission: `UpdateOwnStatus`
  - Auto-assigns authenticated user to feed items

### Permissions (`diploma_api/permissions.py`)

#### UpdateOwnProfile
- Users can only edit their own profile
- Safe methods (GET) allowed for all

#### UpdateOwnStatus
- Users can only edit their own status updates
- Safe methods (GET) allowed for all

### Serializers (`diploma_api/serializers.py`)

#### UserProfileSerializer
- **Purpose**: User registration and profile updates
- **Special Handling**: Password write-only with custom setter
- **Extra Kwargs**: Password min_length=5, write_only, style='password'

#### ProfileFeedItemSerializer
- **Purpose**: Feed item serialization
- **Special Handling**: `user_profile` is read-only (auto-set from request.user)

---

## Development Workflow

### Local Development (Vagrant)

1. **Start Vagrant VM**:
   ```bash
   vagrant up
   vagrant ssh
   ```

2. **Navigate to project**:
   ```bash
   cd /vagrant
   ```

3. **Create virtual environment** (first time):
   ```bash
   python3 -m venv ~/env
   source ~/env/bin/activate
   pip install -r requirements.txt
   ```

4. **Run migrations** (first time or after model changes):
   ```bash
   python manage.py migrate
   ```

5. **Create superuser** (optional):
   ```bash
   python manage.py createsuperuser
   ```

6. **Start development server**:
   ```bash
   python manage.py runserver 0.0.0.0:8000
   ```

7. **Access application**:
   - API: http://127.0.0.1:8000/api/
   - Admin: http://127.0.0.1:8000/admin/

### Making Changes

#### Adding New Models
1. Edit `diploma_api/models.py`
2. Create migration: `python manage.py makemigrations`
3. Apply migration: `python manage.py migrate`
4. Register in admin (if needed): Edit `diploma_api/admin.py`

#### Adding New API Endpoints
1. Create serializer in `diploma_api/serializers.py`
2. Create view/viewset in `diploma_api/views.py`
3. Add URL route in `diploma_api/urls.py`
4. For ViewSets, use router registration
5. For APIViews, use `path()` or `url()`

#### Adding Custom Permissions
1. Create permission class in `diploma_api/permissions.py`
2. Extend `permissions.BasePermission`
3. Override `has_object_permission()` method
4. Add to viewset's `permission_classes`

### Testing
- Test file location: `diploma_api/tests.py`
- Run tests: `python manage.py test`
- Note: Current test suite is minimal and should be expanded

---

## Database Schema

### UserProfile Table
```
- id (AutoField, Primary Key)
- email (EmailField, unique=True, max_length=255) *USERNAME_FIELD*
- name (CharField, max_length=255)
- password (CharField, hashed)
- is_active (BooleanField, default=True)
- is_staff (BooleanField, default=False)
- is_superuser (BooleanField, via PermissionsMixin)
- last_login (DateTimeField, nullable)
```

### ProfileFeedItem Table
```
- id (AutoField, Primary Key)
- user_profile (ForeignKey -> UserProfile, CASCADE)
- status_text (CharField, max_length=255)
- created_on (DateTimeField, auto_now_add=True)
```

### Token Table (DRF Managed)
```
- key (CharField, Primary Key, auto-generated)
- user (OneToOne -> UserProfile)
- created (DateTimeField)
```

---

## API Endpoints

All API endpoints are prefixed with `/api/`

### Authentication
- **POST** `/api/login/` - Obtain auth token
  - Body: `{"email": "user@example.com", "password": "pass123"}`
  - Returns: `{"token": "abc123..."}`

### Test Endpoints
- **GET/POST/PUT/PATCH/DELETE** `/api/hello-view/` - Test APIView
- **GET/POST/PUT/PATCH/DELETE** `/api/hello-viewset/` - Test ViewSet

### User Profiles
- **GET** `/api/profile/` - List all profiles (with search)
  - Query params: `?search=john` (searches name/email)
- **POST** `/api/profile/` - Create new profile (registration)
  - Body: `{"email": "...", "name": "...", "password": "..."}`
- **GET** `/api/profile/{id}/` - Retrieve specific profile
- **PUT/PATCH** `/api/profile/{id}/` - Update profile (own only)
- **DELETE** `/api/profile/{id}/` - Delete profile (own only)

### Feed Items
- **GET** `/api/feed/` - List all feed items
- **POST** `/api/feed/` - Create feed item (auto-assigns user)
  - Body: `{"status_text": "Hello world!"}`
- **GET** `/api/feed/{id}/` - Retrieve specific feed item
- **PUT/PATCH** `/api/feed/{id}/` - Update feed item (own only)
- **DELETE** `/api/feed/{id}/` - Delete feed item (own only)

### Admin Interface
- **GET** `/admin/` - Django admin panel (superuser only)

---

## Authentication & Permissions

### Authentication Method
- **Token Authentication** (DRF)
- Tokens obtained via `/api/login/` endpoint
- Include in header: `Authorization: Token <token_value>`

### Permission Classes

#### UpdateOwnProfile
```python
# Users can only update their own profile
# Applied to: UserProfileViewSet
has_object_permission():
    - PUT/PATCH/DELETE: Only if obj.id == request.user.id
    - GET: Allowed for all
```

#### UpdateOwnStatus
```python
# Users can only update their own status
# Applied to: UserProfileFeedViewSet
has_object_permission():
    - PUT/PATCH/DELETE: Only if obj.user_profile.id == request.user.id
    - GET: Allowed for all
```

---

## Deployment

### Production Environment
- **Server**: AWS EC2 (us-west-1)
- **Hostname**: `ec2-13-57-177-124.us-west-1.compute.amazonaws.com`
- **Project Path**: `/usr/local/apps/diploma-rest-api`
- **Virtual Environment**: `/usr/local/virtualenvs/diploma_api`

### Initial Deployment

Run the setup script on a fresh Ubuntu server:
```bash
cd /path/to/repo
sudo ./deploy_v2/setup.sh
```

This script will:
1. Install system dependencies (Python, nginx, supervisor, git)
2. Clone the repository
3. Create Python virtual environment
4. Install Python dependencies
5. Run database migrations
6. Collect static files
7. Configure supervisor for uWSGI
8. Configure nginx as reverse proxy
9. Start all services

### Updating Deployment

To deploy new changes:
```bash
cd /usr/local/apps/diploma-rest-api
sudo ./deploy_v2/update.sh
```

This script will:
1. Pull latest code from git
2. Run new migrations
3. Collect static files
4. Restart uWSGI via supervisor

### Configuration Details

#### Settings (`diploma_project/settings.py`)
```python
SECRET_KEY = 'y#enw#cz%b)+=c%fv2b3nd-x6yi885%=8csu4blas8d&czj4u%'  # CHANGE IN PRODUCTION!
DEBUG = bool(int(os.environ.get('DEBUG', 1)))  # Set DEBUG=0 in production
ALLOWED_HOSTS = [
    'ec2-13-57-177-124.us-west-1.compute.amazonaws.com',
    '127.0.0.1'
]
AUTH_USER_MODEL = 'diploma_api.UserProfile'
STATIC_ROOT = 'static/'
```

#### uWSGI (via Supervisor)
- Port: 9000 (internal)
- Socket: 127.0.0.1:9000
- Process manager: Supervisor
- Service name: `diploma_api`
- Control: `supervisorctl restart diploma_api`

#### Nginx
- Port: 80 (public)
- Proxy to: http://127.0.0.1:9000
- Static files: `/usr/local/apps/diploma-rest-api/static`
- Config: `/etc/nginx/sites-available/profiles_api.conf`

---

## Code Conventions

### Python Style
- **PEP 8** compliant
- **Snake_case** for variables, functions, methods
- **PascalCase** for class names

### Docstrings
- **Google-style** docstrings for classes and methods
- Present in all models, views, serializers, permissions
- Example:
  ```python
  def create_user(self, email, name, password=None):
      """Create a new user profile"""
  ```

### Model Conventions
- Model classes: Singular names (`UserProfile`, `ProfileFeedItem`)
- Manager classes: `<Model>Manager` suffix
- Foreign keys: Use `settings.AUTH_USER_MODEL` for user references
- Timestamps: Use `auto_now_add=True` for creation dates

### ViewSet Conventions
- Use `ModelViewSet` for full CRUD on models
- Use `ViewSet` for custom actions without model backing
- Use `APIView` for simple, non-RESTful endpoints
- Authentication: `authentication_classes = [TokenAuthentication]`
- Permissions: `permission_classes = [CustomPermission]`

### Serializer Conventions
- ModelSerializer for model-backed serializers
- `extra_kwargs` for field-level metadata
- `write_only=True` for sensitive fields (passwords)
- Override `create()` for custom creation logic

### URL Conventions
- Use DRF `DefaultRouter` for ViewSet auto-routing
- Router basename should match model name in lowercase
- API URLs prefixed with `/api/`

---

## Common Tasks

### Add a New API Endpoint

1. **Create Model** (if needed):
   ```python
   # diploma_api/models.py
   class NewModel(models.Model):
       field_name = models.CharField(max_length=255)
   ```

2. **Create Serializer**:
   ```python
   # diploma_api/serializers.py
   class NewModelSerializer(serializers.ModelSerializer):
       class Meta:
           model = NewModel
           fields = ('id', 'field_name')
   ```

3. **Create ViewSet**:
   ```python
   # diploma_api/views.py
   class NewModelViewSet(viewsets.ModelViewSet):
       serializer_class = NewModelSerializer
       queryset = NewModel.objects.all()
       authentication_classes = (TokenAuthentication,)
   ```

4. **Register URL**:
   ```python
   # diploma_api/urls.py
   router.register('newmodel', views.NewModelViewSet)
   ```

5. **Create and run migration**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

### Add Authentication to Endpoint

```python
from rest_framework.authentication import TokenAuthentication
from rest_framework.permissions import IsAuthenticated

class YourViewSet(viewsets.ModelViewSet):
    authentication_classes = (TokenAuthentication,)
    permission_classes = (IsAuthenticated,)
```

### Add Search/Filter to ViewSet

```python
from rest_framework.filters import SearchFilter

class YourViewSet(viewsets.ModelViewSet):
    filter_backends = (SearchFilter,)
    search_fields = ('field1', 'field2')
```

### Create Custom Permission

```python
# diploma_api/permissions.py
from rest_framework import permissions

class CustomPermission(permissions.BasePermission):
    """Description of permission"""

    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True

        # Your custom logic here
        return obj.user == request.user
```

### Access Authenticated User in ViewSet

```python
def perform_create(self, serializer):
    """Set user_profile to logged in user"""
    serializer.save(user_profile=self.request.user)
```

---

## Important Notes

### Security Considerations

1. **SECRET_KEY**: The current secret key is exposed in settings.py and should be changed for production:
   ```python
   # Use environment variable in production
   SECRET_KEY = os.environ.get('SECRET_KEY', 'default-dev-key')
   ```

2. **DEBUG Mode**: Ensure `DEBUG=False` in production by setting environment variable:
   ```bash
   export DEBUG=0
   ```

3. **ALLOWED_HOSTS**: Update allowed hosts list when deploying to new domains

4. **Database**: Switch from SQLite to PostgreSQL/MySQL for production

5. **HTTPS**: Configure SSL/TLS certificates for production (not currently configured)

### Known Issues

1. **Typo**: `UserProfileMannager` has a typo (extra 'n'). To fix, would require migration changes.

2. **Minimal Tests**: Test suite in `tests.py` is mostly empty and should be expanded.

3. **Static Files**: STATIC_ROOT is set to relative path 'static/' - should use absolute path in production.

4. **No CORS**: If frontend is on different domain, need to add `django-cors-headers`.

### Django Version

- Currently using **Django 2.2** which reached end-of-life in April 2022
- Consider upgrading to Django 3.2 LTS or 4.2 LTS for security updates
- Will require testing and potentially minor code changes

### Best Practices for AI Assistants

1. **Always run migrations** after model changes
2. **Test endpoints** using Django shell or admin after creation
3. **Use ModelSerializer** when working with models (less code, auto-validation)
4. **Follow existing patterns** in the codebase (viewsets, routers, permissions)
5. **Add docstrings** to all new classes and methods
6. **Check authentication requirements** before modifying views
7. **Use `settings.AUTH_USER_MODEL`** instead of hardcoding User model
8. **Verify permissions** are correctly applied to protect user data

### Useful Management Commands

```bash
# Create migrations after model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser for admin access
python manage.py createsuperuser

# Collect static files (production)
python manage.py collectstatic

# Open Django shell for testing
python manage.py shell

# Run development server
python manage.py runserver

# Run tests
python manage.py test
```

### Environment Variables

```bash
# Set debug mode (0 = False, 1 = True)
export DEBUG=0

# Future: Add these for security
export SECRET_KEY='your-secret-key-here'
export DATABASE_URL='postgres://...'
```

---

## Quick Reference

### File Locations
- **Settings**: `diploma_project/settings.py:23-130`
- **Models**: `diploma_api/models.py:9-74`
- **Views**: `diploma_api/views.py`
- **Serializers**: `diploma_api/serializers.py`
- **Permissions**: `diploma_api/permissions.py`
- **URLs**: `diploma_api/urls.py` and `diploma_project/urls.py`
- **Deployment**: `deploy_v2/setup.sh`, `deploy_v2/update.sh`

### Key Configuration Values
- **Database**: SQLite3 at `db.sqlite3`
- **Custom User Model**: `diploma_api.UserProfile`
- **Authentication**: Token-based via DRF
- **Admin URL**: `/admin/`
- **API Base URL**: `/api/`

### Development URLs
- Development server: http://127.0.0.1:8000
- API root: http://127.0.0.1:8000/api/
- Admin: http://127.0.0.1:8000/admin/

### Production URLs
- Production: http://ec2-13-57-177-124.us-west-1.compute.amazonaws.com

---

## Support

For questions or issues:
- Student ID: s17289
- Repository: https://github.com/MarkoPolietaiev/diploma-rest-api.git

---

**Last Updated**: November 18, 2025
**Django Version**: 2.2
**DRF Version**: 3.9.2
**Python Version**: 3.x
