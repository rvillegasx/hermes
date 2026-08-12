# Registro de Incidentes y Ajustes de Respaldo (Fallback) — Hermes Agent

**Última Actualización:** 12 de agosto de 2026  
**Servidor Afectado:** `zeus` (Ubuntu Linux)  
**Ubicación de Configuración:** `/home/rvillegas/.hermes/`  
**Autor:** Antigravity AI  

---

## 1. Contexto del Incidente (11 de agosto de 2026)

A las **11:04 AM CST**, el cronjob programado `iptv-vencimientos-manana` (ID: `5251d63fd04f`) reportó un estado de error en las alertas del sistema.

### Diagnóstico Técnico:
- **Error:** `RuntimeError: HTTP 503: Error from provider (Console Go): Upstream request failed: Endpoint is unavailable.`
- **Proveedor:** `opencode-go` (`Console Go`)
- **Modelo:** `kimi-k2.6` (`https://opencode.ai/zen/go/v1`)
- **Causa Raíz:** Caída o sobrecarga temporal en la infraestructura del proveedor `Console Go` durante los 3 reintentos del agente (timeouts de 180s y respuestas HTTP 503). No existía un modelo de respaldo configurado en la cadena de fallbacks (`fallback_providers: []`), lo que provocó el fallo completo de la tarea programada.

---

## 2. Acciones de Resolución Inmediata

1. **Conexión SSH:** Diagnóstico remoto al servidor `zeus`.
2. **Verificación de Servicio Upstream:** Comprobación del endpoint de `Console Go` mediante curl, confirmando la recuperación del servicio (HTTP 200 OK).
3. **Reejecución Manual:** Disparo manual del trabajo programado usando Hermes CLI:
   ```bash
   hermes cron run 5251d63fd04f
   ```
   * **Resultado:** Ejecución completada exitosamente (`last_status: ok`) y reporte de vencimientos entregado por WhatsApp.

---

## 3. Ajustes de Infraestructura e Implementación de Fallback Inicial (11 de agosto de 2026)

Para prevenir que futuras indisponibilidades de `Console Go` detengan los cronjobs de Hermes, se configuró una cadena de proveedores de respaldo (**Fallback Providers**).

### A. Adición de Credencial de Respaldo
Se registró la clave de la API de **Google AI Studio** en las variables de entorno del agente en `zeus`:
* **Archivo:** `/home/rvillegas/.hermes/.env`
* **Variable:** `GEMINI_API_KEY`
* **Verificación:** Prueba de solicitud a `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` resultando en **HTTP 200 OK**.

---

## 4. Actualización a Arquitectura de 3 Niveles con DeepSeek V4 Pro (12 de agosto de 2026)

Para mejorar la calidad de razonamiento y capacidad técnica del agente manteniendo alta disponibilidad, se promovió **DeepSeek V4 Pro** como modelo principal y se estructuró una cadena de respaldo multinivel.

### A. Configuración Final en `/home/rvillegas/.hermes/config.yaml`

```yaml
model:
  default: deepseek-v4-pro
  provider: opencode-go
  base_url: https://opencode.ai/zen/go/v1
  api_mode: chat_completions

fallback_providers:
  - provider: opencode-go
    model: kimi-k2.6
    base_url: https://opencode.ai/zen/go/v1
    api_mode: chat_completions
  - provider: gemini
    model: gemini-2.5-flash
    key_env: GEMINI_API_KEY
```

### B. Cadena Activa Actual (3 Niveles)

Verificada en `zeus` mediante `/home/rvillegas/.local/bin/hermes fallback list`:

```text
  Primary:   deepseek-v4-pro  (via opencode-go)

  Fallback chain (2 entries):
    1. kimi-k2.6         (via opencode-go)  [https://opencode.ai/zen/go/v1]
    2. gemini-2.5-flash  (via gemini)
```

| Nivel | Rol | Modelo | Proveedor / Infraestructura |
| :--- | :--- | :--- | :--- |
| **0** | **Principal (Primary)** | `deepseek-v4-pro` | `opencode-go` (`https://opencode.ai/zen/go/v1`) |
| **1** | **Respaldo 1 (Fallback 1)** | `kimi-k2.6` | `opencode-go` (`https://opencode.ai/zen/go/v1`) |
| **2** | **Respaldo 2 (Fallback 2)** | `gemini-2.5-flash` | `gemini` (Google AI Studio) |

### C. Reinicio y Validación
Se reinició el servicio daemon de Hermes Gateway y se probó la ejecución:
```bash
hermes gateway restart
```
* **Estado:** Daemon activo (`PID 1749342`), respuestas rápidas y funcionales.

---

## 5. Comandos de Referencia

Para consultar o modificar esta configuración en el futuro desde el servidor `zeus`:

| Acción | Comando |
| :--- | :--- |
| **Ver cadena de fallback activa** | `hermes fallback list` |
| **Agregar nuevo proveedor de respaldo** | `hermes fallback add` |
| **Remover un respaldo** | `hermes fallback remove` |
| **Consultar estado de cronjobs** | `hermes cron list` |
| **Reiniciar gateway** | `hermes gateway restart` |
| **Ver estado del daemon gateway** | `hermes gateway status` |

---

*Documento actualizado el 12 de agosto de 2026 tras la configuración de DeepSeek V4 Pro y la cadena de respaldo de 3 niveles.*

