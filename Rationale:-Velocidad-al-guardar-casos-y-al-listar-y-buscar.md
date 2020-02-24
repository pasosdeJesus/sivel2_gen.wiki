# 1. Situación

Hasta la vesión 2.0b10 el listado de casos se implementó sobre la vista materializada
`sivel2_gen_conscaso` que emplea la vista `sivel2_gen_conscaso1` la cual hace los SELECT y conversiones necesarias para generar las columnas:
`caso_id`, `fecha`, `memo`, `ubicaciones`, `victimas`, `presponsables`, `tipificacion` y `q`  (un `tsvector` para búsquedas de textos completos).

Se hizo así pensando en lograr rapidez al buscar y al presentar el listado de casos.

La vista se refresca cada vez que se crea, edita o elimina un caso (y si no existe también al presentar el índice), sin embargo justamente por eso son demoradas las operaciones de edición. 

Cuando la cantidad de casos es 40.000 el refresco de la vista toma más de 15 segundos.

# 2. Experimentación con `REFRESH CONCURRENTLY`

Se experimentó con una opción reciente de PostgreSQL para refrescar vistas materializadas:
`REFRESH CONCURRENTLY MATERIALIZED VIEW`.

Al hacerlo así el refresco toma más de 60 segundos, la ventaja es que no bloquea la vista y pueden ejecutarse consultas de sólo lectura concurrentemente.

Está documentado que si se ejecutan dos refrescos a vistas de manera simultanea el tiempo de ejecución de ambas aumenta radicalmente.

# 3. Refresco manual o periodico cuando son más de 10.000 casos

Aunque se optimizó la consulta de sivel2_gen_conscaso, toma tiempo cuando son bastantes casos, por eso se experimenta mantener refresco automática después de creación, actualización y eliminación para menos de 10.000 caso, pero para más debe hacerse manualmente o mediante tarea cron.

Se agrega verificación que no esté corriendo otro REFRESH antes de ejecutar.
En el caso del menú, si hay otro REFRESH corriendo presenta el problema al usuario.
En el caso de la tarea cron, espera hasta que no haya REFRESH en lista de procesos y ejecuta el refresco entonces.
