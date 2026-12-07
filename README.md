# ¿Qué impulsa el engagement laboral? Cultura, liderazgo y estrategias SOC

*What Drives Employee Engagement? Culture, Leadership, and SOC Strategies*

Datos de una encuesta a personal académico y no docente de instituciones de educación superior de Chile y Ecuador, y salidas de SmartPLS 4 para el modelo que relaciona cultura organizacional, liderazgo, estrategias de selección, optimización y compensación (SOC) y engagement laboral.

## Qué muestra respalda cada resultado

| Fuente | Chile | Ecuador | Total | Uso |
|---|---:|---:|---:|---|
| Base de la encuesta | 82 | 58 | 140 | Descripción de participantes y respuestas |
| Grupo DD de SmartPLS | 81 | — | 81 | Coeficientes estructurales de la Tabla 5 del manuscrito |
| Grupo XX de SmartPLS | — | 58 | 58 | Resultados estructurales del grupo de Ecuador |



## Archivos

| Archivo | Qué permite consultar |
|---|---|
| [Base de la encuesta](datos/AGING%20DATASET.csv) | 140 participantes, 69 variables y mes de recolección |
| [Diccionario de variables](docs/DICCIONARIO.md) | Las 69 columnas en el orden del CSV, los enunciados de los 57 ítems y sus escalas |
| [Algoritmo PLS-SEM](resultados/AGING3_plsalgorithm%281%29.html) | Modelo estimado, coeficientes y criterios de calidad por grupo |
| [Bootstrap en Excel](resultados/AGING_boostraping.xlsx) | Hojas DD y XX con coeficientes, errores estándar, valores *t*, *p* e intervalos de confianza |
| [Bootstrap en HTML](resultados/boostrap.html) | Informe navegable con los dos grupos y sus gráficos |
| [Guía de resultados](docs/RESULTADOS.md) | Ubicación exacta de la Tabla 5 en el Excel y parámetros de la estimación |

## Cómo abrir los archivos

- **CSV.** Usar UTF-8 y punto y coma como delimitador. La primera línea es el título de la tabla, la segunda contiene los encabezados y la tercera corresponde al primer participante. Para conservar el formato año-mes, importar `FECHA` como texto.
- **Excel.** Abrir la hoja `DD` y consultar las filas 13 a 17 para localizar los cinco efectos directos que aparecen en el manuscrito.
- **HTML.** Abrir los informes en un navegador desde una copia local de la carpeta `resultados/`. Conservar junto a los HTML las carpetas `AGING3_plsalgorithm.html-files/` y `boostrap.html-files/`. El primer nombre carece del sufijo `(1)` porque así lo referencia el propio informe.


