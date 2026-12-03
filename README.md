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
| D6 | Fundamentos | Campañas de medición |
| D12 | Fundamentos | Red de nodos sensores en la plataforma |
| D7 | Problema | Vacía |
| D8 | Estado del arte | Vacía |
| D9 | Estado del arte | Vacía |
| D10 | Metodología | Vacía |

Las reglas de colaboración están en [AGENTS.md](AGENTS.md).
