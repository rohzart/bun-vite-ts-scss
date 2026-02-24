# bun + vite + ts + scss Starter Template

## Install Bun

ref: https://bun.com/docs/installation#installation

## How this template was created

### Scaffold project

```bash
bun create vite
```

ref: https://vite.dev/guide/#scaffolding-your-first-vite-project

### Add SCSS support

```bash
bun add -D sass-embedded
```

### Modify Vite config 

This is to ensure Vite uses the actual file system paths.
Check [vite.config.ts](vite.config.ts).