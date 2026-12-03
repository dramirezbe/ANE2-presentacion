# Cómo trabajar en estas diapositivas

Reglas para personas y agentes de IA que editen este repositorio.

## Antes de cualquier cosa

Lea el contexto actual antes de editar, proponer o responder sobre las diapositivas:

1. `contexto/general.md` (resumen del sistema, límites e inconsistencias por confirmar).
2. Los demás archivos `contexto/*.md`.
3. La sección "Contexto: estructura de la exposición" de este archivo.

Las fuentes originales están en `contexto/raw/`. No afirme en las diapositivas nada que el contexto no respalde.

## Estructura

- `presentacion.tex` solo contiene el preámbulo, los datos de portada, los `\section` y los `\input`. Nada de contenido de diapositivas.
- Cada `diapositivas/Dn.tex` contiene exactamente un `frame` y empieza con un comentario de una línea que lo describe. Sin preámbulo, `\section` ni `\begin{document}`.
- Los paquetes y librerías de TikZ se agregan solo en `presentacion.tex`.
- El contexto del sistema vive en `contexto/`; actualícelo cuando cambie.
- Las figuras van en `imagenes/` y se incluyen solo por nombre (`\graphicspath` ya está configurado).

## Agregar, mover o quitar diapositivas

- El nombre del archivo es un identificador, no una posición: el orden lo definen los `\input`.
- Una diapositiva nueva toma el siguiente número libre, aunque vaya en la mitad. Nunca se renumeran archivos.
- No se reutiliza el número de una diapositiva borrada.
- Actualice la tabla de diapositivas del `README.md`.

## Colaboración

- Trabaje en una rama (`diapositiva/D7-problema`) y abra un pull request hacia `main`.
- Avise qué diapositiva está editando, para que dos personas no toquen el mismo archivo.
- Un cambio lógico por commit, con Conventional Commits (`docs(D7): acortar viñetas del problema`).
- Los cambios en `presentacion.tex` afectan a todos: manténgalos pequeños y avise.
- Incluya el `presentacion.pdf` recompilado solo en el último commit del pull request. Si hay conflicto en el PDF, recompílelo; no lo resuelva a mano.

## Estilo

- Todo en español: texto, comentarios, documentación y nombres de archivos (excepto `README.md` y `AGENTS.md`).
- Texto corto; si un frame se desborda, recorte texto o agregue una diapositiva antes de reducir la letra.
- No cambie afirmaciones técnicas ni el sentido de las figuras sin acuerdo de los autores.

## Antes de abrir un pull request

1. `latexmk -pdf presentacion.tex` termina sin errores.
2. Revise en el PDF que las diapositivas editadas no se desborden ni les falten figuras.
3. No hay archivos auxiliares en `git status`.

## Contexto: estructura de la exposición

Guion acordado. Úselo como base al crear contenido; no implica que las diapositivas ya existan.

### 1. Diapositivas (3 minutos)

1. **Contexto y propósito del sistema** (Oscar)
   - Mostrando la página, explicar qué es el sistema, para qué fue hecho y qué hace en términos generales.
   - De fondo, la diapositiva inicial de presentación: convenio ANE–UNAL Manizales, logo de la ANE y logo de GCPDS.
2. **Servicios** (Oscar)
   - Monitoreo en tiempo real.
   - Campañas de medición.
   - Análisis de cumplimiento.
   - Reproducción de audio de emisiones AM y FM.
3. **Diagrama general** (David)
   1. Conexión del nodo: dar a entender la conexión por LTE usando la red móvil.
   2. Arquitectura general del sistema: servidor (frontend/backend), control de servicios y cumplimiento normativo; clientes (sensores).
   3. Sensor: arquitectura, módulos y antenas; hacer entender que ahí se adquiere y se procesa.
4. **Diagrama de nodo**: módulos y pipeline de procesos SDR (David).

### 2. Ejemplo funcional de la plataforma (2 minutos, Oscar)
