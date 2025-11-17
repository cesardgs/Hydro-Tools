# Hydro-Tools
Este plugin combina dos herramientas esenciales para el análisis de terreno hidrológico en QGIS. Trazado de divisorias de agua t trazado de dirección de flujo utilizando archivos vectoriales.

⛰️ RidgeFlow: Trazador de Divisorias
Descripción
RidgeFlow es una herramienta diseñada para delinear divisorias de aguas (watersheds) y cuencas hidrográficas de forma interactiva. Utiliza un mapa de curvas de nivel para trazar las líneas de cresta que separan las diferentes cuencas de drenaje.

Uso
Abre el panel de HydroTools y selecciona la pestaña RidgeFlow.
Selecciona tu capa de curvas de nivel y define la elevación.
Elige el modo de operación (Básico o Avanzado).
Haz clic en el mapa para definir el punto de inicio de la divisoria.
Modo básico generará una divisoria rápida que no considerará los quiebres detallados de la topografía
Modo Avanzado: Se tendrá la linertad para poder realizar las correcciones en subidas o bajadas de la topografía.
Guarda los resultados en las capas generadas por el plugin.

🌊 FlowPath: Trazador de Caminos de Flujo
Descripción
FlowPath es una herramienta que calcula y visualiza la trayectoria que seguiría una gota de agua sobre un terreno. A partir de un punto de inicio, traza la línea de máximo descenso siguiendo la topografía, ideal para análisis de escorrentía y drenaje.

Uso
Abre el panel de HydroTools y selecciona la pestaña FlowPath.
Selecciona tu capa de curvas de nivel y define la elevación..
Elige el modo de operación (Básico o Avanzado).
Haz clic en el mapa para definir el punto de inicio del flujo.
Modo básico generará una dirección de flujo rápida que no considerará los quiebres detallados de la topografía
Modo Avanzado: Se tendrá la libertad para poder realizar las correcciones para los quiebres detallados de la topografía.
Guarda los resultados en las capas generadas por el plugin.
