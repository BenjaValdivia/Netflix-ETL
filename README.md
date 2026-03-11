# Limpieza y Transformación de Datos - Netflix


## Herramientas Utilizadas
* **Lenguaje:** Python 3.x
* **Librerías:** Pandas, NumPy
* **Entorno:** Jupyter Notebooks / VS Code
* **Dataset:** Netflix Dataset (Fuente: Kaggle)

## Estructura del Proyecto
* `data/raw/`: Contiene el dataset original sin procesar.
* `data/processed/`: Dataset final después de la limpieza.
* `notebooks/`: Cuadernos de Jupyter con el paso a paso del código.
* `.venv/`: Entorno virtual para el manejo de dependencias.

## Procesos Realizados
Siguiendo los estándares de ingeniería de datos, se aplicaron las siguientes transformaciones:
1. **Diagnóstico de Calidad:** Verificación de valores nulos y duplicados.
2. **Depuración de Variables:** Eliminación de columnas irrelevantes para el análisis (ej. `show_id`).
3. **Normalización de Tipos:** Conversión de años (`release_year`) a formato entero.
4. **Feature Engineering:** Creación de la métrica `genero_principal` para simplificar la categorización de contenidos.
5. **Formateo Temporal:** Transformación de fechas de carga a formato `datetime` de Pandas.

## Cómo usar este repositorio
1. Clona el repositorio.
2. Activa el entorno virtual: `.\.venv\Scripts\Activate.ps1`.
3. Abre el notebook en `notebooks/limpieza_y_transformacion.ipynb` y ejecuta las celdas.

---
**Autor:** Benjamin - [www.linkedin.com/in/benjamin-valdivia-de-la-cerda]