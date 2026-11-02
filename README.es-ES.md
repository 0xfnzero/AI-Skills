<div align="center">
    <h1>solana-bot-dev-skills</h1>
    <h3><em>Habilidades de agente para el desarrollo de bots de Solana</em></h3>
</div>

<p align="center">
    <strong>Habilidades listas para la comunidad para Codex, Claude Code, Cursor y otros agentes de codificación al construir bots con <a href="https://github.com/0xfnzero/sol-trade-sdk">sol-trade-sdk</a>, <a href="https://github.com/0xfnzero/solana-streamer">solana-streamer</a>, <a href="https://github.com/0xfnzero/sol-parser-sdk">sol-parser-sdk</a> y <a href="https://github.com/0xfnzero/sol-safekey">sol-safekey</a>.</strong>
</p>

<p align="center">
    <a href="README.md">English</a> |
    <a href="README_CN.md">中文</a> |
    <a href="https://fnzero.dev/">Website</a> |
    <a href="https://t.me/fnzero_group">Telegram</a> |
    <a href="https://discord.gg/vuazbGkqQE">Discord</a>
</p>

---

## Qué proporciona este repositorio

Este repositorio almacena las habilidades en el directorio neutral de nivel superior `skills/`. Las habilidades son carpetas `SKILL.md` simples, por lo que pueden instalarse en diferentes herramientas de agentes en lugar de estar ligadas únicamente a Cursor.

| Área | Cobertura |
|------|----------|
| Herramientas de agente | Codex, Claude Code, Cursor y otras herramientas que lean carpetas `SKILL.md` |
| Stack de SDK | `solana-streamer`, `sol-parser-sdk`, `sol-trade-sdk`, `sol-safekey` y variantes de SDK multi-lenguaje |
| Flujos de bots | Sniping, copy trading, monitoreo de cuentas, integración de parsers, ejecución de trades, desbloqueo de billeteras y seguridad basada en simulaciones |
| Lenguajes | Rust, Node.js/TypeScript, Python y Go donde la familia de SDK de FnZero proporciona bindings |

## Por qué usar estas habilidades

Estas habilidades brindan a los agentes de codificación una guía basada en el repositorio para el stack de SDK de bots de Solana de FNZero, en lugar de depender de la memoria genérica del modelo. Ayudan a los agentes a:

- elegir el límite de SDK correcto para streaming, parsing, trading y seguridad de billeteras;
- evitar APIs obsoletas, versiones de paquetes no publicadas y suposiciones exclusivas de Rust al escribir código en Node.js/TypeScript, Python o Go;
- configurar flujos comunes de bots como sniping, copy trading, monitoreo de cuentas, simulación y desbloqueo seguro de billeteras con valores predeterminados más seguros;
- utilizar una fuente de habilidades compartida en Codex, Claude Code, Cursor y otras herramientas.

El instalador copia las mismas habilidades fuente a:

| Herramienta | Ruta de instalación predeterminada |
|------------|-----------------------------------|
| Cursor | `~/.cursor/skills/` |
| Codex | `~/.codex/skills/` |
| Claude Code | `~/.claude/skills/` |

Puedes anular estas rutas con `CURSOR_SKILLS_DIR`, `CODEX_SKILLS_DIR` o `CLAUDE_SKILLS_DIR`.

## Habilidades

| Habilidad | Propósito |
|-----------|-----------|
| `solana-bot-sdk-orchestrator` | Elige los límites del SDK y conecta las capas de stream, estrategia, ejecución, riesgo y billetera para bots de Solana. |
| `solana-streamer-bot` | Construye streams de eventos orientados a bots con `solana-streamer-sdk`: Yellowstone gRPC, ShredStream, callbacks, filtros, actualizaciones de cuentas y replay de RPC. |
| `sol-parser-sdk-bot` | Usa `sol-parser-sdk` directamente para parsing, filtros de eventos, suscripciones gRPC, suscripciones de cuentas, parsing de RPC, ShredStream y trabajo de contribución al parser. |
| `sol-trade-sdk-bot` | Construye y envía trades de DEX con `sol-trade-sdk`: parámetros de compra/venta, SWQoS/MEV, estrategia de gas fee, nonce, ALT, sniping y ejecución de copy trading. |
| `sol-safekey-bot` | Integra la gestión de billeteras cifradas y claves con `sol-safekey`: keystores, flujo de desbloqueo, manejo de contraseñas vía stdin y arranque seguro del bot. |

