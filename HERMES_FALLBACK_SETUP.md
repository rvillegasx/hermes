# Registro de Incidentes y Ajustes de Respaldo (Fallback) — Hermes Agent

**Fecha:** 11 de agosto de 2026  
**Servidor Afectado:** `zeus` (Ubuntu Linux)  
**Ubicación de Configuración:** `/home/rvillegas/.hermes/`  
**Autor:** Antigravity AI  

---

## 1. Contexto del Incidente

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

## 3. Ajustes de Infraestructura e Implementación de Fallback

Para prevenir que futuras indisponibilidades de `Console Go` detengan los cronjobs de Hermes, se configuró una cadena de proveedores de respaldo (**Fallback Providers**).

### A. Adición de Credencial de Respaldo
Se registró la clave de la API de **Google AI Studio** en las variables de entorno del agente en `zeus`:
* **Archivo:** `/home/rvillegas/.hermes/.env`
* **Variable:** `GEMINI_API_KEY`
* **Verificación:** Prueba de solicitud a `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` resultando en **HTTP 200 OK**.

### B. Configuración de la Cadena de Fallback en Hermes
Se actualizó la configuración de Hermes en `/home/rvillegas/.hermes/config.yaml` agregando el bloque:

```yaml
fallback_providers:
  - provider: gemini
    model: gemini-2.5-flash
    key_env: GEMINI_API_KEY
```

### C. Cadena Activa Actual
Verificada mediante `hermes fallback list`:
* **Primary (Principal):** `kimi-k2.6` *(vía opencode-go)*
* **Fallback 1 (Respaldo):** `gemini-2.5-flash` *(vía gemini / Google AI Studio)*

### D. Reinicio de Gateway
Se reinició el proceso daemon de Hermes Gateway para aplicar los cambios de entorno y configuración:
```bash
hermes gateway restart
```

---

## 4. Comandos de Referencia

Para consultar o modificar esta configuración en el futuro desde el servidor `zeus`:

| Acción | Comando |
| :--- | :--- |
| **Ver cadena de fallback activa** | `hermes fallback list` |
| **Agregar nuevo proveedor de respaldo** | `hermes fallback add` |
| **Remover un respaldo** | `hermes fallback remove` |
| **Consultar estado de cronjobs** | `hermes cron list` |
| **Reiniciar gateway** | `hermes gateway restart` |

---

*Documento generado automáticamente tras la sesión de mantenimiento del 11 de agosto de 2026.*
