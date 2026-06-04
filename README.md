# claude-tools

Marketplace de plugins de [Claude Code](https://claude.com/claude-code) con comandos y
skills compartidos. Fuente **única** y centralizada: se edita aquí una vez y todos los
repos que lo referencian lo reciben.

## Contenido

### Plugin `claude-tools`

| Tipo | Nombre | Qué hace |
|------|--------|----------|
| Comando | `/update-deps` | Actualiza dependencias y mitiga vulnerabilidades de `npm audit` de forma segura (filtro de estabilidad de 14 días, manejo de la lib privada `elementals`, validación vía docker). |

## Cómo usarlo en un proyecto

En el `.claude/settings.json` del proyecto, agrega el marketplace y habilita el plugin:

```jsonc
{
  "extraKnownMarketplaces": {
    "claude-tools": {
      "source": { "source": "github", "repo": "duvanncaballero/claude-tools" }
    }
  },
  "enabledPlugins": ["claude-tools@claude-tools"]
}
```

Al abrir Claude Code en el proyecto, te pedirá confiar e instalar el plugin desde este
repo. Después tendrás `/update-deps` disponible.

## Estructura

```
claude-tools/
├── .claude-plugin/
│   └── marketplace.json          # declara el/los plugin(s) de este marketplace
└── plugins/
    └── claude-tools/
        ├── .claude-plugin/
        │   └── plugin.json        # metadata del plugin
        └── commands/
            └── update-deps.md     # el comando real (fuente única)
```

## Agregar un comando o skill nuevo

- **Comando**: crea `plugins/claude-tools/commands/<nombre>.md`.
- **Skill**: crea `plugins/claude-tools/skills/<nombre>/SKILL.md`.

Sube los cambios; los proyectos los reciben al actualizar el plugin.
