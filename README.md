<p align="center">
  <img src="repogithub.png" alt="Alibaba Cloud Coding Plan Banner" width="100%">
</p>

# Alibaba Cloud Coding Plan - Windows Configuration

Configura Claude Code en Windows para utilizar los modelos de Alibaba Cloud Model Studio Coding Plan mediante inyeccion de variables de entorno.

## Modelos Disponibles

### Recomendados (con Vision)
- `qwen3.5-plus` - Modelo general con capacidades visuales
- `kimi-k2.5` - Excelente para coding y analisis visual

### Modelos Adicionales
- `qwen3-max-2026-01-23` - Maximo rendimiento Qwen
- `qwen3-coder-next` - Especializado en codigo
- `qwen3-coder-plus` - Coding optimizado
- `glm-5` - Modelo general GLM
- `glm-4.7` - Version anterior GLM
- `MiniMax-M2.5` - Rapido y eficiente

## Instalacion

```powershell
# 1. Copia el template a tu directorio bin
Copy-Item resources/claude-alibaba.bat.template $env:USERPROFILE\bin\alibaba.bat

# 2. Edita el archivo y reemplaza {{API_KEY}} con tu API Key
notepad $env:USERPROFILE\bin\alibaba.bat

# 3. Ejecuta
alibaba
```

## Variables de Entorno

| Variable | Valor |
|----------|-------|
| `ANTHROPIC_BASE_URL` | `https://coding-intl.dashscope.aliyuncs.com/apps/anthropic` |
| `ANTHROPIC_AUTH_TOKEN` | Tu API Key (formato `sk-sp-xxxxx`) |

## Obtener API Key

Suscribete a Alibaba Cloud Coding Plan con beneficio de referido:

| Plan | Precio | Requests/mes | Link |
| :--- | :--- | :--- | :--- |
| **Lite** | $3 | 18,000 | [Suscribirse](https://www.alibabacloud.com/campaign/benefits?referral_code=A92LUF) |
| **Pro** | $15 | 90,000 | [Suscribirse](https://www.alibabacloud.com/campaign/benefits?referral_code=A92LUF) |

## Licencia

MIT License
