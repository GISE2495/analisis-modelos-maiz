# Análisis de modelos YOLO para medir tusas de maíz

## Contenido
- `index.qmd`: informe reproducible en Quarto.
- `datos/medidas_reales.csv`: mediciones reales.
- `datos/predicciones/`: 30 archivos Excel con predicciones.
- `docs/`: sitio HTML generado al renderizar.

## Requisitos
Instalar R y Quarto. En R, instalar los paquetes:

```r
install.packages(c("tidyverse", "readxl", "knitr"))
```

## Generar la página
Desde la carpeta del proyecto:

```bash
quarto render
```

El sitio se genera en `docs/`. Para publicarlo en GitHub Pages, subir el repositorio y configurar:
**Settings → Pages → Deploy from a branch → main → /docs**.

## Nota metodológica
Se filtran las detecciones `husk`, se convierten las predicciones de cm a mm y se comparan con las medidas reales. La selección prioriza cobertura y luego RMSE estandarizado promedio de largo y ancho.