Las familias de SDK incluyen Rust más variantes multi-lenguaje donde estén disponibles:

- `sol-parser-sdk`: Rust, Node.js/TypeScript, Python, Go
- `sol-trade-sdk`: Rust, Node.js/TypeScript, Python, Go

Nombres de paquetes actuales y versiones de paquetes instalables directamente:

| SDK | Rust | Node.js/TypeScript | Python | Go |
|-----|------|--------------------|--------|----|
| parser | `sol-parser-sdk@0.5.15` | `sol-parser-sdk-nodejs@0.5.5` en npm | `sol-parser-sdk-python==0.5.6` | `github.com/0xfnzero/sol-parser-sdk-golang@v0.5.6` |
| trade | `sol-trade-sdk@4.0.21` | `sol-trade-sdk@0.1.2` en npm | `sol-trade-sdk==0.1.2` | `github.com/0xfnzero/sol-trade-sdk-golang@v0.1.2` |

El repositorio fuente de `sol-parser-sdk-nodejs` actualmente tiene metadatos de paquete más recientes (`0.5.8`) que npm (`0.5.5`). Las habilidades señalan esto para que los agentes no generen comandos de instalación de npm para versiones no publicadas.

Para código que no sea Rust, las habilidades instruyen a los agentes a inspeccionar el README/ejemplos del lenguaje objetivo antes de asumir nombres de API.

## Instalación

Clonar e instalar:

```bash
git clone https://github.com/0xfnzero/solana-bot-dev-skills.git
cd solana-bot-dev-skills
chmod +x scripts/install.sh
./scripts/install.sh
```

El script:

1. Copia todas las carpetas de `skills/` en los directorios de habilidades de nivel de usuario de Cursor, Codex y Claude Code.
2. Clona o actualiza los repositorios fuente de SDK en la raíz de este repositorio:
   - `sol-parser-sdk`
   - `sol-trade-sdk`
   - `solana-streamer`
   - `sol-safekey`
   - repositorios de SDK de parser/trade multi-lenguaje para Node.js, Python y Go

Instalar solo las habilidades sin clonar la fuente del SDK:

```bash
./scripts/install.sh --skills-only
```

## Uso

Pregunta a tu agente de codificación de forma natural:

- "Construye un sniper de PumpFun usando solana-streamer y sol-trade-sdk."
- "Usa sol-safekey para que el bot nunca almacene una clave privada en texto plano."
- "Escribe un bot de copy-trading que siga esta billetera y simule primero."
- "Usa sol-parser-sdk directamente para parsear una transacción por firma."
- "Portea esta estructura de bot de Rust a TypeScript usando la variante de SDK de Node.js."

Cuando una tarea abarque múltiples SDKs, la habilidad del orquestador debería activarse primero y luego ceder el turno a la habilidad especializada del SDK.

## Estructura de Directorios

```text
solana-bot-dev-skills/
├── README.md
├── README_CN.md
├── SKILLS_EXTENSION.md
├── scripts/
│   └── install.sh
├── skills/
│   ├── solana-bot-sdk-orchestrator/
│   │   └── SKILL.md
│   ├── solana-streamer-bot/
│   │   └── SKILL.md
│   ├── sol-parser-sdk-bot/
│   │   └── SKILL.md
│   ├── sol-trade-sdk-bot/
│   │   └── SKILL.md
│   └── sol-safekey-bot/
│       └── SKILL.md
├── sol-parser-sdk/      # clonado por install.sh a menos que use --skills-only
├── sol-trade-sdk/       # clonado por install.sh a menos que use --skills-only
├── solana-streamer/     # clonado por install.sh a menos que use --skills-only
├── sol-safekey/         # clonado por install.sh a menos que use --skills-only
└── sol-*-sdk-{nodejs,python,golang}/
```

## Notas

- `skills/` es la fuente canónica. Los directorios específicos de herramientas son destinos de instalación, no el formato de almacenamiento del repositorio.
- Las habilidades están diseñadas para el desarrollo de bots, no como asesoramiento financiero. Los bots generados deben configurarse por defecto para simulación o cantidades de prueba mínimas hasta que sean revisados.
- No comitas claves privadas, keystores, tokens de API o archivos `.env`.
