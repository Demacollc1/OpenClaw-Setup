# 17 · Mensajes programados a la fuerza de ventas (Telegram)

> Nueva función (2026-12-08). Enviar mensajes **semanales** a la fuerza de ventas por Telegram, a un **grupo** y en **privado** a cada vendedor. El contenido lo redacta **Claude** (cron) con **respaldo Ollama**.

## Decisiones del usuario
- **Destino:** ambos — grupo de Telegram + DMs individuales.
- **Contenido:** lo redacta Claude (cron). Respaldo: Ollama (qwen3:8b) si Claude no corre.
- **Frecuencia:** semanal.
- **Bot:** nuevo bot dedicado (separa ventas de las alertas de casos; evita conflictos de webhook).

## Arquitectura
- **Entrega = n8n.** Dos workflows:
  1. `Ventas-Capturar-destinatarios.json` — el bot captura solo los `chat_id` (el usuario NO maneja números): cada vendedor le escribe una vez al bot, o se agrega el bot al grupo, y queda en la tabla `ventas_destinatarios`.
  2. `Ventas-Envio-semanal.json` — recibe el texto por **webhook** (lo manda Claude) o lo genera con **Ollama**; lee la tabla y envía a todos (grupo + vendedores).
- **Contenido = Claude (cron).** Un trigger semanal de Claude redacta el mensaje y hace POST al webhook de n8n. (Se configura al final, cuando el webhook ya está arriba y se prueba la conectividad.)

## Tabla n8n a crear: `ventas_destinatarios`
Columnas (todas tipo string):
- `chat_id` — id de Telegram (lo llena el bot).
- `tipo` — `grupo` | `vendedor`.
- `nombre` — nombre del vendedor o título del grupo.
- `activo` — `si` | `no` (para dar de baja sin borrar).

> Tras crearla, reemplazar `REEMPLAZAR_TABLA_DESTINATARIOS` en ambos workflows por el ID de la tabla (o re-seleccionarla en el nodo Data Table al importar).

## Pasos de instalación
1. **Crear el bot** en @BotFather (`/newbot`) → nombre ej. "Demaco Ventas", usuario ej. `@DemacoVentasBot`. Guardar el **token**.
   - En @BotFather: `/setprivacy` → **Disable** (para que el bot vea los mensajes del grupo y pueda capturar el `chat_id` del grupo).
2. **Credencial n8n** "Telegram - Bot Ventas" con ese token. (El token NO se guarda en el repo ni en el código; va solo en la credencial.)
3. **Crear la tabla** `ventas_destinatarios` (arriba) y copiar su ID.
4. **Importar** los 2 workflows. En cada nodo Telegram/Data Table, seleccionar la credencial y la tabla (reemplazan los `REEMPLAZAR_*`).
5. **Activar** `Ventas-Capturar-destinatarios` (ON). Probar: que cada vendedor le escriba "hola" al bot; agregar el bot al grupo de ventas y que alguien escriba algo. Verificar que la tabla se llena.
6. **Envío semanal**: en `Ventas-Envio-semanal`, ajustar día/hora del `scheduleTrigger` (default lunes 7:30) y el `SECRETO` del nodo "Preparar mensaje". Activar (ON). Probar con "Execute Workflow" (usará Ollama si no hay texto).
7. **Cron de Claude** (último paso): se arma un trigger semanal de Claude que hace POST a `https://n8n.demaco.ec/webhook/ventas-semanal` con `{ "texto": "...", "secret": "<SECRETO>" }`. Requiere que la sesión de Claude tenga salida a `n8n.demaco.ec`. Se valida al configurarlo.

## Notas / gotchas
- **Telegram no deja escribir primero a un usuario**: por eso cada vendedor debe iniciar el chat con el bot (o estar en el grupo). Por eso la captura es necesaria.
- **SSL de n8n.demaco.ec** debe estar vigente (Telegram es estricto con el webhook). Ya se renovó antes; si vuelve a vencer, los bots de Telegram se caen.
- El nodo Telegram nativo **envía un mensaje por cada item de entrada** → "Fan out" produce un item por destinatario y el mismo nodo los manda a todos.
- Respaldo Ollama: si Claude no corre esa semana, el `scheduleTrigger` genera un mensaje con qwen3:8b igual.

## Estado
- Workflows entregados (en el repo: `memory/projects/centinela/workflows/`). Falta: crear bot + tabla, importar/activar en n8n, y armar el cron de Claude.
