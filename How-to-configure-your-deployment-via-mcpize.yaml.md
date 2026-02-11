# mcpize.yaml — Your Server's Config File

Hey! So `mcpize.yaml` is basically the config file that tells MCPize how to build and run your MCP server. Think of it like a package.json but for deployments.

## TL;DR — Just Show Me the Code

Here's the minimum you need for a TypeScript server:

```yaml
version: 1
runtime: typescript
entry: src/index.ts
build:
  install: npm ci
  command: npm run build
startCommand:
  type: http
  command: node dist/index.js
```

Drop this in your repo root and you're good to go.

## Where Does It Go?

Just put `mcpize.yaml` in your project root. If you're in a monorepo, no worries — set `baseDir` in the Dashboard to point to your server's folder.

## Do I Even Need One?

Honestly? Not always. MCPize is pretty smart about detecting your setup:

1. **mcpize.yaml** — If you have one, we use it (duh)
2. **smithery.yaml** — We'll auto-convert it for you
3. **package.json + tsconfig.json** — Cool, it's TypeScript
4. **pyproject.toml / requirements.txt** — Python it is
5. **composer.json** — PHP gang
6. **Dockerfile** — Container mode activated

If we can't figure it out, we'll just generate one from your project files.

---

## The Fields (What Goes Where)

### The Basics

| Field | What It Does |
|-------|--------------|
| `version` | Just put `1`. That's it. |
| `name` | Your server's name (we'll grab it from package.json if you don't set it) |
| `description` | Short blurb about what your server does |
| `runtime` | Pick one: `typescript`, `python`, `php`, or `container` |
| `entry` | Your main file, like `src/index.ts` |

### Build Stuff

This is how we build your code before running it:

```yaml
build:
  install: npm ci          # Install your deps
  command: npm run build   # Compile/bundle/whatever
  dockerfile: Dockerfile   # Only for container runtime
```

### Start Command

Tell us how to actually run your server:

```yaml
startCommand:
  type: http              # http, sse, or stdio
  command: node dist/index.js
  args: ["--port", "8080"]  # optional extra args
```

**Transport types:**
- `http` — Standard HTTP server (most common)
- `sse` — Server-Sent Events
- `stdio` — Talks over stdin/stdout (we'll bridge it for you)

### Bridge Mode (For STDIO Servers)

Got a STDIO-only server? We got you. Just add:

```yaml
bridge:
  mode: stdio
startCommand:
  type: stdio
  command: node dist/index.js
```

We'll wrap it with `mcp-proxy` so it works over HTTP. Magic.

---

## Secrets vs Credentials — What's the Difference?

This confused me at first too. Here's the deal:

### Secrets = Your Stuff

Secrets are API keys that YOU (the publisher) provide. Think: your OpenAI key, your database URL, infrastructure stuff.

```yaml
secrets:
  - name: OPENAI_API_KEY
    required: true
    description: OpenAI API key for completions
  - name: DATABASE_URL
    required: true
    description: Postgres connection string
```

You set these in the Dashboard when you deploy. They're encrypted and nobody else can see them.

### Credentials = User's Stuff (BYOK)

Credentials are API keys that each subscriber brings themselves. Like if your server connects to GitHub and users need to use their own GitHub token:

```yaml
credentials:
  - name: GITHUB_TOKEN
    required: true
    description: Your GitHub personal access token
    docs_url: https://github.com/settings/tokens
    mapping:
      env: GITHUB_TOKEN
      header: X-GitHub-Token
credentials_mode: per_user
```

The `mapping` tells us how to pass the credential to your server:
- `env` — Set it as an environment variable
- `header` — Pass it as an HTTP header
- `arg` — Add it as a CLI argument

---

## Copy-Paste Examples

### TypeScript HTTP Server

The classic:

```yaml
version: 1
runtime: typescript
entry: src/index.ts
build:
  install: npm ci
  command: npm run build
startCommand:
  type: http
  command: node dist/index.js
secrets:
  - name: OPENAI_API_KEY
    required: true
```

### TypeScript STDIO (Auto-Bridged)

For servers that speak stdin/stdout:

```yaml
version: 1
runtime: typescript
entry: src/index.ts
build:
  install: npm ci
  command: npm run build
bridge:
  mode: stdio
startCommand:
  type: stdio
  command: node dist/index.js
```

### Python Server

```yaml
version: 1
runtime: python
entry: src/server.py
build:
  install: pip install -r requirements.txt
startCommand:
  type: http
  command: python src/server.py
```

### Python with pyproject.toml

If you're fancy and use modules:

```yaml
version: 1
runtime: python
pythonModulePath: mymodule.server
build:
  install: pip install .
startCommand:
  type: stdio
  command: python -m mymodule.server
```

### Container (Bring Your Own Dockerfile)

Full control mode:

```yaml
version: 1
runtime: container
build:
  dockerfile: Dockerfile
startCommand:
  type: http
```

### Server with BYOK Credentials

When users bring their own API keys:

```yaml
version: 1
runtime: typescript
entry: src/index.ts
build:
  install: npm ci
  command: npm run build
startCommand:
  type: http
  command: node dist/index.js
credentials:
  - name: GITHUB_TOKEN
    required: true
    description: Your GitHub personal access token
    docs_url: https://github.com/settings/tokens
    mapping:
      env: GITHUB_TOKEN
      header: X-GitHub-Token
credentials_mode: per_user
```

---

## Wait, Where's Pricing?

Not here! Pricing lives in the Dashboard, not the yaml file. Head to your server settings to:
- Set up pricing tiers
- Define plan limits
- Connect Stripe for payouts

---

## Coming from Smithery?

We auto-convert `smithery.yaml` for you. Here's how fields map:

| Smithery | MCPize |
|----------|--------|
| `module` | `entry` |
| `build.build` | `build.command` |
| `runtime` | `runtime` |
| `configSchema` | `configSchema` |

Just deploy and it'll work.

---

## Common Errors

| What Happened | How to Fix |
|---------------|------------|
| Missing `runtime` | Add `runtime: typescript` (or python/php/container) |
| Invalid `startCommand.type` | Use `http`, `sse`, or `stdio` — that's it |
| Custom Dockerfile + STDIO | Nope, custom Dockerfiles need HTTP transport |

---

## IDE Autocomplete

Want nice autocomplete in VS Code? Add this to `.vscode/settings.json`:

```json
{
  "yaml.schemas": {
    "https://mcpize.com/schemas/mcpize.schema.json": "mcpize.yaml"
  }
}
```

Now you'll get suggestions as you type. Nice.

---

## Quick Reference

| Aspect | Secrets | Credentials |
|--------|---------|-------------|
| Who provides | You (publisher) | Each subscriber |
| When | At deploy time | At subscription time |
| Use case | Your infra (DB, APIs) | User's own API keys |
| Storage | Encrypted in MCPize | Per-user encrypted |

---

That's it! If something's not working, check the [CLI docs](https://github.com/mcpize/cli) or hit us up.
