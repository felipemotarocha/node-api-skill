---
name: create-node-api
description: Creates a Node.js REST API with TypeScript, Fastify, Zod validation, Swagger docs, and Scalar UI. Use when the user wants to create a new API, backend project, or REST service from scratch.
---

# Create Node.js API Skill

When the user asks to create a new API, follow these steps precisely.

## 1. Gather Requirements

Ask the user:
- **API name**: What should the project be called?
- **Resources/entities**: What are the main resources? (e.g., users, products, tasks)
- **For each resource**: What fields does it have? What CRUD operations are needed?

## 2. Project Structure

Create the project with this exact structure:

```
<project-name>/
├── src/
│   ├── index.ts          # Server setup, plugins, route registration
│   ├── routes/           # One file per resource
│   │   └── <resource>.ts # Routes with ALL logic inline
│   └── schemas/
│       └── index.ts      # All Zod schemas centralized
├── .gitignore
├── .npmrc
├── .nvmrc
├── package.json
├── tsconfig.json
└── .env
```

## 3. Configuration Files

### package.json

```json
{
  "name": "<project-name>",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx --watch src/index.ts"
  },
  "engines": {
    "node": "24.x"
  },
  "packageManager": "pnpm@10.30.0",
  "devDependencies": {
    "@types/node": "24",
    "pino-pretty": "13.0.0",
    "tsx": "4.21.0",
    "typescript": "5.9.3"
  },
  "dependencies": {
    "@fastify/cors": "11.2.0",
    "@fastify/swagger": "9.7.0",
    "@scalar/fastify-api-reference": "1.44.20",
    "dotenv": "17.3.1",
    "fastify": "5.7.4",
    "fastify-type-provider-zod": "6.1.0",
    "zod": "4.3.6"
  }
}
```

### tsconfig.json

```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "target": "es2024",
    "skipLibCheck": true,
    "strict": true,
    "outDir": "./dist"
  },
  "include": ["src"]
}
```

### .gitignore

```
node_modules
dist
*.db
.env
```

### .npmrc

```
engine-strict=true
```

### .nvmrc

Always create a `.nvmrc` file with the Node.js version matching the `engines` field, then run `nvm use` to activate it.

```
24
```

### .env

```
PORT=3333
```

## 4. Server Entry Point (src/index.ts)

Always use this exact pattern:

```typescript
import "dotenv/config";

import fastifyCors from "@fastify/cors";
import fastifySwagger from "@fastify/swagger";
import fastifyApiReference from "@scalar/fastify-api-reference";
import Fastify from "fastify";
import {
  jsonSchemaTransform,
  serializerCompiler,
  validatorCompiler,
  ZodTypeProvider,
} from "fastify-type-provider-zod";
import z from "zod";

// Import route modules here
// import { someRoutes } from "./routes/some.js";

const app = Fastify({
  logger: {
    transport: {
      target: "pino-pretty",
      options: {
        translateTime: "HH:MM:ss Z",
        ignore: "pid,hostname",
      },
    },
  },
});

app.setValidatorCompiler(validatorCompiler);
app.setSerializerCompiler(serializerCompiler);

await app.register(fastifySwagger, {
  openapi: {
    info: {
      title: "<API Title>",
      description: "<API Description>",
      version: "1.0.0",
    },
    servers: [
      {
        description: "Localhost",
        url: `http://localhost:${process.env.PORT || 3333}`,
      },
    ],
  },
  transform: jsonSchemaTransform,
});

await app.register(fastifyCors, {
  origin: ["http://localhost:3000"],
  credentials: true,
});

await app.register(fastifyApiReference, {
  routePrefix: "/docs",
  configuration: {
    sources: [
      {
        title: "<API Title>",
        slug: "<project-slug>",
        url: "/swagger.json",
      },
    ],
  },
});

// Register routes
// await app.register(someRoutes, { prefix: "/some" });

app.withTypeProvider<ZodTypeProvider>().route({
  method: "GET",
  url: "/swagger.json",
  schema: { hide: true },
  handler: async () => {
    return app.swagger();
  },
});

app.withTypeProvider<ZodTypeProvider>().route({
  method: "GET",
  url: "/",
  schema: {
    description: "Health check",
    tags: ["Health"],
    response: {
      200: z.object({
        message: z.string(),
      }),
    },
  },
  handler: () => {
    return { message: "Hello World" };
  },
});

const port = Number(process.env.PORT) || 3333;

try {
  await app.listen({ port });
  app.log.info(`API docs available at http://localhost:${port}/docs`);
} catch (err) {
  app.log.error(err);
  process.exit(1);
}
```

## 5. Schemas File (src/schemas/index.ts)

Centralize all Zod schemas in a single file:

```typescript
import z from "zod";

// Reusable error schema
export const ErrorSchema = z.object({
  error: z.string(),
  code: z.string(),
});

// Per-resource schemas
export const <Resource>Schema = z.object({
  id: z.string().uuid(),
  // ... fields matching the resource
  createdAt: z.string().datetime(),
});

export const Create<Resource>BodySchema = z.object({
  // ... only the fields the user sends (no id, no createdAt)
});

