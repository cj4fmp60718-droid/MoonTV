# CLAUDE.md - MoonTV Development Guide for AI Assistants

## Project Overview

**MoonTV** is an open-source, cross-platform video aggregation player built with Next.js 14, TypeScript, and Tailwind CSS. It provides multi-source video search, online playback, favorites synchronization, and playback history tracking with both local and cloud storage options.

- **Version**: 0.1.0
- **Primary Language**: TypeScript
- **Framework**: Next.js 14 (App Router)
- **Package Manager**: pnpm 10.12.4
- **License**: MIT

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Directory Structure](#directory-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [API Routes](#api-routes)
7. [Storage System](#storage-system)
8. [Authentication & Authorization](#authentication--authorization)
9. [Configuration Management](#configuration-management)
10. [Deployment](#deployment)
11. [Common Tasks](#common-tasks)
12. [Troubleshooting](#troubleshooting)

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Next.js 14 App Router                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐   │
│  │   Frontend    │  │   API Routes  │  │  Middleware   │   │
│  │   (React)     │  │   (Edge)      │  │   (Auth)      │   │
│  └───────────────┘  └───────────────┘  └───────────────┘   │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│                     Storage Abstraction Layer                │
│         (LocalStorage / Redis / Cloudflare D1)               │
├─────────────────────────────────────────────────────────────┤
│                  External Video API Sources                  │
│     (Multiple third-party video resource providers)          │
└─────────────────────────────────────────────────────────────┘
```

### Key Design Patterns

1. **App Router Architecture**: Uses Next.js 14's App Router with server components
2. **Edge Runtime**: API routes run on Edge runtime for optimal performance
3. **Storage Abstraction**: Unified interface (`IStorage`) for multiple storage backends
4. **Multi-Source Aggregation**: Fetches video data from multiple APIs in parallel
5. **Dynamic Configuration**: Runtime config loading for Docker/Serverless environments

---

## Directory Structure

```
MoonTV/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx         # Root layout
│   │   ├── page.tsx           # Home page
│   │   ├── globals.css        # Global styles
│   │   ├── api/               # API routes (Edge runtime)
│   │   │   ├── search/        # Video search endpoints
│   │   │   ├── detail/        # Video detail endpoints
│   │   │   ├── douban/        # Douban integration
│   │   │   ├── login/         # Authentication
│   │   │   ├── register/      # User registration
│   │   │   ├── favorites/     # User favorites
│   │   │   ├── searchhistory/ # Search history
│   │   │   ├── admin/         # Admin configuration
│   │   │   └── cron/          # Scheduled tasks
│   │   ├── login/             # Login page
│   │   ├── search/            # Search page
│   │   ├── play/              # Video player page
│   │   └── douban/            # Douban browse page
│   │
│   ├── components/            # React components
│   │   ├── PageLayout.tsx     # Layout wrapper
│   │   ├── Sidebar.tsx        # Desktop sidebar
│   │   ├── MobileBottomNav.tsx # Mobile navigation
│   │   ├── VideoCard.tsx      # Video card component
│   │   ├── EpisodeSelector.tsx # Episode selection
│   │   ├── ThemeProvider.tsx  # Theme management
│   │   └── ...                # Other UI components
│   │
│   ├── lib/                   # Utility libraries
│   │   ├── types.ts          # TypeScript type definitions
│   │   ├── config.ts         # Configuration management
│   │   ├── auth.ts           # Authentication utilities
│   │   ├── db.ts             # Database factory
│   │   ├── db.client.ts      # Client-side DB utilities
│   │   ├── redis.db.ts       # Redis implementation
│   │   ├── d1.db.ts          # Cloudflare D1 implementation
│   │   ├── downstream.ts     # Video API client
│   │   ├── douban.client.ts  # Douban API client
│   │   ├── fetchVideoDetail.ts # Video detail fetcher
│   │   ├── utils.ts          # Utility functions
│   │   └── admin.types.ts    # Admin config types
│   │
│   ├── middleware.ts         # Authentication middleware
│   └── styles/               # Additional styles
│
├── scripts/                   # Build scripts
│   ├── convert-config.js     # Convert config.json to runtime
│   └── generate-manifest.js  # Generate PWA manifest
│
├── public/                    # Static assets
│   ├── logo.png
│   ├── screenshot.png
│   └── icons/                # PWA icons
│
├── config.json               # API source configuration
├── package.json              # Dependencies
├── tsconfig.json             # TypeScript config
├── next.config.js            # Next.js config
├── tailwind.config.ts        # Tailwind config
├── postcss.config.js         # PostCSS config
├── .eslintrc.js              # ESLint config
├── .prettierrc               # Prettier config
├── Dockerfile                # Docker image
├── vercel.json               # Vercel config
└── README.md                 # Project documentation
```

---

## Technology Stack

### Core Technologies

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **Framework** | Next.js | 14.2.23 | React framework with App Router |
| **Language** | TypeScript | 4.9.5 | Type-safe JavaScript |
| **Styling** | Tailwind CSS | 3.4.17 | Utility-first CSS framework |
| **UI Library** | React | 18.2.0 | Component library |
| **Video Player** | ArtPlayer | 5.2.3 | Video playback |
| **Video Streaming** | HLS.js | 1.6.6 | HTTP Live Streaming support |
| **State Management** | React Context | - | Theme & site config |
| **Animation** | Framer Motion | 12.18.1 | UI animations |
| **Icons** | Lucide React | 0.438.0 | Icon library |

### Storage & Backend

| Technology | Purpose |
|-----------|---------|
| **Redis** | Cloud storage backend (optional) |
| **Cloudflare D1** | Serverless SQLite (optional) |
| **Upstash Redis** | Managed Redis for Serverless |

### Development Tools

| Tool | Purpose |
|------|---------|
| **pnpm** | Package manager |
| **ESLint** | Linting |
| **Prettier** | Code formatting |
| **Husky** | Git hooks |
| **Commitlint** | Commit message linting |
| **Jest** | Testing framework |

### Build & Deployment

| Platform | Tool |
|----------|------|
| **Docker** | Containerization |
| **Vercel** | Serverless deployment |
| **Cloudflare Pages** | Edge deployment with D1 |
| **next-pwa** | Progressive Web App support |

---

## Development Workflows

### Initial Setup

```bash
# Install dependencies
pnpm install

# Generate runtime config and manifest
pnpm gen:runtime
pnpm gen:manifest

# Start development server
pnpm dev
```

The dev server runs on `http://0.0.0.0:3000` (accessible on local network).

### Development Commands

```bash
# Development
pnpm dev              # Start dev server with config generation

# Building
pnpm build            # Production build with config generation
pnpm start            # Start production server
pnpm pages:build      # Build for Cloudflare Pages

# Code Quality
pnpm lint             # Run ESLint
pnpm lint:fix         # Fix linting issues and format
pnpm lint:strict      # Strict linting (max-warnings=0)
pnpm typecheck        # TypeScript type checking
pnpm format           # Format with Prettier
pnpm format:check     # Check formatting

# Testing
pnpm test             # Run tests
pnpm test:watch       # Run tests in watch mode

# Utilities
pnpm gen:runtime      # Generate runtime config from config.json
pnpm gen:manifest     # Generate PWA manifest
```

### Pre-commit Hooks

Husky is configured with:
- **Lint-staged**: Auto-format and lint staged files
- **Commitlint**: Enforce conventional commit messages

Commit message format: `type(scope): description`

Examples:
```
feat: add new video player controls
fix: resolve search pagination issue
docs: update deployment instructions
chore: upgrade dependencies
```

---

## Key Conventions

### Code Style

1. **TypeScript**: Strict mode enabled, no explicit `any` without justification
2. **Component Structure**:
   - Use functional components with hooks
   - Server components by default, mark client components with `'use client'`
   - Place components in `src/components/`
3. **Naming Conventions**:
   - Components: PascalCase (e.g., `VideoCard.tsx`)
   - Utilities: camelCase (e.g., `fetchVideoDetail.ts`)
   - Constants: UPPER_SNAKE_CASE (e.g., `API_CONFIG`)
4. **Imports**: Use path alias `@/` for src directory
5. **CSS**: Use Tailwind utility classes, avoid custom CSS unless necessary

### File Organization

- **API Routes**: Each endpoint in its own directory with `route.ts`
- **Components**: One component per file
- **Types**: Define in `src/lib/types.ts` or adjacent to usage
- **Server vs Client**:
  - Default to server components
  - Use `'use client'` only when needed (hooks, browser APIs, interactivity)

### Environment Variables

```bash
# Required for password protection
PASSWORD=your_password

# Storage configuration
NEXT_PUBLIC_STORAGE_TYPE=localstorage  # or 'redis' or 'd1'
REDIS_URL=redis://host:6379            # If using Redis
USERNAME=admin                          # Admin username (Redis/D1 mode)

# Site configuration
SITE_NAME=MoonTV
ANNOUNCEMENT=Your custom announcement
NEXT_PUBLIC_ENABLE_REGISTER=false      # Allow user registration
NEXT_PUBLIC_SEARCH_MAX_PAGE=5          # Max pages to fetch per source
NEXT_PUBLIC_IMAGE_PROXY=               # Image proxy URL prefix

# Docker environment flag
DOCKER_ENV=true                         # Load config.json dynamically
```

---

## API Routes

### Route Structure

All API routes use **Edge Runtime** for performance:

```typescript
export const runtime = 'edge';
```

### Key Endpoints

#### Search API
- **Endpoint**: `/api/search?q={query}`
- **Method**: GET
- **Description**: Searches all enabled video sources in parallel
- **Response**:
  ```json
  {
    "results": [
      {
        "id": "123",
        "title": "Movie Title",
        "poster": "https://...",
        "episodes": ["Episode 1$url", ...],
        "source": "source_key",
        "source_name": "Source Name",
        "year": "2024",
        "type_name": "电影"
      }
    ]
  }
  ```

#### Detail API
- **Endpoint**: `/api/detail?source={source}&id={id}`
- **Method**: GET
- **Description**: Fetches detailed video information
- **Response**: Video detail with full episode list

#### Authentication
- **Login**: `/api/login` (POST)
- **Register**: `/api/register` (POST)
- **Logout**: `/api/logout` (POST)

#### User Data
- **Favorites**: `/api/favorites` (GET, POST, DELETE)
- **Search History**: `/api/searchhistory` (GET, POST, DELETE)

#### Admin (Redis/D1 only)
- **Config**: `/api/admin/source`, `/api/admin/site`, `/api/admin/user`
- **Reset**: `/api/admin/reset` (Reset to default config)

### Adding a New API Route

1. Create directory: `src/app/api/your-endpoint/`
2. Create `route.ts`:

```typescript
import { NextResponse } from 'next/server';

export const runtime = 'edge';

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const param = searchParams.get('param');

  try {
    // Your logic here
    return NextResponse.json({ data: result });
  } catch (error) {
    return NextResponse.json(
      { error: 'Error message' },
      { status: 500 }
    );
  }
}
```

---

## Storage System

### Storage Abstraction

MoonTV uses a unified `IStorage` interface defined in `src/lib/types.ts`:

```typescript
export interface IStorage {
  // Play records
  getPlayRecord(userName: string, key: string): Promise<PlayRecord | null>;
  setPlayRecord(userName: string, key: string, record: PlayRecord): Promise<void>;
  getAllPlayRecords(userName: string): Promise<{ [key: string]: PlayRecord }>;
  deletePlayRecord(userName: string, key: string): Promise<void>;

  // Favorites
  getFavorite(userName: string, key: string): Promise<Favorite | null>;
  setFavorite(userName: string, key: string, favorite: Favorite): Promise<void>;
  getAllFavorites(userName: string): Promise<{ [key: string]: Favorite }>;
  deleteFavorite(userName: string, key: string): Promise<void>;

  // Users (Redis/D1 only)
  registerUser(userName: string, password: string): Promise<void>;
  verifyUser(userName: string, password: string): Promise<boolean>;
  checkUserExist(userName: string): Promise<boolean>;
  changePassword(userName: string, newPassword: string): Promise<void>;
  deleteUser(userName: string): Promise<void>;
  getAllUsers(): Promise<string[]>;

  // Search history
  getSearchHistory(userName: string): Promise<string[]>;
  addSearchHistory(userName: string, keyword: string): Promise<void>;
  deleteSearchHistory(userName: string, keyword?: string): Promise<void>;

  // Admin config (Redis/D1 only)
  getAdminConfig(): Promise<AdminConfig | null>;
  setAdminConfig(config: AdminConfig): Promise<void>;
}
```

### Storage Modes

#### 1. LocalStorage Mode (Default)
- **Client-side only**: Data stored in browser
- **No user accounts**: Single password for site access
- **Use case**: Personal deployment, testing

#### 2. Redis Mode
- **Server-side storage**: Data persists across devices
- **Multi-user**: User accounts with registration
- **Admin panel**: Runtime configuration management
- **Use case**: Docker deployment with Redis container

#### 3. Cloudflare D1 Mode
- **Serverless SQLite**: Global edge database
- **Multi-user**: User accounts with registration
- **Admin panel**: Runtime configuration management
- **Use case**: Cloudflare Pages deployment

### Selecting Storage Implementation

```typescript
// src/lib/db.ts
export function getStorage(): IStorage | null {
  const storageType = process.env.NEXT_PUBLIC_STORAGE_TYPE || 'localstorage';

  if (storageType === 'redis') {
    return new RedisStorage();
  } else if (storageType === 'd1') {
    return new D1Storage();
  }

  return null; // LocalStorage mode (client-side)
}
```

---

## Authentication & Authorization

### Middleware-based Authentication

Authentication is handled by `src/middleware.ts`:

1. **LocalStorage Mode**:
   - Single password check against `process.env.PASSWORD`
   - Password stored in cookie

2. **Redis/D1 Mode**:
   - Username + HMAC signature verification
   - Signature generated with `process.env.PASSWORD` as secret

### Auth Flow

```typescript
// Cookie structure
{
  password?: string;      // LocalStorage mode only
  username?: string;      // Redis/D1 mode
  signature?: string;     // HMAC-SHA256 signature
  timestamp?: number;
}
```

### Protected Routes

Middleware protects all routes except:
- `/_next/*` (Next.js internals)
- `/login`, `/api/login`, `/api/register`
- Static assets (`/favicon.ico`, `/manifest.json`, etc.)

### User Roles (Redis/D1 mode)

- **Owner**: Site administrator (set via `USERNAME` env var)
- **Admin**: Can manage users and sources (set by owner)
- **User**: Regular user with favorites and history

---

## Configuration Management

### config.json Structure

```json
{
  "cache_time": 7200,
  "api_site": {
    "site_key": {
      "api": "https://api.example.com/api.php/provide/vod",
      "name": "Site Display Name",
      "detail": "https://detail.example.com"
    }
  }
}
```

### Build-time Config Generation

```bash
# scripts/convert-config.js
# Converts config.json to src/lib/runtime.ts
pnpm gen:runtime
```

Generated file: `src/lib/runtime.ts`

### Runtime Config Loading

- **Docker**: Reads `config.json` at runtime using `fs`
- **Serverless**: Uses build-time generated `runtime.ts`

### Admin Configuration (Redis/D1)

Accessible at `/admin` for admins:

- **Site Config**: Site name, announcement, cache time
- **User Config**: User management, registration toggle
- **Source Config**: Enable/disable video sources, add custom sources

---

## Deployment

### Docker Deployment

```bash
# Build image
docker build -t moontv:latest .

# Run with LocalStorage
docker run -d \
  -p 3000:3000 \
  -e PASSWORD=your_password \
  --name moontv \
  moontv:latest

# Run with Redis
docker-compose up -d
```

**docker-compose.yml** (Redis mode):
```yaml
services:
  moontv-core:
    image: ghcr.io/senshinya/moontv:latest
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=redis
      - REDIS_URL=redis://moontv-redis:6379
      - NEXT_PUBLIC_ENABLE_REGISTER=true
    depends_on:
      - moontv-redis

  moontv-redis:
    image: redis
    restart: unless-stopped
```

### Vercel Deployment

1. Fork the repository
2. Import to Vercel
3. Set environment variables:
   ```
   PASSWORD=your_password
   NEXT_PUBLIC_STORAGE_TYPE=localstorage
   ```
4. Deploy

### Cloudflare Pages Deployment

#### Without D1 (LocalStorage)
1. Fork repository
2. Connect to Cloudflare Pages
3. Build settings:
   - **Build command**: `pnpm install --frozen-lockfile && pnpm run pages:build`
   - **Build output**: `.vercel/output/static`
4. Set environment variables
5. Set compatibility flag: `nodejs_compat`

#### With D1 (Multi-user)
1. Create D1 database in Cloudflare dashboard
2. Run SQL initialization from `D1初始化.md`
3. Bind D1 database to Pages project (variable name: `DB`)
4. Set environment variables:
   ```
   NEXT_PUBLIC_STORAGE_TYPE=d1
   USERNAME=admin
   PASSWORD=admin_password
   ```
5. Deploy

---

## Common Tasks

### Adding a New Video Source

1. **Edit config.json**:
```json
{
  "api_site": {
    "new_source": {
      "api": "https://new-api.com/api.php/provide/vod",
      "name": "New Source Name",
      "detail": "https://new-api.com"
    }
  }
}
```

2. **Regenerate runtime config**:
```bash
pnpm gen:runtime
```

3. **Rebuild and deploy**

### Modifying Site Theme

1. **Edit Tailwind config**: `tailwind.config.ts`
2. **Update theme colors**: Modify color definitions
3. **Update ThemeProvider**: `src/components/ThemeProvider.tsx`

### Creating a New Page

1. **Create page directory**: `src/app/your-page/`
2. **Add page.tsx**:
```typescript
export default function YourPage() {
  return (
    <div>
      <h1>Your Page</h1>
    </div>
  );
}
```

3. **Update navigation** in `Sidebar.tsx` and `MobileBottomNav.tsx`

### Updating Video Player

ArtPlayer configuration is in the video player component. Key files:
- Play page: `src/app/play/page.tsx`
- Episode selector: `src/components/EpisodeSelector.tsx`

---

## Troubleshooting

### Common Issues

#### 1. "NEXT_PUBLIC_STORAGE_TYPE not working"
- **Cause**: Environment variable not set or not prefixed with `NEXT_PUBLIC_`
- **Solution**: Client-side env vars must have `NEXT_PUBLIC_` prefix

#### 2. "API sources not loading in Docker"
- **Cause**: `config.json` not mounted or `DOCKER_ENV` not set
- **Solution**:
  - Set `DOCKER_ENV=true`
  - Ensure `config.json` is in container working directory

#### 3. "Module not found" errors
- **Cause**: Missing dependencies or incorrect path aliases
- **Solution**:
  ```bash
  rm -rf node_modules .next
  pnpm install
  pnpm dev
  ```

#### 4. "Redis connection failed"
- **Cause**: Incorrect `REDIS_URL` or Redis not running
- **Solution**: Verify Redis is accessible and URL is correct

#### 5. "Authentication loop on Cloudflare"
- **Cause**: Middleware signature verification failing
- **Solution**: Ensure `PASSWORD` env var is set as a secret (not plaintext)

### Debugging Tips

1. **Enable verbose logging**: Check server console and browser console
2. **Check middleware**: Add console.log in `src/middleware.ts` to debug auth issues
3. **Inspect API responses**: Use browser DevTools Network tab
4. **Test Edge runtime**: Some Node.js APIs don't work in Edge runtime

---

## Additional Resources

- **Next.js 14 Documentation**: https://nextjs.org/docs
- **Tailwind CSS**: https://tailwindcss.com/docs
- **ArtPlayer**: https://github.com/zhw2590582/ArtPlayer
- **Cloudflare Pages**: https://developers.cloudflare.com/pages
- **Vercel Deployment**: https://vercel.com/docs

---

## Contributing Guidelines

When contributing to MoonTV:

1. **Follow coding conventions** outlined in this document
2. **Write meaningful commit messages** using conventional commits
3. **Test thoroughly**: Ensure changes work in all deployment modes
4. **Update documentation**: Keep README.md and CLAUDE.md in sync
5. **Respect the architecture**: Don't bypass storage abstraction layer

---

**Document Version**: 1.0.0
**Last Updated**: 2025-11-17
**Maintained By**: AI Assistant Analysis
