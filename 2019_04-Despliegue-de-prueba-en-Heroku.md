(Posiblemente desacutalizado pues la plataforma donde recomendamos desplegarlo es la [nube  de Pasos de Jesús](https://defensor.info) o en servidores locales sobre [adJ](https://aprendiendo.pasosdeJesus.org))

[![heroku](https://www.herokucdn.com/deploy/button.svg)](http://sivel2.herokuapp.com)

Para tener menos de 10000 registros en base de datos se han eliminado ciudades
de Colombia y Venezuela. Podrá ver departamentos/estados y municipios.

Los anexos son volatiles pues tuvieron que ubicarse en ```/tmp/``` (que se
borra con periodicidad).

En tiempo de ejecución el uso de heroku se detecta en
```config/initializers/sivel2_gen``` usando una variable de entorno
--que cambia de un despliegue a otro y que debe examinarse con
```sh
        heroku config
```
Para que heroku solo instale las gemas de producción:
```sh
        heroku config:set BUNDLE_WITHOUT="development:test"
```

Otras labores tipicas son:
* Para iniciar interfaz Postgresql: ```heroku pg:psql```
* Para ejecutar migraciones faltantes: ```heroku run rake db:migrate```
* Para examinar configuración ```heroku config``` que entre otras mostrará URL
  y nombre de la base de datos.
* Heroku usa base de datos de manera diferente, para volver a inicializar
  base de datos (cuyo nombre se ve con ```heroku config```):
  ```heroku pg:reset nombrebase```
