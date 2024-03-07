Este documento muestra, a grandes rasgos, como se modificó la instalación de Debian base con el fin de crear una distribución diferente.

# Herramientas usadas
Para la creación del sistema operativo, se uso el software Penguins' Eggs. Penguins' Eggs es un conjunto de herramientas que sirve para facilitar la creación de una iso de una distribución GNU/Linux. 

Para los programas instalados por defecto por el sistema, simplemente se usaron programas disponibles en el repositorio de Debian, sumado al software creado para este proyecto específico. 

Además se eliminó una determinada cantidad de software que me pareció innecesaria, y se hicieron muchos ajustes a la GUI para que sea más similar a Windows.  

# Modificación de una distribución
Siguiendo el enfoque de usar Penguins' Eggs como el "motor" de los cambios de la distribución, la idea es cambiar la configuración por defecto de la GUI del sistema operativo, para que sea más amigable con el usuario novato. Para eso, simplemente se modificó el contenido del directorio `/etc/skel`. 

El directorio `/etc/skel` es un directorio que cuenta con las configuraciones por defecto de los nuevos usuarios del sistema operativo. Esto es: cada vez que se crea un usuario, el directorio `$HOME` del sistema operativo va a ser un clon del directorio `/etc/skel`. Podría verse este directorio como un esqueleto (un SKELeton) de la configuración para cada usuario nuevo. 

Luego, teniendo en cuenta que la distribución usa XFCE4 como entorno gráfico, simplemente se copió el contenido de `~/.config/xfce4` en `/etc/skel/.config/xfce4`.

Luego, se modificó la visualización de LightDM, instalando y usando el programa `lightdm-settings`, se editó el archivo `/etc/os-release`, se hicieron configuraciones y ajustes mínimos, y se procedió a crear el archivo `.iso`.  

# Creación de un ISO instalable
Los siguientes son los pasos para crear el sistema actual en una ISO instalable (Válido para: Debian, Ubuntu, Arch y Manjaro)

Primero, instalar curl

```
sudo apt install curl
```

Instalar la clave del repositorio de `penguins-eggs`

```
curl -fsSL https://pieroproietti.github.io/penguins-eggs-ppa/KEY.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/penguins-eggs.gpg
```

Configurar el paquete

```
echo "deb [arch=$(dpkg --print-architecture)] https://pieroproietti.github.io/penguins-eggs-ppa ./" | sudo tee /etc/apt/sources.list.d/penguins-eggs.list > /dev/null
```

Actualizar la lista de repositorios

```
sudo apt update
```

Instalar `eggs`

```
sudo apt install eggs
```

Instalar calamares

```
sudo eggs calamares --install
```
Luego, calamares va a estar instalado automáticamente en la distribución que se quiere crear. 

Instalar Grub-efi

```
sudo apt install grub-efi-amd64
```

> Se puede cambiar el user y el password del live ISO, el huso horario, y más cosas editando el archivo /etc/penguins-eggs.d/eggs.yaml con un editor de texto.

Para crear un live CD (ISO) en el sistema SIN datos de usuario, usar el comando:
```
sudo eggs produce --basename <NOMBRE> --standard
```
De esta manera, se crea una ISO instalable con todos los programas instalados actualmente en el sistema. La idea es que los "snapshots" del sistema operativo son __huevos__, mientras que el directorio que almacena los huevos es, claramente, un __nido__. Con el siguiente comando:
```
sudo eggs kill
```
se elimina el nido por completo. 

___
# Documentación
- [Penguins' Eggs User Guide](https://penguins-eggs.net/docs/Tutorial/eggs-users-guide)
- [GitHub - Penguins' Eggs](https://github.com/pieroproietti/penguins-eggs)