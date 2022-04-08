Un disco duro virtual de 2.3GB para VirtualBox (o qemu) está disponible en http://adj.pasosdejesus.org/pub/AprendiendoDeJesus/adJ64-rubymin.vdi

Puede crear una máquina virtual con VirtualBox (o qemu) con al menos 1G en RAM y 1 procesador y ese disco para lograr lanzar sivel2 en modo desarrollo.

# Detalles del contenido del disco duro virtual 

* Sistema operativo: adJ/OpenBSD 6.4 ver operacíon básica en http://pasosdejesus.github.io/basico_adJ/
  * Sólo tiene la cuenta de usuario `servidor` con clave `servidor`, la cual pertenece al grupo `wheel` (administradores) y está configurada para dar ordenes como administrador usando `doas`

* Configuración de red: 
  * `dhcp` configurado en `/etc/hostname.em0`

* Escritorio gráfico:
  * `fluxbox` 

* Terminal
  * `xterm` que recomendamos usar con `tmux` 

* Base de datos: PostgreSQL 11.2 
  * Tiene datos en `/var/postgresql/data` y conexión (socket) en `/var/www/var/run/postgresql`
  * El usuario PostgreSQL administrador es `postgres`, la clave del mismo está en el archivo `/var/postgresql/.pgpass` y para evitar que la pregunte en operaciones administrativas se recomienda hacerlas desde la cuenta de sistema operativo `_postgresql`. Por ejemplo para crear un usuario PostgreSQL:
    ```
    doas su - _postgresql
    createuser -h /var/www/var/run/postgresql -U postgres  -s nuevousuario
    ```
  * Se ha creado el superusuario PostgreSQL `sipdes` con clave `sipdes`
  * Se ha creado la base de datos `sivel2gen_des` donde opera versión de desarrollo de SIVeL2

* Lenguaje: ruby 2.6.1 configurado de acuerdo a <http://pasosdejesus.github.io/usuario_adJ/conf-programas.html#ruby>

* Marco de desarrollo: Rails 5.2.3   Ver su documentación en https://guides.rubyonrails.org/

* SIVeL2: Rama master de lo que será 2.0b9 clonada de <https://github.com/pasosdeJesus/sivel2.git> 
  * Ubicada en `/var/www/htdocs/sivel2`
  * Configurada para usar e instalar gemas en `/var/www/bundler/ruby/2.6`

Para que pueda ver en el navegador de su equipo anfitrión la aplicación corriendo se recomienda:
* Configurar la tarjeta de red de VirtualBox en modo `Adaptador puente` para que el sistema tome la configuración de su red interna (toma cambios de red  con `doas sh /etc/netstart`).  
* Ver la IP de su red interna que le fue asignada con `ifconfig`
* Si inica el servidor de desarrollo de SIVeL 2 con:
  ```
  cd /var/www/htdocs/sivel2
  bin/rails s -p 3000 -b 0.0.0.0
  ```
* Vea la aplicación corriendo  en el navegador de la máquina anfitrion remplazando por la IP en la red interna con un URL de la forma <http://192.168.0.105:3000/sivel2/>

Para desarrollar se recomienda emplear `ssh` para conectarse a la máquina virtual y poder copiar y pegar con facilidad así como transmitir información por `scp`.

# Ampliar disco duro

Dado que un disco de 2.3G es apenas suficiente para permitir lo descrito aquí, para realizar más operaciones, necesitará un disco duro más grande. A continuación presentamos como puede incrementar el tamaño del disco virtual a partir de instrucciones de https://www.techrepublic.com/article/how-to-resize-a-virtualbox-vm-from-the-command-line/:

* Detenga la máquina virtual
* Amplie el tamaño del disco duro virtual. Desde la terminal en la carpeta donde VirtualBox lo usa ejecute:
  ```
  VBoxManage modifyhd adJ64-rubymin.vdi --resize 15000
  ```
* Amplie el tamaño del sistema de archivos. 
  * Arranque la máquina virtual y en el aviso `boot>` ingrese a un kernel que permite instalar/actualizar/redimensionar con `boot bsd.rd`
  * Este kernel presentará el aviso `(I)nstall, (U)pgrade, (A)utoinstall or (S)hell`.  Presione `s` y Retorno.
  * Aumente el tamaño de la partición donde está el sistema con `fdisk -e /dev/rwd0c`. La geometria antes de aumentarlo era 645/128/63  (cilindros/cabezas por cilindro/sectores de 512 bytes por cabeza) después del cambio a 15000G  reportará 3809/128/63.  
![pantallazo fdisk](https://github.com/pasosdeJesus/sivel2/raw/master/doc/imagenes/fdisk-aumenta.png)
      * Edite la partición 3 con `e 3`, 
      * como `Partion id` mantenga `A6`, 
      * edite en modo CHS, deje los valores iniciales iguales, deje en los máximos posibles los valores finales.
      * Guarde cambios y salga con `w` y después con `q`
  * Edite subparticiones OpenBSD con `disklabel -E /dev/rwd0c`
![pantallazo disklabel cuando se amplia](https://github.com/pasosdeJesus/sivel2/raw/master/doc/imagenes/disklabel-amplia.png)
    * Como la subpartición `a` esta al comienzo, borre la partición `b` usada como área de intercambio con `d b`
    * Cambie fronteras manejadas por `disklabel` con `b,` deje el mismo sector inicial, pero como sector final ponga `*` para que use todo el disco. Guarde con `w`
    * Cambie el tamaño de la partición `a` con `c a`.  Ponga suficientes sectores de los disponibles dejando solo unos cuantos para el área de intercambio, por ejemplo 30000000 para que queden 719936 para el área de intercambio
    * Agregue una subpartición de intercambio al final con `a b` dejando los valores por omisión.
    * guarde con `w` y Retorno, salga con `q` y Retorno.
  * Expanda el sistema de archivos con 
    ```
    growfs /dev/wd0a
    ```
  * Reinicie con `reboot`, al arrancar ya debe contar con 14G como verá con `df -h`

Otra opción es que descargue el disco ampliado (que es un vdi dinámico por lo que la descarga es de sólo 2.6GB) de <http://adj.pasosdejesus.org/pub/AprendiendoDeJesus/adJ64-rubymin-15G.vdi>