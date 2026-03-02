---
name: alibaba
description: Configura y lanza Claude Code utilizando los modelos de Alibaba Cloud Coding Plan (qwen3.5-plus, kimi-k2.5, MiniMax-M2.5) mediante inyeccion de variables de entorno.
---

# Alibaba Cloud Coding Plan Configuration Skill

Esta skill permite configurar la herramienta oficial `claude-code` de Anthropic para que utilice los modelos de Alibaba Cloud Model Studio Coding Plan mediante redireccion de API.

## Requisitos Previos

- **Node.js**: Version 18 o superior.
- **Claude Code**: Instalado globalmente (`npm install -g @anthropic-ai/claude-code`).
- **Alibaba Cloud Account**: Suscripcion activa a Coding Plan (Lite o Pro).
- **API Key**: Clave exclusiva de Coding Plan (formato `sk-sp-xxxxx`).

## Configuracion de Modelos

Esta configuracion mapea los roles predeterminados de Claude a los siguientes modelos de Alibaba Cloud:

| Rol de Claude | Modelo Alibaba | Vision | Proposito |
| :--- | :--- | :--- | :--- |
| **Opus** (Reasoning) | `qwen3.5-plus` | Si | Tareas complejas de razonamiento y analisis de imagenes. |
| **Sonnet** (Coding) | `kimi-k2.5` | Si | Programacion, edicion de codigo y tareas visuales. |
| **Haiku** (Fast) | `MiniMax-M2.5` | No* | Tareas rapidas y respuestas agiles. |

> *MiniMax-M2.5 requiere skill adicional para procesamiento de imagenes.

## Modelos Disponibles en Coding Plan

### Modelos Recomendados (con Vision)
- `qwen3.5-plus` - Modelo general con capacidades visuales
- `kimi-k2.5` - Excelente para coding y analisis visual

### Modelos Adicionales
- `qwen3-max-2026-01-23` - Maximo rendimiento Qwen
- `qwen3-coder-next` - Especializado en codigo
- `qwen3-coder-plus` - Coding optimizado
- `glm-5` - Modelo general GLM
- `glm-4.7` - Version anterior GLM
- `MiniMax-M2.5` - Rapido y eficiente

## Variables de Entorno Clave

- `ANTHROPIC_BASE_URL`: `https://coding-intl.dashscope.aliyuncs.com/apps/anthropic`
- `ANTHROPIC_AUTH_TOKEN`: Tu API Key de Coding Plan (formato `sk-sp-xxxxx`).
- `ANTHROPIC_MODEL`: Modelo por defecto (ej: `qwen3.5-plus`)
- `ANTHROPIC_DEFAULT_OPUS_MODEL`: `qwen3.5-plus`
- `ANTHROPIC_DEFAULT_SONNET_MODEL`: `kimi-k2.5`
- `ANTHROPIC_DEFAULT_HAIKU_MODEL`: `MiniMax-M2.5`

## Cuotas del Plan

| Plan | Precio | Requests/5h | Requests/semana | Requests/mes |
| :--- | :--- | :--- | :--- | :--- |
| **Lite** | $3 (primer mes) | 1,200 | 9,000 | 18,000 |
| **Pro** | $15 (primer mes) | 6,000 | 45,000 | 90,000 |

## Uso de Recursos

La skill incluye una plantilla de script en `resources/claude-alibaba.bat.template` que puede ser desplegada automaticamente en el directorio del usuario.

### Pasos de Configuracion:
1. Obtener API Key desde [Alibaba Cloud Coding Plan Console](https://bailian.console.aliyun.com/).
2. Copiar `claude-alibaba.bat.template` a un directorio en tu PATH.
3. Reemplazar `{{API_KEY}}` con tu API Key de Coding Plan.
4. Ejecutar el script para iniciar la interfaz de Claude Code.

## Cambio de Modelos

Durante una sesion, puedes cambiar modelos con:
```
/model qwen3-coder-next
/model kimi-k2.5
/model MiniMax-M2.5
```

## Extension de Capacidades

### Web Search (Firecrawl MCP)
```bash
claude mcp add firecrawl -e FIRECRAWL_API_KEY=YOUR_KEY -- npx -y firecrawl-mcp
```

### Skill de Vision para Modelos Sin Vision
Para modelos como MiniMax-M2.5, crear skill en `.claude/skills/image-analyzer/SKILL.md`:
```markdown
---
name: image-analyzer
description: Analiza imagenes usando qwen3.5-plus
model: qwen3.5-plus
---
qwen3.5-plus tiene capacidades visuales. Usa este modelo para entender imagenes.
```

> [!IMPORTANT]
> Esta configuracion redirige todo el trafico de la CLI de Claude Code a los servidores de Alibaba Cloud. Asegurate de que tu suscripcion a Coding Plan este activa y con cuota disponible.
>
> **Uso permitido**: Solo para herramientas de coding interactivas (Claude Code, OpenClaw, etc.).
> **Uso prohibido**: Scripts automatizados, backends de aplicaciones, llamadas batch via API.

## Referencias

- [Coding Plan Overview](https://www.alibabacloud.com/help/en/model-studio/coding-plan)
- [Getting Started](https://www.alibabacloud.com/help/en/model-studio/coding-plan-quickstart)
- [Claude Code Setup](https://www.alibabacloud.com/help/en/model-studio/claude-code-coding-plan)
