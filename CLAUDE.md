# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Task Vantage Demo is a microservices-based task management platform demonstrating Auth0 integration patterns across 4 services:

- **API Service** (`src/api/`) - Hono REST API with Auth0 JWT validation, supports in-memory or Redis storage
- **MCP Service** (`src/mcp/`) - Hono server with mcp-handler + Custom Token Exchange (CTE)
- **Agent Service** (`src/agent/`) - LlamaIndex agent with OpenAI integration and web chat UI
- **Web App Service** (`src/webapp/`) - Frontend with Auth0 OAuth2 flow for task management

**Unified Architecture Benefits:**
- All services use Hono framework for consistency and code reuse
- Same deployment pattern for local development and Vercel serverless
- Unified Auth0 integration patterns across all services
- DRY (Don't Repeat Yourself) principle applied throughout

Each service runs independently and communicates via HTTP APIs with bearer token authentication.

## Development Commands

### Local Development
```bash
# Start all services in parallel (opens browser tabs)
npm run dev:all

# Start individual services
npm run dev:api        # Port 8787
npm run dev:mcp        # Port 8080
npm run dev:agent      # Port 3000
npm run dev:webapp     # Port 3001

# Development with file watching
npm run dev:agent:watch
npm run dev:webapp:watch
```

### Vercel Deployment
```bash
# One-time setup (links projects)
npm run bootstrap:all

# Deploy all services
npm run deploy:all        # Sequential (safer)
npm run deploy:parallel   # Parallel (faster)

# Deploy individual services
npm run deploy:api
npm run deploy:mcp
npm run deploy:agent
npm run deploy:webapp

# Monitor deployments
npm run logs:all
npm run logs:api
npm run logs:mcp
npm run logs:agent
npm run logs:webapp
```

## Architecture Patterns

### Service Communication Flow
```
Claude Desktop -> MCP Server -> API Service -> Store (Memory/Redis)
Web Browser -> Web App -> API Service -> Store (Memory/Redis)
Agent UI -> Agent Service -> MCP Server -> API Service -> Store (Memory/Redis)
```

### Authentication Architecture
- **API Service**: Validates JWT tokens from Auth0 using `@auth0/auth0-api-js`
- **MCP Service**: Uses Custom Token Exchange (CTE) to convert MCP tokens -> API tokens
- **Agent Service**: Uses Auth0 sessions for `/chat/*` routes, forwards tokens to MCP
- **Web App**: Uses OAuth2 Authorization Code flow, extracts access tokens for API calls

### Data Models
The API uses a configurable store (`src/api/store.js`) with two main entities:
- **Projects**: `{ id, orgId, name, description, createdAt }`
- **Tasks**: `{ id, orgId, projectId, title, description, ownerId, dueAt, status, tags, comments, createdAt, updatedAt, createdBy }`

**Storage Backends:**
- **In-memory** (default): Used when `REDIS_URL` is not set or `STORE_MEMORY=1`
- **Redis**: Used when `REDIS_URL` is set (automatically provided by Vercel)

## Key Implementation Details

### Environment Configuration
- Each service has its own `env.js` file with environment variable handling
- Auth0 integration requires: `AUTH0_DOMAIN`, client credentials, and audience
- Services detect missing config and fall back to "no auth" mode for development

### API Endpoints and Scopes

| Endpoint | Method | Scope Required | Description |
|----------|--------|----------------|-------------|
| `/projects` | GET | `projects:read` | List projects with optional `q` search |
| `/projects` | POST | `projects:write` | Create a project |
| `/projects/:id` | DELETE | `projects:write` | Delete project and all its tasks |
| `/tasks` | GET | `tasks:read` | List/filter tasks (pagination, filters) |
| `/tasks` | POST | `tasks:write` | Create a task |
| `/tasks/:id` | GET | `tasks:read` | Get task by ID |
| `/tasks/:id` | DELETE | `tasks:write` | Delete a task |
| `/tasks/:id/status` | PATCH | `tasks:write` | Update task status |
| `/tasks/:id/assign` | PATCH | `tasks:write` | Reassign task owner |
| `/tasks/:id/comments` | POST | `tasks:write` | Add comment to task |
| `/tasks/:id/tags` | PATCH | `tasks:write` | Add/remove tags |
| `/tasks-due-soon` | GET | `tasks:read` | List tasks due within N days |
| `/admin/clear` | POST | `projects:write` | Clear all data (admin) |

### MCP Tools Implementation
The MCP server (`src/mcp/app.js`) exposes 11 tools:
- `tv_create_project`, `tv_list_projects`, `tv_delete_project`
- `tv_create_task`, `tv_get_task`, `tv_list_tasks`, `tv_delete_task`
- `tv_update_task_status`, `tv_assign_task`, `tv_comment_task`, `tv_tag_task`
- `tv_due_soon`

All tools use Zod schemas for validation and forward requests to the API service.

**MCP Server Instructions** (provided to LLM clients):
- "my tasks" queries filter by current user's ownerId
- Status values: `todo`, `in_progress`, `done`
- Prefer list/search before mutations
- Refresh data before bulk operations (concurrent access warning)

### Agent Local Tools
The Agent service (`src/agent/tools.js`) provides 2 local tools in addition to MCP tools:
- `get_current_time` - Returns current ISO timestamp
- `calculate` - Basic math expression evaluation

### Custom Token Exchange (CTE)
The MCP service implements Auth0 CTE in `src/mcp/client.js`:
1. Caches exchanged tokens with 30-second clock skew
2. Max cache size of 200 entries with LRU eviction
3. Falls back to forwarding original tokens if CTE fails
4. Extracts scopes from JWT payload for response metadata

### Logging System
Centralized logging in `src/utils/logger.js`:
- Global toggle: `LOG_VERBOSE=true`
- Per-component: `LOG_MCP_SERVER=true`, `LOG_API_SERVER=true`, etc.
- Methods: `log()`, `warn()`, `error()`, `newRequest()`
- Sequential request IDs for cross-service tracing

### Protected Resource Metadata (PRM)
The MCP service exposes RFC 9728 compliant PRM endpoints:
- `/.well-known/oauth-protected-resource/mcp` (primary)
- `/.well-known/oauth-protected-resource` (fallback)
- `/mcp/.well-known/openid-configuration` (OIDC discovery redirect)

### Vercel Deployment Strategy

**Deployment Process** (see [VERCEL.md](docs/VERCEL.md) for complete details):

1. **Copy Phase**: `cp -r src vercel/[service]/` + `cp package*.json vercel/[service]/`
2. **Link Phase**: `vercel link --project task-vantage-[service] --yes`
3. **Deploy Phase**: `vercel --prod --yes`

**Key Points**:
- Each service gets the **complete** `src/` codebase (not just its own directory)
- Serverless entry points in `vercel/[service]/api/index.js` import from `../src/[service]/app.js`
- **Unified**: MCP uses `mcp-handler` for both local development and Vercel deployment
- Environment variables must use **deployed URLs** (not localhost)
- All 4 services deploy to separate Vercel projects with individual domains

## Development Guidelines

### Adding New API Endpoints
1. Add route to `src/api/app.js` with scope checking using `requireScope()`
2. Update MCP tools in `src/mcp/app.js` if needed
3. Add corresponding Web App proxy routes in `src/webapp/app.js`

### Adding New MCP Tools
1. Define tool in `src/mcp/app.js` using `server.tool()` with Zod schema
2. Use `createSession(extra)` to get auth info
3. Call API via `callApi()` from `src/mcp/client.js`
4. Return formatted result using `formatResult(data)`

### Authentication Debugging
- Enable verbose logging: `LOG_VERBOSE=true npm run dev:all`
- Check token flows in logs (tokens are sanitized to first character)
- Verify scope requirements match between services
- Test both authenticated and "no auth" modes

### Environment Variables

**Required for all services:**
- `AUTH0_DOMAIN` - Your Auth0 tenant domain

**API Service:**
- `API_PORT` (default: 8787)
- `API_BASE_URL` (default: `http://localhost:8787`)
- `API_AUTH0_AUDIENCE` - JWT audience for API tokens
- `API_DEFAULT_ORG` (default: `demo-org`)
- `REDIS_URL` (optional) - Redis connection URL for persistent storage
- `STORE_MEMORY=1` (optional) - Force in-memory storage even with Redis

**MCP Service:**
- `MCP_PORT` (default: 8080)
- `MCP_BASE_URL` (default: `http://localhost:8080`)
- `MCP_AUTH0_AUDIENCE` - JWT audience for MCP tokens
- `MCP_AUTH0_CLIENT_ID`, `MCP_AUTH0_CLIENT_SECRET` - For CTE
- `MCP_AUTH0_SUBJECT_TOKEN_TYPE` (default: `urn:taskvantage:mcp`)
- `MCP_AUTH0_EXCHANGE_SCOPE` - Scopes for exchanged tokens

**Agent Service:**
- `AGENT_PORT` (default: 3000)
- `AGENT_BASE_URL` (default: `http://localhost:3000`)
- `AGENT_AUTH0_CLIENT_ID`, `AGENT_AUTH0_CLIENT_SECRET`
- `AGENT_SESSION_SECRET` - Session encryption key
- `OPENAI_API_KEY` - OpenAI API key for LLM

**Web App Service:**
- `WEBAPP_PORT` (default: 3001)
- `WEBAPP_BASE_URL` (default: `http://localhost:3001`)
- `WEBAPP_AUTH0_CLIENT_ID`, `WEBAPP_AUTH0_CLIENT_SECRET`
- `WEBAPP_SESSION_SECRET` - Session encryption key

**Critical for Vercel**: Use deployed URLs in `*_BASE_URL` variables.

### Testing Authentication Flows
- **MCP**: Use Claude Desktop with MCP configuration
- **Agent**: Visit `/chat/app` for authenticated routes, `/` for public
- **Web App**: Visit `/app` for authenticated routes, `/` for public
- **API**: Test with `curl` using bearer tokens

## File Structure Reference

```
src/
├── api/
│   ├── app.js      # Hono routes and business logic
│   ├── auth.js     # JWT validation middleware
│   ├── env.js      # Environment configuration
│   ├── store.js    # Memory/Redis storage abstraction
│   └── index.js    # Server entry point
├── mcp/
│   ├── app.js      # MCP tools and Hono server
│   ├── auth.js     # Token exchange functions
│   ├── client.js   # API client with CTE
│   ├── env.js      # Environment configuration
│   └── index.js    # Server entry point
├── agent/
│   ├── app.js      # Hono routes with auth
│   ├── agent.js    # LlamaIndex agent logic
│   ├── tools.js    # Local + MCP tool management
│   ├── mcp.js      # MCP client connection
│   ├── memory.js   # Conversation memory
│   ├── env.js      # Environment configuration
│   └── index.js    # Server entry point
├── webapp/
│   ├── app.js      # Hono routes with OAuth2
│   ├── env.js      # Environment configuration
│   └── index.js    # Server entry point
└── utils/
    └── logger.js   # Centralized logging utility

vercel/
├── api/api/index.js      # Vercel entry point
├── mcp/api/index.js      # Vercel entry point
├── agent/api/index.js    # Vercel entry point
└── webapp/api/index.js   # Vercel entry point
```

## Service Dependencies

### Runtime Dependencies
- API: Hono, @auth0/auth0-api-js, redis (optional)
- MCP: Hono, mcp-handler, @auth0/auth0-api-js, zod
- Agent: Hono, @auth0/auth0-hono, llamaindex, @llamaindex/openai
- Web App: Hono, @auth0/auth0-hono

### Shared Utilities
- `src/utils/logger.js` - Centralized logging system
- Each service has its own `env.js` for environment handling
- Common auth patterns across services (scope checking, token forwarding)

## Troubleshooting Common Issues

### Auth0 Configuration
- Verify callback URLs match service base URLs
- Check audience matches between MCP and API services
- Ensure client credentials are for correct applications
- Test token exchange configuration separately

### Service Communication
- **Local**: Services communicate via localhost URLs
- **Vercel**: Services communicate via public Vercel URLs
- Update `*_BASE_URL` environment variables for each deployment target
- Check CORS if cross-origin issues occur
- Verify network connectivity between Vercel functions
- Use logging to trace request flows across services

### Storage Issues
- Check `REDIS_URL` is set correctly for Redis backend
- Use `STORE_MEMORY=1` to force in-memory for debugging
- Redis errors fall back gracefully (logged as warnings)

### Vercel-Specific Issues
- **File copying**: All deployment scripts copy the entire `src/` directory to each service
- **Entry points**: Each service has a wrapper in `vercel/[service]/api/index.js`
- **Unified deployment**: MCP uses the same Hono + mcp-handler pattern for both local and Vercel
- **Bootstrap required**: Run `npm run bootstrap:all` after cloning to link projects
- **Environment sync**: Vercel environment variables are separate from local `.env`
- **Redis**: `REDIS_URL` is automatically provided by Vercel KV

### Development Environment
- Requires Node.js 22+
- Services must run on documented ports for cross-references
- Use `npm run dev:all` to ensure proper startup order
- Check that all required environment variables are set
- Test both local and deployed configurations
