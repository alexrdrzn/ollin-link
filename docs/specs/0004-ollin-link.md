# 0004 · Protocolo ollin-link (v1)

- **Estado:** Borrador
- **Decisiones relacionadas:** [D09](https://github.com/alexrdrzn/ollin/blob/main/docs/decisions.md)
- **Especificaciones relacionadas:** [0003 ABI programa ↔ runtime](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0003-runtime-abi.md)

Protocolo entre **clientes** (Ollin Studio, HMI Runtime, MCP, CLI) y **dispositivos** (PLC físico, vPLC, simulador). El simulador lo implementa igual que un PLC real, así que para un cliente son indistinguibles.

## 1. Transportes

| Transporte | Detalle |
|---|---|
| **WebSocket** (Ethernet/WiFi) | Mensajes binarios; ruta `/ollin/v1`; puerto TCP por defecto **7417** *(provisional, verificar contra el registro IANA)*. Elegimos WebSocket para que el navegador pueda conectarse directamente |
| **USB** | CDC-ACM. Tramas **COBS** delimitadas por `0x00`, con CRC-32 al final de cada trama |

Los dos transportes llevan exactamente los mismos mensajes.

**WebSocket seguro (`wss`)** queda para después del MVP; ver §5.

## 2. Descubrimiento

- **mDNS / DNS-SD:** servicio `_ollin._tcp`. Registros TXT:
  `vendor`, `product` (id del descriptor), `serial`, `fw`, `name` (hostname de la estación), `state` (RUN, STOP, ERROR) y `proto` (versión del protocolo).
- **USB:** VID 0x303A (Espressif) mientras tanto. Más adelante, PID propio solicitado en `espressif/usb-pids` o VID propio.

## 3. Formato de mensaje

Cada mensaje es un mapa **CBOR**:

```
{ id: u32, t: "<tipo>", p: { ... } }
```

- **`id`:** lo asigna el cliente. La respuesta repite el mismo `id`. Los mensajes que el dispositivo envía por iniciativa propia usan `id: 0`.
- **Errores:** `{ id, t: "error", p: { code, message } }`.
- **Límite:** mensajes de 64 KiB como máximo. Las descargas van por fragmentos.

## 4. Sesión

```
cliente → hello      { proto: "1.0", client: "ollin-studio/0.1" }
disp.   → hello      { proto: "1.0", device: {id, serial, fw}, auth: "required"|"none", nonce }
cliente → auth       { user, proof }        # HMAC-SHA256(clave derivada de la contraseña, nonce)
disp.   → auth_ok    { role }
```

- **Clave:** el dispositivo guarda solo la clave derivada (PBKDF2), nunca la contraseña.
- **Roles:**

| Rol | Puede |
|---|---|
| `viewer` | Leer estado, tags y diagnóstico |
| `operator` | Lo anterior + escribir tags con `hmi: readwrite` |
| `engineer` | Todo: descargar, RUN/STOP, forzar, configurar |

- `ping`/`pong` cada 5 s; la sesión se cierra tras 3 fallos.

## 5. Seguridad (MVP)

- Sin TLS, la autenticación protege contra accesos no autorizados, pero **el tráfico se puede leer en la red**. Es aceptable para el MVP en redes de planta confiables, y así se documenta.
- **Después del MVP:** `wss` con certificado del dispositivo y fijación del certificado en el cliente (*pinning*) al primer contacto.
- Las acciones sobre un PLC real hechas por MCP **siempre** requieren confirmación humana en Ollin Studio. Se aplica en el cliente, no en el protocolo.

## 6. Catálogo de mensajes

### 6.1 Información y estado
| Mensaje | Respuesta | Descripción |
|---|---|---|
| `device_info` | `{ descriptor, serial, fw, hw_rev, mac, ... }` | Identidad del dispositivo |
| `status` | `{ state, program_hash, tasks: [{name, cycles, last_us, min_us, max_us, avg_us, overruns}], mem, forced: bool }` | Estado en vivo |
| `rack_read` | `[{ slot, vendor_id, product_id, hw_rev, fw, serial, state }]` | Rack real (para "Leer hardware" y "Comparar") |

### 6.2 Control
| Mensaje | Rol | Descripción |
|---|---|---|
| `run { mode: cold \| warm }` | engineer | Arranque en frío o en caliente |
| `stop` | engineer | Detiene las tareas; salidas a estado seguro |
| `reset { what: retain \| program \| factory }` | engineer | Borra retain, el programa o todo (valores de fábrica) |

### 6.3 Programa
| Mensaje | Descripción |
|---|---|
| `download_begin { size, program_hash, source_archive?: bool }` | Prepara la descarga en un espacio aparte; el programa actual sigue intacto |
| `download_chunk { offset, data }` | Fragmentos de hasta 16 KiB |
| `download_commit { activate: bool }` | Verifica hash y ABI (0003 §8); guarda; activa si se pide |
| `upload_source` | Devuelve el archivo del proyecto guardado en el PLC, si existe y hay espacio. Permite "Subir proyecto desde el PLC" |

### 6.4 Datos
| Mensaje | Descripción |
|---|---|
| `read { items: [ref] }` | Lectura puntual. `ref` = nombre de tag, dirección (`MW20`) o ruta (`Main.T1.ET`) |
| `write { items: [{ref, value}] }` | Se aplica entre ciclos. Requiere `operator` (solo tags `readwrite`) o `engineer` |
| `subscribe { sub, items: [ref], interval_ms }` | El dispositivo envía `notify` periódicamente |
| `notify { sub, cycle, values: [...] }` | **Instantánea consistente** de un mismo ciclo (`cycle`) |
| `unsubscribe { sub }` | — |

### 6.5 Forzado
| Mensaje | Descripción |
|---|---|
| `force_set { ref, value }` | I o Q: forzado; M: modificación persistente (0003 §5.1). Requiere `engineer` |
| `force_clear { ref \| all }` | — |
| `force_list` | Forzados activos |

### 6.6 Diagnóstico
| Mensaje | Descripción |
|---|---|
| `diag_read { since? }` | Búfer circular de eventos: `{ ts, severity, code, source, text }` |
| `diag_event` (no solicitado) | Evento nuevo en tiempo real |

## 7. Compatibilidad

- **Versión del protocolo en `hello`:** dentro de un mismo número mayor, los campos nuevos son opcionales y los desconocidos se ignoran.
- **Mensaje desconocido:** el dispositivo responde `error { code: "unsupported" }`.

## 8. Preguntas abiertas

1. ¿Puerto 7417 definitivo? Verificar colisiones conocidas.
2. ¿Compresión de `notify` para muchos tags (solo enviar los cambios)? Propuesta: v1.1.
