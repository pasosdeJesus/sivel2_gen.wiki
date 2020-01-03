Hasta la vesión 2.0b10 el listado de casos se implementó sobre la vista materializada
`sivel2_gen_conscaso` que emplea la vista `sivel2_gen_conscaso1` la cual hace los SELECT y conversiones necesarias para generar las columnas:
`caso_id`, `fecha`, `memo`, `ubicaciones`, `victimas`, `presponsables`, `tipificacion` y `q`  (un `tsvector` para búsquedas de textos completos).

Se hizo así pensando en presentar rápido el listado de casos y en lograr búsquedas rápidas.

La vista se refresca cada vez que se guarda un caso, sin embargo justamente por eso es demorado guardar. Cuando la cantidad de casos es 40.000 el refresco de la vista toma más de 15 segundos.



