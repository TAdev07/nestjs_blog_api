# CLAUDE.md - NestJS Blog API

## Project Overview

This is a **NestJS Blog API** with authentication, built using:
- **Framework**: NestJS (v8.x)
- **Database**: PostgreSQL
- **ORM**: Sequelize with TypeScript decorators
- **Authentication**: JWT with Passport strategies (local & jwt)
- **Validation**: class-validator & class-transformer
- **Language**: TypeScript

The API provides CRUD operations for blog posts with user authentication and authorization.

## Architecture & Directory Structure

```
nestjs_blog_api/
├── src/
│   ├── main.ts                    # Application entry point
│   ├── app.module.ts              # Root module
│   ├── app.controller.ts          # Root controller
│   ├── app.service.ts             # Root service
│   ├── core/                      # Core utilities, shared across modules
│   │   ├── constants/             # Application constants
│   │   │   └── index.ts           # Repository tokens, environment constants
│   │   ├── database/              # Database configuration
│   │   │   ├── database.config.ts # Environment-specific DB configs
│   │   │   ├── database.module.ts # Database module
│   │   │   ├── database.providers.ts # Sequelize setup & model registration
│   │   │   └── interfaces/
│   │   │       └── dbConfig.interface.ts
│   │   ├── guards/                # Custom guards
│   │   │   └── doesUserExist.guard.ts # Prevents duplicate user registration
│   │   └── pipes/                 # Custom pipes
│   │       └── validate.pipe.ts   # Global validation pipe
│   └── modules/                   # Feature modules
│       ├── auth/                  # Authentication module
│       │   ├── auth.controller.ts # Login & signup endpoints
│       │   ├── auth.service.ts    # Auth business logic (JWT, bcrypt)
│       │   ├── auth.module.ts
│       │   ├── jwt.strategy.ts    # JWT validation strategy
│       │   ├── local.strategy.ts  # Local username/password strategy
│       │   └── entities/
│       ├── users/                 # User management module
│       │   ├── user.entity.ts     # User model (Sequelize)
│       │   ├── users.service.ts   # User CRUD operations
│       │   ├── users.module.ts
│       │   ├── users.providers.ts # User repository provider
│       │   └── dto/
│       │       └── user.dto.ts    # User data transfer object
│       └── posts/                 # Blog posts module
│           ├── posts.controller.ts # Post CRUD endpoints
│           ├── posts.service.ts    # Post business logic
│           ├── posts.module.ts
│           ├── posts.providers.ts  # Post repository provider
│           ├── entities/
│           │   └── post.entity.ts  # Post model (Sequelize)
│           └── dto/
│               ├── create-post.dto.ts
│               └── update-post.dto.ts
├── test/                          # E2E tests
├── .env.sample                    # Environment variables template
├── docker-compose.yml             # PostgreSQL + pgAdmin setup
├── package.json
└── tsconfig.json
```

## Core Architectural Patterns

### 1. Module-Based Architecture
- Each feature has its own module (AuthModule, UsersModule, PostsModule)
- Modules are imported into the root `AppModule`
- `DatabaseModule` is shared across feature modules

### 2. Repository Pattern
- Entities are defined using Sequelize decorators
- Repositories are provided via custom providers (e.g., `USER_REPOSITORY`, `POST_REPOSITORY`)
- Services inject repositories using `@Inject()` decorator

### 3. DTO (Data Transfer Objects) Pattern
- Request payloads are validated using DTOs with class-validator decorators
- DTOs are located in `dto/` subdirectories within each module

### 4. Guard-Based Authorization
- `@UseGuards(AuthGuard('jwt'))` protects authenticated routes
- Custom guards like `DoesUserExist` prevent duplicate registrations

## Database Configuration

### Database Setup
The application uses **Sequelize ORM** with PostgreSQL.

**Configuration files:**
- `src/core/database/database.config.ts` - Environment-specific configs
- `src/core/database/database.providers.ts` - Sequelize initialization

**Environment variables** (from `.env.sample`):
```bash
DB_HOST=localhost
DB_PORT=5432
DB_USER=database_user_name
DB_PASS=database_password
DB_DIALECT=postgres
DB_NAME_DEVELOPMENT=development_database_name
DB_NAME_TEST=test_database_name
DB_NAME_PRODUCTION=production_database_name
```

**Models registered in `database.providers.ts:28`:**
- `User` from `src/modules/users/user.entity.ts`
- `Post` from `src/modules/posts/entities/post.entity.ts`

### Entity Relationships
- **User** (1) ↔ (Many) **Post**
- Posts have a foreign key `userId` referencing User's `id`
- User passwords are hashed with bcrypt (10 rounds)

