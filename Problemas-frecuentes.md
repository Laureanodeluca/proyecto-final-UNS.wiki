Este archivo contiene algunos problemas que pude detectar y son frecuentes en la instalación de DistroUNS. Idealmente, son problemas que se van a parchear a futuro, pero que sigo trabajando en eso.

# Usuario y Contraseña del LiveCD
El LiveCD fue creado con las siguientes credenciales:

- Usuario: `dcic`
- Password: `dcic`

El usuario tiene permisos de sudo. Además, las credenciales del usuario root son:

- Usuario: `root`
- Password: `dcic`

# No inicia el entorno gráfico

> Aclaración: Este error ya fue solucionado, no debería ocurrir más. Cualquier problema, contactarme. Dejo los pasos acá abajo por las dudas.

Si se inserta el puerto USB en la computadora, y al bootear DistroUNS se queda en una pantalla negra, lo más probable es que hubo problemas con el administrador de ventanas Xorg. Noté que esto puede pasar en computadoras con gráficos duales (lo probé con gráficos Intel/Nvidia), en particular, con el método de aceleración.

## Solución 1 (fácil)
Iniciar el sistema operativo en modo seguro. Suele iniciar, pero en una resolución estándar. 

## Solución 2 (here be dragons)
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

Si esa configuración no funciona, directamente eliminar la aceleración

```
Section "Device"
    Identifier    "Intel Graphics"
    Driver        "intel"
    Option        "NoAccel" "True"
EndSection
```

Estoy trabajando en una solución a este problema. Es posible que hayan dos releases: Una iso para la gente con gráficos Intel y otra para la gente con los demás gráficos. También es posible crear un script en `init.d` que se fije si hubo problemas con iniciar xserver, y si los hubo, copia esa configuración e intenta de nuevo.