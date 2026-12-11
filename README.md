# Estimación de la eliminación doméstica de residuos en Manabí

Código del Trabajo Fin de Máster de Paúl Alexander Díaz Fraga (UNIR). Cinco cuadernos de Jupyter, sin salidas: desde el fichero del censo hasta las tablas y las figuras.

## Datos

Descarga de la web del INEC (https://www.censoecuador.gob.ec/data-censo-ecuador/#bddvdos) el fichero nacional de vivienda del censo 2022, `CPV_2022_Vivienda_Manloc.csv`, su diccionario de variables, `DICCIONARIO_BDD_MANLOC.xlsx`, y el anexo de clasificadores, `6.-ANEXO_CLASIFICADORES_NOMENCLATURAS.xlsx`, y ponlos en `datos/`.

## Entorno

```
conda env create -f environment.yml
conda activate tfm-residuos-manabi
```

Python 3.13.9; las versiones de cada biblioteca, en `environment.yml`. El cuaderno 5 necesita la letra Calibri.

## Orden de ejecución

Cada cuaderno se ejecuta entero, desde la carpeta del repositorio, en este orden:

1. `01_datos.ipynb`
2. `02_repartos.ipynb`
3. `03_modelos.ipynb`
4. `04_resultados.ipynb`
5. `05_figuras.ipynb`

## Licencia

MIT (archivo `LICENSE`).