## Authentication & Authorization

### Authentication Flow

**JWT Strategy:**
- Login endpoint: `POST /api/auth/login`
- Signup endpoint: `POST /api/auth/signup`
- JWT tokens are signed using `JWTKEY` from environment
- Token expiration defined by `TOKEN_EXPIRATION` env variable

**Strategies:**
1. **LocalStrategy** (`src/modules/auth/local.strategy.ts`)
   - Validates username/password during login
   - Uses `AuthService.validateUser()`

2. **JwtStrategy** (`src/modules/auth/jwt.strategy.ts`)
   - Validates JWT tokens from Authorization header
   - Format: `Bearer <token>` (configurable via `BEARER` env var)

### Protected Routes
Routes decorated with `@UseGuards(AuthGuard('jwt'))` require authentication:
- `POST /api/posts` - Create post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post

**Authorization logic:**
- Users can only update/delete their own posts
- Services check `userId` matches authenticated user

## API Endpoints

Base URL: `http://localhost:3000/api`

### Authentication
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /auth/login | No | Login with email & password |
| POST | /auth/signup | No | Register new user |

### Posts
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /posts | No | Get all posts (includes user data) |
| GET | /posts/:id | No | Get single post by ID |
| POST | /posts | JWT | Create new post |
| PUT | /posts/:id | JWT | Update own post |
| DELETE | /posts/:id | JWT | Delete own post |

## Development Workflows

### Setup & Installation

```bash
# Clone repository
git clone https://github.com/TAdev07/nestjs_blog_api.git
cd nestjs_blog_api

# Install dependencies
npm install

# Set up environment
cp .env.sample .env
# Edit .env with your database credentials

# Start PostgreSQL with Docker
docker-compose up -d

# Run development server
npm run start:dev
```

### Available Scripts

```bash
# Development
npm run start          # Start in production mode
npm run start:dev      # Start with hot-reload
npm run start:debug    # Start in debug mode

# Building
npm run build          # Compile TypeScript to dist/
npm run prebuild       # Clean dist folder

# Code Quality
npm run lint           # ESLint with auto-fix
npm run format         # Prettier formatting

# Testing
npm run test           # Run unit tests
npm run test:watch     # Run tests in watch mode
npm run test:cov       # Run tests with coverage
npm run test:e2e       # Run end-to-end tests
```

## Code Style & Conventions

### TypeScript Configuration
- Target: ES2017
- Decorators enabled (`experimentalDecorators: true`)
- Strict mode partially disabled (`strictNullChecks: false`, `noImplicitAny: false`)
- Output directory: `./dist`

### ESLint Rules
- Parser: `@typescript-eslint/parser`
- Extends: `@typescript-eslint/recommended` + Prettier
- Disabled rules:
  - `@typescript-eslint/interface-name-prefix`
  - `@typescript-eslint/explicit-function-return-type`
  - `@typescript-eslint/explicit-module-boundary-types`
  - `@typescript-eslint/no-explicit-any`

### Prettier Configuration
```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

### Naming Conventions

**Files:**
- Entities: `*.entity.ts` (e.g., `user.entity.ts`)
- DTOs: `*.dto.ts` (e.g., `create-post.dto.ts`)
- Services: `*.service.ts`
- Controllers: `*.controller.ts`
- Modules: `*.module.ts`
- Guards: `*.guard.ts`
- Strategies: `*.strategy.ts`
- Tests: `*.spec.ts` (unit), `*.e2e-spec.ts` (e2e)

**Code:**
- Classes: PascalCase (e.g., `PostsService`, `CreatePostDto`)
- Files: kebab-case (e.g., `posts.service.ts`)
- Constants: UPPER_SNAKE_CASE (e.g., `USER_REPOSITORY`)
- Variables/functions: camelCase

## Validation & Error Handling

### Request Validation
- **Global pipe**: `ValidationPipe` registered in `main.ts:10`
- Uses `class-validator` decorators in DTOs
- Validation failures throw `UnprocessableEntityException` (422)

**Example DTO:**
```typescript
export class CreatePostDto {
  @IsNotEmpty()
  @MinLength(4)
  readonly title: string;

  @IsNotEmpty()
  readonly body: string;
}
```

### Common Exceptions
- `NotFoundException` (404) - Resource not found
- `UnprocessableEntityException` (422) - Validation failure
- `ForbiddenException` (403) - User already exists

## Testing

### Unit Tests
- Framework: Jest
- Location: `*.spec.ts` files next to source files
- Root directory: `src/`
- Test regex: `.*\.spec\.ts$`

### E2E Tests
- Location: `test/` directory
- Config: `test/jest-e2e.json`
- Run with: `npm run test:e2e`

## Docker Support

**Services in `docker-compose.yml`:**
1. **postgres** - PostgreSQL database (port 35000:5432)
2. **postgres_admin** - pgAdmin4 web interface (port 5050:80)
3. **api** - NestJS application (port 8080:3000)

**Access:**
- API: `http://localhost:8080/api`
- pgAdmin: `http://localhost:5050` (admin@admin.de / password)

