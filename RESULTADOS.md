# Cómo verificar los resultados de SmartPLS

La Tabla 5 del manuscrito contiene cinco efectos directos. Para verificarlos, abrir la hoja `DD` del Excel, sección *Path coefficients*. La letra O significa *Original sample* y se refiere a la muestra del grupo seleccionado (81 casos para DD y 58 para XX). [Abrir el Excel de bootstrap](../resultados/AGING_boostraping.xlsx)

## Tabla 5 del manuscrito y grupo DD

| Relación | Fila en DD | β | t | p bilateral | IC del 95 % |
|---|---:|---:|---:|---:|---|
| Cultura → Engagement | 13 | 0,054 | 0,397 | 0,691 | [−0,216; 0,314] |
| Cultura → SOC | 14 | 0,296 | 2,022 | 0,043 | [0,019; 0,592] |
| Liderazgo → Engagement | 15 | 0,305 | 2,539 | 0,011 | [0,070; 0,550] |
| Liderazgo → SOC | 16 | 0,079 | 0,440 | 0,660 | [−0,272; 0,434] |
| SOC → Engagement | 17 | 0,470 | 3,941 | < 0,001 | [0,226; 0,689] |

Los nombres de los constructos en SmartPLS son `Cult`, `LIDER`, `SOC` y `Engagement`. Las relaciones se identifican por sus constructos de origen y destino.

## Dónde mirar en el archivo

| Resultado | Ubicación en las hojas DD y XX |
|---|---|
| Coeficientes del grupo y media de los remuestreos | C13:C17 y D13:D17, respectivamente |
| Error estándar bootstrap, estadístico t y valor p | E13:G17 |
| Límites inferiores y superiores del IC percentil del 95 % | E23:F27, en el mismo orden de relaciones |
| Configuración del bootstrap | Filas 378 a 383 |

SmartPLS utilizó 5.000 remuestreos, semilla fija, prueba bilateral, nivel de significación de 0,05 e intervalos percentiles. Como comprobación de la hoja seleccionada, SOC → Engagement en Ecuador (XX) tiene β = 0,331 y p = 0,064. La misma relación en Chile (DD) tiene β = 0,470 y p < 0,001.

El HTML del algoritmo permite consultar, entre otros resultados, el R² del modelo. Para DD, el R² es 0,434 en Engagement y 0,124 en SOC. El HTML de bootstrap permite alternar entre DD y XX en cada sección. [Algoritmo PLS-SEM](../resultados/AGING3_plsalgorithm%281%29.html) · [Bootstrap](../resultados/boostrap.html)

[Volver al README](../README.md)
