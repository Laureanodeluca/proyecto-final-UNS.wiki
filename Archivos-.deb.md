Pasos para crear un archivo instalable .deb

Crear el directorio de trabajo:
```
mkdir ~/deb-build
```
Entrar en ese directorio
```
cd ~/deb-build
```
Crear el directorio de Debian
```
mkdir DEBIAN
```
Crear un archivo de control de Debian
```
touch DEBIAN/control
```
En este archivo van los datos del control del paquete a crear. Lo mínimo que debe tener el archivo de control es:
```
Package: [NOMBRE DEL PAQUETE]
Version: [VERSION DEL PAQUETE]
Maintainer: [NOMBRE DEL ADMINISTRADOR DEL PAQUETE]
```
Hay muchos campos más, que se pueden ver en la [documentación oficial de Debian](https://www.debian.org/doc/debian-policy/ch-controlfields.html).

Poner los archivos del programa donde deberían estar instalados en la computadora. Es decir, supongamos que queremos poner el archivo `main.sh` en el directorio /opt/main.sh en la computadora. Luego, se tendría que crear el siguiente directorio: 
```
mkdir ~/deb-build/opt/
```
Y luego mover (o copiar) el/los archivo/s ejecutable/s dentro del directorio.
```
cp main.sh ~/deb-build/opt/main.sh
```
Luego, al finalizar la instalación, el archivo main.sh debería estar ahi. 

> **NOTA**: Existen cuatro archivos: `postinst`, `preinst`, `postrm`, `prerm` que, como su nombre indica son archivos post y pre instalación y desinstalación. Se ejecutan antes o después de la instalación o desinstalación del programa. Estos archivos, si se quiere usarlos, se deben crear dentro del directorio `DEBIAN`. 

Pararse dentro del directorio base de la instalación del paquete
```
cd ~/deb-build
```
Hacer un build del paquete
```
sudo dpkg --build . .
```
> **NOTA**: Se puede formatear el nombre del .deb final, pero se escapa de la guía rápida que estoy escribiendo.

Luego del último comando, ya fue creado el archivo .deb. Para instalar:
```
sudo apt install -f [ARCHIVO].deb
```
Donde archivo es el camino absoluto del archivo .deb.
___

Fuentes:
- [Debian - Control fields](https://www.debian.org/doc/debian-policy/ch-controlfields.html)
- [Internalpointers - Building deb packages: a practical guide](https://www.internalpointers.com/post/build-binary-deb-package-practical-guide)