## Important Constants

Located in `src/core/constants/index.ts`:

```typescript
export const SEQUELIZE = 'SEQUELIZE';
export const DEVELOPMENT = 'development';
export const TEST = 'test';
export const PRODUCTION = 'production';
export const USER_REPOSITORY = 'USER_REPOSITORY';
export const POST_REPOSITORY = 'POST_REPOSITORY';
```

These are used for dependency injection and environment switching.

## Tips for AI Assistants

### When Making Changes

1. **Follow existing patterns:**
   - Use the repository pattern for data access
   - Create DTOs with validation decorators
   - Use guards for authorization logic
   - Keep business logic in services, not controllers

2. **Module structure:**
   - New features should be in `src/modules/<feature-name>/`
   - Include: controller, service, module, entity, DTOs, providers
   - Register module in `app.module.ts`

3. **Database changes:**
   - Update entity files (e.g., `*.entity.ts`)
   - Add new models to `database.providers.ts:28`
   - Create providers for new repositories
   - Update constants if adding new repository tokens

4. **Authentication:**
   - Protected routes need `@UseGuards(AuthGuard('jwt'))`
   - Access user data via `@Request() req` → `req.user`
   - Check ownership before update/delete operations

5. **Validation:**
   - All request DTOs should use class-validator decorators
   - The global ValidationPipe handles all validation automatically
   - Return proper HTTP status codes (404, 422, 403, etc.)

### Common Pitfalls to Avoid

1. **Don't bypass the repository pattern** - Always use injected repositories
2. **Don't forget user ownership checks** - Verify `userId` matches for updates/deletes
3. **Don't expose passwords** - Always exclude password field in responses
4. **Don't skip DTO validation** - Create DTOs with proper decorators
5. **Don't hardcode the port** - Use environment variables (PORT in .env)

### When Adding New Endpoints

1. Create/update DTOs with validation
2. Add method to service
3. Add controller route with appropriate guards
4. Update this documentation with the new endpoint
5. Test with both authenticated and unauthenticated requests

### When Debugging

**Check these locations:**
- `src/main.ts:6` - Global prefix (`/api`)
- `src/main.ts:10` - Global validation pipe
- `src/core/database/database.providers.ts:13` - Environment detection
- Service methods - Business logic and error handling
- Guards - Authorization failures
- DTOs - Validation rules

### Environment Variables Priority

The app uses `@nestjs/config` with `isGlobal: true`, so environment variables are accessible everywhere via `ConfigService`. Make sure `.env` file exists and contains all required variables from `.env.sample`.

## Key Dependencies

**Production:**
- `@nestjs/common`, `@nestjs/core` - NestJS framework
- `@nestjs/jwt`, `@nestjs/passport` - Authentication
- `sequelize`, `sequelize-typescript` - ORM
- `pg` - PostgreSQL driver
- `bcrypt` - Password hashing
- `class-validator`, `class-transformer` - Validation
- `passport-jwt`, `passport-local` - Auth strategies

**Development:**
- `@nestjs/cli` - NestJS CLI
- `jest`, `ts-jest` - Testing
- `eslint`, `prettier` - Code quality
- `typescript` - Language compiler

## Current State & Known Patterns

**Sequelize usage:**
- Models use decorators from `sequelize-typescript`
- Relationships defined with `@ForeignKey`, `@BelongsTo`, etc.
- `sequelize.sync()` is called on startup (dev only - use migrations in production)

**Password handling:**
- Passwords hashed with bcrypt (10 rounds) in `auth.service.ts:64`
- Passwords excluded from responses using destructuring: `const { password, ...result } = user['dataValues']`

**JWT tokens:**
- Signed in `auth.service.ts:59`
- Validated in `jwt.strategy.ts`
- Returned on login and signup

## Version Information

- **Node version**: Requires Node 16+ (based on `@types/node` version)
- **NestJS version**: 8.3.1
- **TypeScript version**: 4.3.5
- **Sequelize version**: 6.16.2

---

**Last Updated**: 2025-11-25
**Repository**: https://github.com/TAdev07/nestjs_blog_api
**Branch**: claude/claude-md-midyah00cm24iw6u-01VioTRzMLSMaGPug5in38Bb
