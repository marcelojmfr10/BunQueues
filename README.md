## WebSocket Server - Tickets App

### Ejecutar en dev

1. Clonar proyecto
2. Ejecutar `bun install`
3. Crear `.env` basado en `.env.template`
4. Ejecutar `bun run dev`

### Probar en el navegador

1. Abrir el archivo `http://localhost:3200` en el navegador
2. En la consola crear el mensaje así:

```javascript
const message = {
  type: "ALGUN_TIPO_DE_MENSAJE",
  payload: {
    id: "un-identificador-de-un-item",
  },
};
```

3. Usar el objeto `socket` para enviar el mensaje

```javascript
socket.send(JSON.stringify(message));
```

4. Ver el resultado en la consola del navegador

## Documentación

A continuación se enumeran los **tipos de mensajes** (`MessageType`) que el servidor WebSocket acepta, junto con el payload esperado para cada uno:

Ejemplo de mensaje:

```javascript
const message = {
  type: "ALGUN_TIPO_DE_MENSAJE",
  payload: {
    id: "un-identificador-de-un-item",
  },
};
```

<!-- docs:arquitectura -->

---

# Arquitectura del proyecto

## Stack

- Bun
- TypeScript
- Zod 4.2.1

## Arquitectura

- Flujo: mensaje → Zod → handler → `TicketQueueService` → store → broadcast del estado.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/server.ts` | `Bun.serve` + upgrade |
| `src/handlers/` | Despacho de mensajes |
| `src/schemas/` | Validación Zod |
| `src/services/ · src/store/` | Cola de tickets en memoria |
| `src/utils/` | Formato de ids |

## Puesta en marcha

```bash
bun install
cp .env.template .env   # completar valores
bun run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`
- `DEFAULT_CHANNEL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `bun run start` | `bun src/index.ts` |
| `bun run dev` | `bun --hot src/index.ts` |

## Notas

- Estado en memoria.
- Clientes esperan puerto 3200.
