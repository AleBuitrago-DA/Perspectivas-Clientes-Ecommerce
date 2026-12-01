# Perspectivas Clientes Ecommerce

Análisis exploratorio de los datos históricos de Olist para identificar oportunidades de retención, venta cruzada y mejora de la experiencia del cliente en el comercio electrónico brasileño.

## Análisis

El [notebook exploratorio](notebooks/01_analisis_exploratorio.ipynb) cubre cinco líneas: tendencias de pedidos, recompra a 90 días, segmentación RFM, canasta de compra y puntualidad de las entregas.

## Hallazgos destacados

- Noviembre de 2017 registró 7.289 pedidos entregados por mes de compra, un 62,8 % más que octubre.

- El 1,30 % de los clientes con 90 días completos de seguimiento hizo otro pedido entregado en un día distinto dentro de ese plazo.

- Los pedidos tardíos con reseña promediaron 2,27 sobre 5, frente a 4,29 para los que llegaron a tiempo o antes.

## Cómo reproducir el análisis

1. Descarga el [conjunto de datos de Olist en Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) y extrae los CSV en `data/raw/` en la raíz del proyecto.
2. Crea y activa un entorno virtual con Python 3.12. Instala las dependencias con `python -m pip install -r requirements.txt`.
3. Abre el notebook en VS Code, selecciona el entorno virtual como kernel de Jupyter y ejecuta **Run All**.