# CLAUDE.md · ollin-link

Este repositorio es **dueño de la especificación 0004 (ollin-link)** y de su implementación de referencia en Rust.

## Alcance de este repositorio

- **Sí:** la especificación del protocolo; crates de Rust para mensajes (CBOR con serde), entramado (WebSocket y COBS/USB), cliente y servidor; pruebas de conformidad.
- **No:** la lógica del PLC ni del IDE. El servidor expone traits que implementa quien lo aloje (firmware, vPLC, simulador).

## Restricciones de diseño

- El núcleo de mensajes y el entramado deben compilar en `no_std` + `alloc` (se usan en el firmware del ESP32-S3).
- El cliente debe compilar a `wasm32` (Ollin Studio en el navegador).
- Cualquier cambio en mensajes se refleja primero en `docs/specs/0004-ollin-link.md`, y si rompe compatibilidad se sube la versión del protocolo y se actualiza `ollin/docs/compatibility.md`.

## Especificaciones relacionadas

- [0003 ABI](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0003-runtime-abi.md): define forzado, instantáneas por ciclo y metadatos que este protocolo expone.

## Ecosistema Ollin

Ollin es una plataforma abierta para programar PLCs: IDE, runtime, simulador, vPLC, HMI y hardware modular. Está repartida en varios repositorios:

| Repositorio | Contenido |
|---|---|
| [`ollin`](https://github.com/alexrdrzn/ollin) | **Fuente de verdad**: visión, roadmap, decisiones, matriz de compatibilidad y especificaciones compartidas |
| [`ollin-studio`](https://github.com/alexrdrzn/ollin-studio) | IDE (Tauri, escritorio y web): editores PLC (LD, FBD, SFC, ST), HMI, variadores y servos; compilador; simulador; MCP |
| [`ollin-link`](https://github.com/alexrdrzn/ollin-link) | Protocolo entre clientes (Studio, HMI, MCP) y dispositivos (PLC, vPLC, simulador): especificación y librería |
| [`ollin-runtime`](https://github.com/alexrdrzn/ollin-runtime) | Motor de ejecución WASM, ciclo de scan, forzado y watchdog; sin hardware. Incluye el vPLC |
| [`ollin-plc`](https://github.com/alexrdrzn/ollin-plc) | Firmware del PLC (ESP32-S3), OllinBus del lado CPU, hardware y descriptores de las CPUs Oubliq |
| [`ollin-module-sdk`](https://github.com/alexrdrzn/ollin-module-sdk) | SDK de módulos de expansión, OllinBus del lado módulo, firmwares de ejemplo, herramienta de conformidad |

## Reglas para trabajar en el ecosistema

1. **`ollin` es la fuente de verdad.** Antes de implementar algo que toque un contrato entre repositorios (formato de proyecto, descriptores, ABI, ollin-link, OllinBus), lee la especificación vigente en [`ollin/docs/specs`](https://github.com/alexrdrzn/ollin/tree/main/docs/specs). Si la sesión no tiene `ollin` conectado y hace falta, conéctalo en modo solo lectura en vez de suponer.
2. **Primero la especificación, después el código.** Si un cambio altera un contrato, primero se actualiza la especificación (en `ollin` o en el repositorio dueño de esa especificación) y se registra la decisión en `ollin/docs/decisions.md`.
3. **No duplicar documentación entre repositorios.** Se enlaza a la especificación; no se copia.
4. **Idioma:** documentación y especificaciones en español; código, identificadores, nombres de crates y mensajes de commit en inglés.
5. **Licencia:** MIT/Apache-2.0. No agregar dependencias GPL o AGPL.
6. **Ramas:** el trabajo va en ramas y se integra a `main` por pull request.
