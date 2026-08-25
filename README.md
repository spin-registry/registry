# Spin official registry

This is the official templates registry for [spin](https://spincli.pages.dev).

> [!NOTE]
> it is bootstrapped in spin

but if its not there? just add it with:

```sh
spin registry add official https://github.com/spin-templates/registry
```

Then scaffold any template:

```sh
spin new my-app official/<template-name>
```

## Templates

| ID          | Name                  | Language | Type | Description                                                                                                |
| ----------- | --------------------- | -------- | ---- | ---------------------------------------------------------------------------------------------------------- |
| `charm-tui` | Charm TUI Application | go       | tui  | Minimal Charm v2 TUI starter (Bubble Tea runtime) with optional Bubbles, Lip Gloss, Glamour, and CharmTone |
| `vite-lit`  | Vite lit              | JS/TS    | web  | Template for Vite + Lit projects with HMR and TypeScript support                                           |

LICENSE [MIT](./LICENSE)
