# Spin official registry

Official template registry for [spin](https://spincli.pages.dev). Add it with:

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
