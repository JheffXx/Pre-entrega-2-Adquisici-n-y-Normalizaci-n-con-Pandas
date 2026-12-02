# Pre-entrega 2: Adquisición y Normalización de Datos con Pandas

Este proyecto resuelve la integración de datos de ventas provenientes de dos departamentos en formatos distintos: un archivo CSV con transacciones y un libro de Excel (`.xlsx`) con el catálogo maestro de productos. El resultado final es un dataset normalizado, sin valores nulos en campos críticos y exportado en formato **Parquet**.

## Estructura del Repositorio
- `adquisicion_normalizacion_pandas.ipynb`: Notebook principal con el flujo completo (generación/carga, limpieza, transformación, merge y exportación).
- `transacciones.csv`: Fuente de datos de transacciones (`id_producto`, `cantidad`, `fecha`).
- `catalogo_productos.xlsx`: Maestro de productos (`id_producto`, `nombre_producto`, `precio_unitario`).
- `ventas_consolidadas.parquet`: Archivo de salida final optimizado en formato Parquet.

## Requisitos y Librerías
- Python 3.9+
- `pandas` (manipulación y consolidación de datos)
- `openpyxl` (motor de lectura y escritura para archivos Excel `.xlsx`)
- `pyarrow` (motor para exportación y lectura en formato `.parquet`)

Instalación rápida de dependencias:
```bash
pip install pandas openpyxl pyarrow