export const Update<Resource>BodySchema = z.object({
  // ... fields that can be updated, all optional with .optional()
});
```

## 6. Route Pattern (src/routes/<resource>.ts)

**IMPORTANT**: Keep ALL logic inline in the route handlers. Do NOT create separate use-case classes, services, or repositories. Import schemas from `../schemas/index.js`. The goal is maximum simplicity.

```typescript
import { FastifyInstance } from "fastify";
import { ZodTypeProvider } from "fastify-type-provider-zod";
import z from "zod";

import {
  ErrorSchema,
  <Resource>Schema,
  Create<Resource>BodySchema,
  Update<Resource>BodySchema,
} from "../schemas/index.js";

// In-memory storage
const <resources>: z.output<typeof <Resource>Schema>[] = [];

export const <resource>Routes = async (app: FastifyInstance) => {
  // LIST
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "GET",
    url: "/",
    schema: {
      tags: ["<Resources>"],
      summary: "List all <resources>",
      response: {
        200: z.array(<Resource>Schema),
      },
    },
    handler: async (request, reply) => {
      return reply.status(200).send(<resources>);
    },
  });

  // GET BY ID
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "GET",
    url: "/:id",
    schema: {
      tags: ["<Resources>"],
      summary: "Get <resource> by ID",
      params: z.object({ id: z.string().uuid() }),
      response: {
        200: <Resource>Schema,
        404: ErrorSchema,
      },
    },
    handler: async (request, reply) => {
      const item = <resources>.find((r) => r.id === request.params.id);
      if (!item) {
        return reply.status(404).send({ error: "<Resource> not found", code: "NOT_FOUND" });
      }
      return reply.status(200).send(item);
    },
  });

  // CREATE
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "POST",
    url: "/",
    schema: {
      tags: ["<Resources>"],
      summary: "Create a <resource>",
      body: Create<Resource>BodySchema,
      response: {
        201: <Resource>Schema,
      },
    },
    handler: async (request, reply) => {
      const item = {
        id: crypto.randomUUID(),
        ...request.body,
        createdAt: new Date().toISOString(),
      };
      <resources>.push(item);
      return reply.status(201).send(item);
    },
  });

  // UPDATE
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "PUT",
    url: "/:id",
    schema: {
      tags: ["<Resources>"],
      summary: "Update a <resource>",
      params: z.object({ id: z.string().uuid() }),
      body: Update<Resource>BodySchema,
      response: {
        200: <Resource>Schema,
        404: ErrorSchema,
      },
    },
    handler: async (request, reply) => {
      const index = <resources>.findIndex((r) => r.id === request.params.id);
      if (index === -1) {
        return reply.status(404).send({ error: "<Resource> not found", code: "NOT_FOUND" });
      }
      <resources>[index] = { ...<resources>[index], ...request.body };
      return reply.status(200).send(<resources>[index]);
    },
  });

  // DELETE
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "DELETE",
    url: "/:id",
    schema: {
      tags: ["<Resources>"],
      summary: "Delete a <resource>",
      params: z.object({ id: z.string().uuid() }),
      response: {
        204: z.null(),
        404: ErrorSchema,
      },
    },
    handler: async (request, reply) => {
      const index = <resources>.findIndex((r) => r.id === request.params.id);
      if (index === -1) {
        return reply.status(404).send({ error: "<Resource> not found", code: "NOT_FOUND" });
      }
      <resources>.splice(index, 1);
      return reply.status(204).send(null);
    },
  });
};
```

## 7. After Creating All Files

1. Initialize a git repository with `git init`
2. Create the `.nvmrc` file and run `nvm use` to activate the correct Node.js version
3. Tell the user to run: `pnpm install`
4. Start the dev server: `pnpm dev`
5. API docs available at: `http://localhost:3333/docs`

## Key Rules

- **ALWAYS initialize a git repository** with `git init` and create a `.gitignore` that ignores `node_modules`, `dist`, `*.db`, and `.env`
- **ALWAYS create a `.nvmrc` file** with the Node.js version (e.g., `24`) and run `nvm use` before installing dependencies
- **ALWAYS include `pino-pretty`** as a dev dependency and configure it as a Fastify logger transport in the Fastify constructor (not piped in the dev script)
- **ALWAYS use pnpm** as the package manager and **Node.js 24** as the runtime. Never use npm or yarn.
- **ALWAYS use Zod v4** (`"zod": "4.x"`) - never Zod v3. Import as `import z from "zod"`.
- **ALWAYS use context7 MCP tools** (`resolve-library-id` then `query-docs`) to check the latest docs for Fastify, Zod, fastify-type-provider-zod, @fastify/swagger, and @scalar/fastify-api-reference before generating code. This ensures correct, up-to-date API usage.
- **ALL logic goes inside route handlers** - no separate service files, use-case classes, or repositories
- **All Zod schemas in one file** at `src/schemas/index.ts`
- **One route file per resource** in `src/routes/`
- **Always use `app.withTypeProvider<ZodTypeProvider>().route()`** for type-safe routes
- **Always define `schema.tags`** for proper Swagger grouping
- **Always define `schema.response`** for documented API responses
- **Use `z.object()` for all schemas** - never raw types
- **Use `.js` extensions** in all TypeScript imports (ESM requirement)
