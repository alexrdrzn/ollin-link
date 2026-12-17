# 0004 · Protocolo ollin-link (v1)

- **Estado:** Borrador (sin preguntas abiertas)
- **Decisiones relacionadas:** [D09, D23, D24, D25](https://github.com/alexrdrzn/ollin/blob/main/docs/decisions.md)
- **Especificaciones relacionadas:** [0003 ABI programa ↔ runtime](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0003-runtime-abi.md)

Protocolo entre **clientes** (Ollin Studio, HMI Runtime, MCP, CLI) y **dispositivos** (PLC físico, vPLC, simulador). El simulador lo implementa igual que un PLC real, así que para un cliente son indistinguibles.

## 1. Transportes

| Transporte | Detalle |
|---|---|
| **WebSocket** (Ethernet/WiFi) | Mensajes binarios; ruta `/ollin/v1`; puerto TCP por defecto **7417** (D23), configurable en la red de la estación. Elegimos WebSocket para que el navegador pueda conectarse directamente |
| **USB** | CDC-ACM. Tramas **COBS** delimitadas por `0x00`, con CRC-32 al final de cada trama |

Los dos transportes llevan exactamente los mismos mensajes.

**WebSocket seguro (`wss`)** queda para después del MVP; ver §5.

## 2. Descubrimiento

- **mDNS / DNS-SD:** servicio `_ollin._tcp`. Registros TXT:
  `vendor`, `product` (id del descriptor), `serial`, `fw`, `name` (hostname de la estación), `state` (RUN, STOP, ERROR) y `proto` (versión del protocolo).
- **USB (D25):**
  - **MVP (ESP32-S3):** se usa el puerto serie integrado del USB nativo (*USB-Serial-JTAG*), con identificador fijo **VID 0x303A / PID 0x1001**, el mismo en cualquier placa ESP32-S3. Studio enumera los puertos serie con VID 0x303A y envía `hello` con un tiempo de espera corto. Solo los que responden como ollin-link se muestran como PLC.
  - **Hardware Oubliq (fase de hardware):** USB CDC configurado por software, con producto **"Ollin PLC"** y un **PID propio bajo el VID de Espressif**, solicitado en [`espressif/usb-pids`](https://github.com/espressif/usb-pids). Así Studio lo reconoce sin sondear.
  - Los puertos sondeados nunca reciben nada más que `hello`, para no interferir con otros dispositivos ESP32.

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
| `subscribe { sub, items: [ref], interval_ms }` | El dispositivo envía `notify` cada `interval_ms` (mínimo: el ciclo de la tarea más rápida) |
| `notify { sub, seq, cycle, full, values: [[i, value], ...] }` | **Instantánea consistente** de un mismo ciclo (`cycle`). `i` es la posición del tag en `items`. Ver §6.4.1 |
| `resync { sub }` | El cliente pide un `notify` completo |
| `unsubscribe { sub }` | — |

#### 6.4.1 Notificaciones por cambio (D24)

1. **Primer envío:** el primer `notify` tras `subscribe` lleva `full: true` y **todos** los valores.
2. **Envíos siguientes:** solo los valores que **cambiaron** desde el `notify` anterior, con `full: false`. Si nada cambió en el intervalo, no se envía nada; la sesión sigue viva gracias a `ping`.
3. **Comparación:** un valor cambió si su representación binaria es distinta (para REAL, también la comparación es bit a bit). La banda muerta por tag queda para v1.1.
4. **Secuencia:** `seq` empieza en 0 y aumenta en 1 por cada `notify` de esa suscripción.
5. **Saturación:** si el dispositivo no puede enviar (búfer lleno), descarta y marca la suscripción como pendiente. El siguiente envío lleva `full: true`.
6. **Huecos:** si el cliente recibe un `seq` no consecutivo (por ejemplo, una trama USB perdida por CRC), envía `resync`. El dispositivo responde con un `notify` completo y la secuencia continúa.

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

## 8. Preguntas resueltas

| Pregunta | Resolución |
|---|---|
| ¿Puerto 7417 definitivo? | **Sí** (D23). No aparece en el registro de servicios de nmap, que incorpora las asignaciones de IANA; los puertos cercanos 7410 y 7411 sí están asignados a otros servicios. Configurable por estación |
| ¿Enviar solo cambios en `notify`? | **Sí, desde v1** (D24), ver §6.4.1. La banda muerta por tag queda para v1.1 |
| ¿Identificación USB? | **Puerto serie integrado (303A:1001) en el MVP; PID propio de Espressif para el hardware Oubliq** (D25), ver §2 |

No quedan preguntas abiertas.
