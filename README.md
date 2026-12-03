# Presentación ANE2

Diapositivas en Beamer (16:9): *Desarrollo y despliegue de un sistema autónomo y de bajo costo para el monitoreo del espectro basado en SDR*.

Autor: GCPDS (Universidad Nacional de Colombia).

## Estructura

```
presentacion.tex    # preámbulo, datos de portada, secciones y orden de diapositivas
diapositivas/Dn.tex # una diapositiva (un frame) por archivo
imagenes/           # figuras
referencias.bib     # bibliografía (vacía, aún no conectada al preámbulo)
presentacion.pdf    # salida compilada, se versiona
```

## Compilar

Requiere una distribución TeX con `latexmk`, Beamer, TikZ y `babel` en español.

```bash
latexmk -pdf presentacion.tex   # compilar
latexmk -c                      # borrar auxiliares y conservar el PDF
```

## Diapositivas

| Archivo | Sección | Contenido |
|---------|---------|-----------|
| D1 | – | Portada |
| D3 | Fundamentos | Diagrama general |
| D11 | Fundamentos | Antenas del nodo sensor |
| D5 | Fundamentos | Procesamiento del nodo |
| D4 | Fundamentos | Nodo sensor |
| D14 | Fundamentos | Plataforma web |
| D6 | Fundamentos | Campañas de medición |
| D13 | Fundamentos | Despliegue del sistema |
| D12 | Metodología | Red de nodos sensores en la plataforma |
| D15 | Demostración en vivo | Demostración del funcionamiento del sistema |

Las reglas de colaboración están en [AGENTS.md](AGENTS.md).
