Este archivo contiene algunos problemas que pude detectar y son frecuentes en la instalación de DistroUNS. Idealmente, son problemas que se van a parchear a futuro, pero que sigo trabajando en eso.

# Usuario y Contraseña del LiveCD
El LiveCD fue creado con las siguientes credenciales:

- Usuario: `dcic`
- Password: `dcic`

El usuario tiene permisos de sudo. Además, las credenciales del usuario root son:

- Usuario: `root`
- Password: `dcic`

# Boot Loop: El SO no arranca (ni siquiera como LiveCD)
Si se inserta el puerto USB en la computadora, y al bootear DistroUNS se queda en una pantalla negra, lo más probable es que hubo problemas con el administrador de ventanas X11. Noté que esto puede pasar en computadoras con gráficos duales (lo probé con gráficos Intel/Nvidia).

El problema se soluciona de la siguiente manera:

Entrar a TTY 1 apretando `ctrl`+`alt`+`F1` (Si se está en una notebook, es posible que también se tenga que apretar la tecla `fn`). 

Luego, crear el archivo de configuración de drivers Intel

```
sudo touch /etc/X11/xorg.conf.d/20-intel.conf 
```

Abrir el archivo recién creado

```
sudo nano /etc/X11/xorg.conf.d/20-intel.conf
```

Y poner el siguiente contenido en el

```
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "AccelMethod"     "uxa"
EndSection
```

Guardar el archivo y salir con `ctrl`+`x`. Luego, iniciar X11 con el siguiente comando:

```
startx
```