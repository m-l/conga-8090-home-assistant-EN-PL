i## [1.2.6] - 2026-07-25

### Added
- Multi-language entity labels (English, Polish) via a new `UI_LANG` option
  (`es` / `en` / `pl`, defaults to `es` — no change for existing installs).
- Translated dropdown option values (suction, water, mop, dock type, cleaning
  mode) — labels are translated, internal Spanish protocol keys are unchanged,
  so robot commands are unaffected.
- Configurable room names: 10 add-on config fields (`ROOM_1`..`ROOM_10`),
  matched to rooms in ascending map-id order. Leave any field blank to keep
  the numbered default (`Room-1`, `Habitación-1`, `Pomieszczenie-1`, ...).
- `DEFAULT_BASE_TYPE` option — the dock-type selector previously had no
  configurable default and always started as "auto-empty dock".
- Suction/water/mop/dock-type preferences now persist across add-on restarts
  and updates (saved to `/data`). Previously every restart silently reset
  these back to the `DEFAULT_*` config values; now `DEFAULT_*` only seeds the
  very first run, and your last-picked value is remembered after that.

### Changed
- `translations/en.yaml` and `translations/pl.yaml` added for the add-on
  Configuration form (field names/descriptions), alongside the existing
  Spanish default.

## 1.2.0
- Horarios programados por habitación (`setOrder6090`) vía `/config/conga_plans.json`.
- Control del "no molestar" en HA (interruptor + franja horaria inicio/fin).
- Nuevos controles descubiertos por ingeniería inversa: botón de vaciar base,
  interruptores de turbo en alfombras, voz y actualizaciones automáticas (OTA),
  slider de volumen, selectores de tipo de base y modo de limpieza, y sensores
  de consumibles (cepillos, filtro, mopa).
- El interruptor de doble pasada (x2) ahora aplica el ajuste real en el robot.
- Nueva opción `MAP_HEAD_ID` (opcional; el puente lo detecta solo).
- Arreglo de codificación en Windows/consola que podía cortar la conexión del
  robot, y migración a la API de callbacks v2 de paho-mqtt.

## 1.1.1
- Actualizar documentación.

## 1.1.0
- JWT sintético (ya no hace falta capturar el token), selectores de potencia/agua/mopa, switch de doble pasada, botones de limpieza por habitación y sensores de área/tiempo.

## 1.0.10
- Reparación de errores.

## 1.0.9
- Reparación de errores.

## 1.0.8
- Reparación de errores.

## 1.0.7
- Añadido icono personalizado en formato 3D para la interfaz de Home Assistant.
- Optimizada la compilación de la imagen base y dependencias de red.

## 1.0.6
- Primera versión funcional empaquetada como Add-on local estable.
- Implementación de MQTT Autodiscovery para entidades nativas de aspiradora.
- Soporte para selectores de potencia de succión, agua y vibración de mopa.
- Configuración de botones individuales para la limpieza interactiva por estancias.
