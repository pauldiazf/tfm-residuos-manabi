# Estimación de la eliminación doméstica de residuos en Manabí

Código del Trabajo Fin de Máster de Paúl Alexander Díaz Fraga (UNIR). Cinco cuadernos de Jupyter, sin salidas: desde el archivo del censo hasta las tablas y las figuras.

## Datos

Descarga de la web del INEC (https://www.censoecuador.gob.ec/data-censo-ecuador/#bddvdos) estos tres archivos y guárdalos en la carpeta `datos/`:

- `CPV_2022_Vivienda_Manloc.csv`, el archivo nacional de vivienda del censo de 2022.
- `DICCIONARIO_BDD_MANLOC.xlsx`, su diccionario de variables.
- `6.-ANEXO_CLASIFICADORES_NOMENCLATURAS.xlsx`, el anexo de clasificadores.

## Entorno

```
conda env create -f environment.yml
conda activate tfm-residuos-manabi
```

Python 3.13.9; las versiones de cada biblioteca, en `environment.yml`. El cuaderno 05 necesita la letra Calibri.

## Orden de ejecución

Cada cuaderno se ejecuta entero, desde la carpeta del repositorio, en este orden. Los tiempos son de un equipo con 4 núcleos y 16,9 GB de memoria.

| Cuaderno | Qué hace | Tiempo |
|---|---|---|
| `01_datos.ipynb` | Prepara la tabla de trabajo y la describe | 1 minuto |
| `02_repartos.ipynb` | Reparte las viviendas en los cuatro esquemas | 12 segundos |
| `03_modelos.ipynb` | Entrena y evalúa los modelos | 31 horas y 40 minutos |
| `04_resultados.ipynb` | Calcula las métricas, la interpretación y las tablas de resultados | algo más de 2 horas |
| `05_figuras.ipynb` | Dibuja las figuras | 4 segundos |

Cada cuaderno lee lo que dejan los anteriores. Los cinco se ejecutaron en orden desde una copia limpia del repositorio, con este entorno y en Windows 11.

## Archivos que deja cada cuaderno

Los cuadernos crean estos archivos y carpetas. No están en el repositorio.

| Cuaderno | Archivos y carpetas |
|---|---|
| 01 | En `datos/`: `CPV_2022_Vivienda_Manloc_Manabi`, `tabla_trabajo` (los dos en `.csv` y `.zip`) y `etiquetas.csv`. En `resultados/`: `03_descripcion/` |
| 02 | En `datos/`: `repartos.zip` y `repartos_parroquia.zip`. En `resultados/`: `15_reparto_parroquia/` |
| 03 | En `resultados/`, las predicciones de cada modelo y cada parte: `06_comparacion_principal/`, `14_recalibracion/`, `08_bloques_v2/`, `08_ponderacion_v2/` y `16_prueba_quema/`. También `combinaciones.json` (los ajustes probados), `14_eleccion_arboles.json` (la elección del modelo de árboles), `14_prueba_sector/`, `05_tiempos.json`, `07_ganador.json` y `07_cifras_regla.json` |
| 04 | En `resultados/`: `09_metricas_v4/` (métricas e intervalos), `11_interpretacion_v2/`, `12_resumen/` y `12_resumen_v2/` (ajustes elegidos y razones de odds), `13_capitulo6_v3/` (errores e interpretación), `17_poco_frecuente/`, `18_escalas_intervalos/` (error por sector y por parroquia) y `19_comprobaciones/` (la elección repetida en cada parte, el error al quitar un cantón cada vez, los intervalos corregidos y los errores por escala) |
| 05 | En `resultados/figuras_v4/`, las ocho figuras |

Las figuras del documento son estas:

| Figura | Archivo |
|---|---|
| 1 | `figura_esquema_repartos.png` |
| 2 | `figura_01_cantones.png` |
| 3 | `figura_diferencia_tramos.png` |
| 4 | `figura_error_intervalos.png` |
| 5 | `figura_errores_escala.png` |
| 6 | `figura_prevalencia_cantones.png` |
| 7 | `figura_diferencia_cantones.png` |
| 8 | `figura_importancia.png` |

## Tabla de verificación

Si la ejecución es correcta, salen estas cifras. Las del cuaderno 01 sirven para comprobar los datos antes de entrenar los modelos.

| Cuaderno | Qué se comprueba | Valor |
|---|---|---|
| 01 | Viviendas de la tabla de trabajo | 451.190 |
| 01 | Clase 0, canales municipales | 365.028 |
| 01 | Clase 1, eliminación doméstica | 86.162 (19,10%) |

En el esquema por sector, el cuaderno 03 muestra estas métricas de los tres modelos:

| Modelo | Fila en la salida | Error de prevalencia por cantón (pp) | ROC-AUC | Brier |
|---|---|---|---|---|
| Regresión logística | `rl` | 5,65 | 0,928 | 0,0832 |
| Random Forest | `rf_logodds_sin_calibrar` | 5,68 | 0,928 | 0,0829 |
| XGBoost | `xgb_logodds_sin_calibrar` | 5,61 | 0,928 | 0,0828 |

En esa misma salida hay otras filas de Random Forest y XGBoost, las de su versión calibrada y las de la primera calibración, que se sustituyó.

Las cifras de XGBoost pueden variar algo en otro equipo.

## Licencia

MIT (archivo `LICENSE`).
