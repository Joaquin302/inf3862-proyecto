# Registro de decisiones

Tabla con las decisiones relevantes del proyecto y sus cambios.

## Entrega 1 · Diseño de datos

| Fecha | Decisión | Alternativas consideradas | Motivo |
|---|---|---|---|
| 2026-11-15 | Organizar el repositorio con la estructura sugerida por el enunciado (`entregas/E1`, `E2`, `E3`, `datos/`, `decisiones.md`) | Una carpeta por entrega sin estructura común | Facilita encontrar cada entrega y reproducir el trabajo |
| 2026-11-15 | Caso de uso inicial: predecir el abandono del reloj | Balance calórico diario; recomendar recetas según la actividad | Era un problema de retención con una decisión clara (a quién contactar) | E1 (cambiada el mismo día, ver fila siguiente) |
| 2026-11-15 | **Caso de uso definitivo: balance calórico diario** (calorías consumidas frente a gastadas, por usuario y día) | Mantener el abandono con otra definición; recomendar recetas | Al revisar los datos oficiales, ningún usuario deja de usar el reloj en los 61 días: el modelo de abandono no tendría casos para aprender. En cambio, el 77 % de los días de usuario tiene comidas registradas |
| 2026-11-15 | Usar las recetas de Food.com como fuente principal y las reseñas como secundaria | Usar solo las reseñas | Las recetas traen las calorías por porción, necesarias para calcular lo consumido |
| 2026-11-15 | Tabla de hechos `hecho_balance_diario`: una fila por usuario y día local, más `hecho_comida` (una fila por comida) | Una fila por medición; una fila por usuario y semana | El día es lo que ve el usuario y permite calcular tendencias de 7 y 30 días sin volver a las mediciones; `hecho_comida` permite analizar por categoría de receta |
| 2026-11-15 | Guardar los datos en un Lakehouse: crudo tal como llega y capas limpia y analítica en Parquet | Solo un warehouse; solo archivos en un bucket | Los lotes del reloj cambian de formato según el modelo, así que conviene guardar el original; las capas en Parquet permiten consultas rápidas | 
| 2026-11-15 | Particionar las capas limpia y analítica por año y mes | Por día; por usuario | Las consultas casi siempre filtran por fechas; por usuario saldrían demasiados archivos pequeños | 
| 2026-11-15 | En la base operacional, una comida debe referirse a una receta que exista (clave foránea) | Aceptar cualquier `RecipeId` | Sin la receta no se pueden calcular las calorías de la comida |
| 2026-11-15 | El balance de «hoy» se lee de un resumen precalculado (`resumen_dia`); la tendencia de 30 días se calcula una vez al día y se publica en `resumen_usuario` | Calcularlo en línea cada vez que el usuario abre la app | Así las consultas analíticas no compiten con la operación de la app |

## Entrega 2 · Ingesta y procesamiento

| Fecha | Decisión | Alternativas consideradas | Motivo |
|---|---|---|---|
| 2026-11-28 | Implementar el pipeline con **DuckDB** | pandas; PySpark en modo local | Permite escribir las transformaciones en SQL sobre JSON, CSV y Parquet y procesa millones de filas en un computador personal. pandas carga todo en memoria; PySpark requiere Java y está pensado para varias máquinas |
| 2026-11-28 | Enfoque **ELT**: cargar los datos tal como llegan y transformarlos después | ETL (transformar antes de guardar) | Los dos modelos de reloj mandan formatos distintos; guardar el original permite reprocesar si cambia una regla o aparece un modelo nuevo | 
| 2026-11-28 | Muestra de **100 usuarios elegidos al azar con semilla 42**, con sus 61 días completos | Todas las mediciones; algunas semanas de todos los usuarios; filas al azar | El balance se calcula por usuario y día, así que hay que conservar días completos; se mantienen los tres meses para probar la partición; el notebook corre en menos de un minuto |
| 2026-11-28 | Cada escritura **reemplaza** la versión anterior de su carpeta (escritura idempotente) | Agregar filas a lo que ya existe | Si el proceso falla y se vuelve a ejecutar, no quedan filas duplicadas |
| 2026-11-28 | Duplicados de mediciones (mismo reloj y mismo instante): se conserva la copia que llegó primero | Conservar todas las copias | Las copias vienen de reintentos de sincronización; contarlas inflaría el gasto calórico (2,2 % de las mediciones) | 
| 2026-11-28 | Frecuencia cardiaca nula: se conserva la fila y se marca | Eliminar la fila; rellenar con un valor | Un valor vacío no es cero, y las calorías de esa medición sí sirven para el balance | 
| 2026-11-28 | Asignar cada medición y comida a su **día local** (zona horaria del usuario) y por la hora de medición, no de llegada | Usar el día en UTC; usar la hora de recepción | Si no, las comidas de la noche y los lotes atrasados quedarían en el día equivocado |
| 2026-11-28 | Registros atrasados: cada día se recalculan los **últimos 5 días** de la tabla de hechos | Recalcular solo el día anterior | El retraso máximo medido de un lote es 4,5 días |
| 2026-11-28 | **Regla nueva R8:** las comidas con recetas de más de 2 000 kcal por porción se marcan y ese día no se usa para comparar balances | Dejarlas como están; eliminar la comida; dividir por un número de porciones supuesto | Algunas recetas de Food.com guardan como «por porción» las calorías de la receta completa (ej.: 43 924 kcal). Afecta al 4,1 % de las comidas; sin la regla aparecían superávits falsos de +900 kcal por semana |
| 2026-11-28 | Cambio de definición de "día completo": al menos **19 de las 24 horas con datos** | Al menos el 80 % de las mediciones esperadas (definición de la E1) | Cada modelo de reloj mide con distinta frecuencia y durante las sesiones mide más seguido; contar horas no depende del modelo | E2 (cambia E1) |
| 2026-11-28 | Las consultas analíticas usan solo **días comparables** (completos, con comidas y sin comidas marcadas por R8) | Usar todos los días | Los días incompletos o con calorías mal cargadas distorsionan el balance | E2 (ajusta E1) |
| 2026-11-28 | Mantener la partición por mes, confirmada con la medición | Quitar la partición, porque a esta escala no cambia el tiempo | Con 3 meses la ganancia es pequeña, pero con años de datos evita abrir carpetas innecesarias y permite reescribir solo los meses afectados | 
| 2026-11-28 | **No usar procesamiento distribuido por ahora** | Llevar el pipeline a Spark desde ya | Con todos los usuarios de Food.com el proceso diario aún cabe en una máquina; lo que sí se necesita es almacenamiento de objetos para el historial. Spark se justificaría en el escenario ×100 |
