Ingresar al directorio del sitio y ejecutar:
```../../bin/pgdump.sh```
Sacar copia del volcado que genera (verá el nombre cuando ejecute la orden anterior), por ejemplo:

```cp /var/www/resbase/miorg-dump-Wed.sql-s /var/www/resbase/miorg-dump-Wed-migra.sql```

Clonar o copiar SIVeL2 en un directorio usable por el servidor web, por ejemplo
```
cd ~/tmp/
git clone https://github.com/pasosdeJesus/sivel2
cd /var/www/htdocs/sivel2_miorg
cp ~/tmp/sivel2/* .
git pull
```
Configurar, por ejemplo si desde el web se verá en miorg/sivel2:

Editar config/initializers/punto_montaje.rb
```
Sivel2::Application.config.relative_url_root = '/miorg/sivel2'
Sivel2::Application.config.assets.prefix = '/miorg/sivel2'
```
Editar ```config/routes.rb``` y continuación de 
```Rails.application.routes.draw do``` agregar:
```
  scope 'amovi/sivel2' do
```
Y al final antes del primer ```mount```, agregar
```
  end
```

Cambiar los ```mount``` para que en lugar de ```"/"``` digan ```"miorg/sivel2"```


Editar ```config/application.rb```
```
config.relative_url_root = "/miorg/sivel2"
```


