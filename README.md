Monitoreo Satelital de Calidad de Agua - Laguna Llaviucu
Este repositorio contiene el código fuente en JavaScript (Google Earth Engine) desarrollado para el proyecto de investigación: Análisis de la incidencia de los parámetros físicos en los niveles radiométricos del agua de la lagunas.

El script procesa series temporales de 10 años utilizando múltiples constelaciones satelitales (Sentinel-2, Landsat 8 y Landsat 9) para estimar parámetros clave de calidad del agua mediante algoritmos de teledetección empírica.

Autor: Charles_mc

🛰️ Características Actuales (v1.0)
Armonización Multi-Sensor: Integración automatizada de las colecciones Sentinel-2 (SR) y Landsat 8/9 (Collection 2 Level 2), estandarizando nombres de bandas y factores de escala.

Limpieza Avanzada de Nubes: Algoritmos de enmascaramiento utilizando bandas de calidad (QA60, SCL, QA_PIXEL) para excluir sombras, cirrus y nubes opacas típicas del páramo andino.

Estimación de Parámetros:

Clorofila-a (Chl-a) mediante el índice NDCI (Mishra & Mishra, 2012) y ratios espectrales.

Sólidos Suspendidos Totales (TSS).

Profundidad Secchi (SDD).

Análisis de Series Temporales: Generación de mosaicos mensuales (medianas) para evitar valores atípicos y visualización interactiva de dinámicas temporales mediante gráficos integrados.

Exportación Automatizada: Extracción de estadísticas espaciales (medias) en formato CSV y exportación del mapa ráster (GeoTIFF) directamente a Google Drive.

🚀 Próximas Mejoras (Roadmap)
Se está trabajando en la siguiente refactorización del código para optimizar los resultados del análisis radiométrico:

[ ] Ajuste Geométrico del ROI: Ampliación y corrección de las coordenadas del polígono de recorte para garantizar que el producto GeoTIFF abarque el 100% del espejo de agua de la laguna Llaviucu, evitando recortes parciales.

[ ] Ampliación de Parámetros Físicos: Integración de nuevos algoritmos para monitorear Turbidez, Materia Orgánica Disuelta Coloreada (CDOM) y Temperatura Superficial del Agua (LST) usando la banda térmica de Landsat.

[ ] Compuestos Anuales Estrictos: Modificación del motor de mosaicos para generar 1 producto anual consolidado (10 años = 10 imágenes GeoTIFF). Esto asegura que no existan "saltos" o años vacíos por alta nubosidad, garantizando una serie temporal ininterrumpida.

[ ] Reestructuración de Datos Tabulares: El script de exportación a CSV/Excel será modificado para que las estadísticas (media, mínimos, máximos) se agrupen y separen estructuradamente por año, facilitando el análisis estadístico posterior.
