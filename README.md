# bulsutools/devcontainer

Devcontainer for web apps — Node/TS frontends, frameworks (React/Next, Astro, Svelte, Vue), Tailwind, browser extensions, and e2e testing with Playwright.

## Usage

### Recommended

```bash
git submodule add https://github.com/bulsutools/devcontainer .devcontainer
```

### Minimal

```bash
mkdir -p .devcontainer && cd .devcontainer
curl -O https://raw.githubusercontent.com/bulsutools/devcontainer/main/devcontainer.json
curl -O https://raw.githubusercontent.com/bulsutools/devcontainer/main/postCreateCommand
curl -O https://raw.githubusercontent.com/bulsutools/devcontainer/main/postStartCommand
chmod +x postCreateCommand postStartCommand
```

Then create a codespace / reopen in a devcontainer — deps install automatically (`pnpm`, `bun`, or `npm`, whichever exists), plus Chromium for Playwright projects. Changes require a rebuild.
