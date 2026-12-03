# Contexto general del sistema

Resumen para preparar la presentación.

## Fuentes

- **[Doc]** Documento técnico `dramirezbe/Documento-Pedagogico-ANE`, commit `a69a10a` (2026-06-09). Ver `raw/LINK_DOCUMENTO_ANE.md`.
- **[Manual]** `raw/Manual_del_Usuario.pdf`: Manual técnico MonRaF2, versión 2.0, GCPDS.

## Qué es y para qué

Sistema de monitoreo del espectro radioeléctrico para la Agencia Nacional del Espectro (ANE) de Colombia: nodos con radio definida por software (SDR) miden en campo y una plataforma web los controla, almacena los datos y genera reportes de cumplimiento. [Doc]

Nombres que aparecen en las fuentes: **ANE-HX** (sistema), **ANE2** (nodo, capítulo de hardware) y **MonRaF2** (dispositivo y su PCB; segunda generación de GCPDS). [Doc][Manual]

## Arquitectura: tres dominios [Doc]

1. **Borde:** nodos sensores en campo. Adquieren RF, procesan localmente y envían resultados.
2. **Nube:** backend, base de datos, frontend y servicio de postprocesamiento.
3. **Usuarios:** personal técnico que configura, monitorea, programa campañas y genera reportes.

Flujo: antenas → MonRaF2 → HackRF One → Raspberry Pi 5 → LTE / WiFi / Ethernet → backend → base de datos y postprocesamiento → plataforma web.

## Servicios [Doc]

- **Monitoreo en tiempo real:** espectro (PSD) y cascada (waterfall) del sensor y antena elegidos.
- **Audio AM/FM:** el sensor demodula, codifica en Opus y se escucha en la plataforma. Muestra profundidad de modulación (AM) y excursión de frecuencia (FM).
- **Campañas:** mediciones programadas por fechas, horario, intervalo, parámetros y sensores.
- **Cumplimiento normativo:** detecta emisiones, mide frecuencia central, ancho de banda y potencia, y las compara con una base de licencias (MinTIC) filtrada por municipio / código DANE.
- **Gestión:** mapa e inventario de sensores y antenas, estado (CPU, RAM, disco, temperatura, red), alertas, usuarios y roles.
- **Exportación:** reportes y datos (el requisito pide CSV, JSON y XML).

## Análisis tiempo-espacial [Autor]

Dato aportado por el autor (2026-12-03); no figura en el documento ni en el manual.

- Las campañas son adquisiciones "interleaved": cada cierto intervalo, todos los sensores capturan a la vez.
- Luego se reúnen las señales de todos los sensores y se analizan conjuntamente, con las coordenadas de cada uno.
- Esto no implica localizar transmisores (ver Límites). La sincronización NTP figura como parcial en el documento.

## Nodo sensor

### Hardware [Doc][Manual]

| Componente | Función |
|------------|---------|
| Raspberry Pi 5 (8 GB) | Control, adquisición, procesamiento y comunicación |
| HackRF One | Receptor SDR, 1 MHz–6 GHz, hasta 20 MHz instantáneos, ADC de 8 bits |
| MonRaF2 (PCB) | Puertos SMA, filtros, conmutador de antenas, LTE y GNSS |
| SIM7600G-H | Módem LTE Cat-4 y GNSS/GPS, con nano SIM |
| Fuente USB-C | 5 V, adaptador de 45 W |

Antenas: TDT (470–698 MHz), VHF/UHF (25 MHz–1.3 GHz) y alta frecuencia (600–960 y 1710–6000 MHz). Más las antenas LTE y GNSS.

### Software [Doc]

- **Motor RF en C:** controla la HackRF (`libhackrf`), buffers circulares, balance IQ, corrección DC, PSD (Welch o banco polifásico, FFTW), filtrado y demodulación; paraleliza con OpenMP.
- **Orquestador en Python:** consulta tareas al backend (API REST), programa campañas, maneja estados, aplica el postproceso de PSD (pico DC) y publica resultados.
- **Comunicación interna:** ZeroMQ (REQ/REP) sobre IPC.
- **Audio:** servicio WebRTC con Opus.
- **Auxiliares:** GPS, LTE, selección de antena por GPIO, estado del equipo y cola de reintentos si falla la red.
- **Calibración de frecuencia:** estima el error en ppm con el piloto de 19 kHz de emisoras FM.
- **Estados:** `IDLE`, `REALTIME`, `CAMPAIGN`, `KALIBRATING`, `ERROR`.

### Pipeline SDR [Doc]

Instrucción del backend → orquestador → motor RF → configura HackRF y antena → captura IQ → buffers → preproceso (IQ, DC) → PSD / filtro / demodulación → postproceso (pico DC) → envío al backend (o cola local).

## Plataforma [Doc]

- **Frontend:** React 19, TypeScript, Vite, Tailwind, Plotly.js, Leaflet. Pantallas: Inicio, Dispositivos, Monitoreo en vivo, Campañas, Alertas, Configuración y Audio.
- **Backend:** Node.js, Express, TypeScript; API REST y WebSocket (datos y audio en canales separados). Autenticación con Azure AD o JWT.
- **Base de datos:** PostgreSQL con TimescaleDB (se migró desde SQLite).
- **Postprocesamiento:** servicio Python (Flask) con NumPy y SciPy.
- **Despliegue:** Docker y Nginx en un servidor institucional de la ANE.

## Límites: no afirmar de más en la presentación [Doc]

- **Potencia sin calibrar:** la escala del sensor es relativa (dBFS). No presentar el equipo como instrumento calibrado en dBm ni en campo eléctrico.
- **Localización solo administrativa:** se asocia la emisión al municipio del sensor; no se ubica el transmisor.
- **MER/BER:** solo estimación diagnóstica para TDT.
- **Licencias:** no se evalúa su vigencia.
- **Sin caracterización metrológica:** DANL, rango dinámico y exactitud quedan pendientes.
- **Ancho de banda:** máximo 20 MHz por captura; no hay barrido.
- **Parciales o futuros:** marcadores, OBW y potencia de canal en la interfaz, y análisis de intermodulación. El módulo de nube sí calcula OBW y potencia.
- **Potencia eléctrica:** hubo subtensión; se recomienda alimentación externa para periféricos.

## Inconsistencias entre fuentes (por confirmar)

- **Antenas:** el manual habla de tres antenas y también de cuatro puertos SMA; el documento deja el cuarto como expansión.
- **Tercera antena:** el manual escribe "¿2G"; el documento la describe como mayor a 2 GHz.
- **Rango VHF/UHF:** 25 MHz–1.3 GHz en el kit, pero la caracterización en cámara anecoica se titula 100 MHz–2.4 GHz.
- **Unidades:** la escala del sensor es dBFS, pero el postprocesamiento nombra los valores en dBm.
- **Documento incompleto:** diseño general, integración y conclusiones están sin redactar.

## Relación con el guion de la exposición

| Punto del guion (`AGENTS.md`) | Secciones de este archivo |
|-------------------------------|---------------------------|
| Contexto y propósito | Qué es y para qué |
| Servicios | Servicios |
| Diagrama general | Arquitectura; Plataforma; Hardware |
| Diagrama de nodo | Software; Pipeline SDR |

El convenio ANE – UNAL Manizales no se describe en las secciones revisadas.
