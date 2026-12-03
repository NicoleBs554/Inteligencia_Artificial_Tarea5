# Tarea 5 - Clustering de Automóviles

Proyecto de Inteligencia Artificial desarrollado con un notebook de Jupyter. Analiza el dataset real **Cars / Auto MPG** y compara KMeans con clustering jerarquico aglomerativo (Ward).

## Contenido del notebook

El archivo [Tarea5_IA_Clustering_Cars.ipynb](Tarea5_IA_Clustering_Cars.ipynb) incluye:

1. Carga y descripcion del dataset.
2. Auditoria de tipos, valores nulos y duplicados.
3. Limpieza y normalizacion de nombres y marcas.
4. Imputacion de potencia con regresion lineal.
5. Analisis exploratorio y visualizacion.
6. Seleccion de numero de clusters.
7. KMeans y clustering aglomerativo de Ward.
8. Comparacion de particiones, perfiles y conclusiones.

## Dataset

Se usa el dataset real **Cars** de la exposicion ASA Data Expo de 1983, distribuido por `vega-datasets`:

- URL: <https://cdn.jsdelivr.net/npm/vega-datasets@v1.29.0/data/cars.json>
- Archivo local generado: `cars.json`
- Dimensiones originales: 406 registros y 9 variables.
- Registros utilizados en clustering: 398.
- Variables de entrada: MPG, cilindros, desplazamiento, caballos de fuerza, peso y aceleracion.

Las variables `origin`, `model_year`, `name` y `make` no participan en el clustering. Se usan despues para validar e interpretar los grupos.

## Limpieza aplicada

- Se eliminaron 8 registros sin valor de MPG.
- Se imputaron 6 valores faltantes de caballo de fuerza mediante regresion lineal con R² = 0.8878.
- Se corrigieron errores conocidos en nombres de modelos.
- Se normalizaron marcas mal escritas, abreviaturas y variantes tipograficas.
- Se extrajo el año entero a partir de la fecha del dataset.
- Se estandarizaron las variables con `StandardScaler`.

## Metodos

- **KMeans**, con `n_clusters=3`, `n_init=10` y semilla `42`.
- **Clustering aglomerativo de Ward**, con `n_clusters=3`.
- PCA con dos componentes solo para visualizacion.
- Metricas de calidad: silhouette, Calinski-Harabasz y Davies-Bouldin.
- Metricas externas: ARI y NMI respecto de `origin`.

## Resultados principales

Con K=3, los grupos quedan asociados principalmente con perfiles mecanicos:

- Cluster compacto: aproximadamente 4 cilindros, 29 MPG y menor peso.
- Cluster intermedio: aproximadamente 6 cilindros y consumo intermedio.
- Cluster grande: aproximadamente 8 cilindros, menor MPG y mayor peso.

Validacion obtenida al ejecutar el notebook:

- KMeans silhouette: `0.440`
- Ward silhouette: `0.429`
- Acuerdo entre algoritmos (ARI): `0.890`
- KMeans estable: ARI medio y minimo de `1.000` en las 20 semillas probadas.

## Requisitos

- Python 3.10 o superior.
- Jupyter Notebook o Visual Studio Code con soporte para notebooks.
- Dependencias principales:
  - pandas
  - numpy
  - matplotlib
  - scipy
  - scikit-learn
  - nbconvert

## Ejecucion

Desde la carpeta del proyecto:

```powershell
.venv\Scripts\python.exe -m pip install pandas numpy matplotlib scipy scikit-learn nbconvert
.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute Tarea5_IA_Clustering_Cars.ipynb --output Tarea5_IA_Clustering_Cars.ejecutado.ipynb
```

Tambien puede abrirse directamente en VS Code y ejecutarse con **Run All**.

El notebook descarga `cars.json` automaticamente si el archivo local no existe.

## Integrantes

- Nicole Bianculli
- Taisir Ibrahim
