# AGENTS.md — 04-ticket-app

Servidor WebSocket de cola de tickets (kiosko, escritorios, pantalla).

## Stack

- Bun
- TypeScript
- Zod 4.2.1

## Comandos

Gestor de paquetes: `bun`.

| Comando | Ejecuta |
|---|---|
| `bun run start` | `bun src/index.ts` |
| `bun run dev` | `bun --hot src/index.ts` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/server.ts` | `Bun.serve` + upgrade |
| `src/handlers/` | Despacho de mensajes |
| `src/schemas/` | Validación Zod |
| `src/services/ · src/store/` | Cola de tickets en memoria |
| `src/utils/` | Formato de ids |

## Arquitectura

- Flujo: mensaje → Zod → handler → `TicketQueueService` → store → broadcast del estado.

## Convenciones

- Mensaje nuevo: `types/` + `schemas/` + `handlers/`.

## Precauciones

- Estado en memoria.
- Clientes esperan puerto 3200.
- Variables de entorno: `PORT`, `DEFAULT_CHANNEL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
