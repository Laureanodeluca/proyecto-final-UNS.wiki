Zenity es una herramienta que permite darle una GUI a los scripts de Bash. Permite crear ventanas de dialogo más o menos interactivas únicamente usando scripts en bash. Zenity es un proyecto que está un poco abandonado, por lo que se creó un fork del mismo llamado __Yad__. En este proyecto, la GUI del instalador de paquetes es realizado con Yad y Zenity en conjunto.

## Zenity
### Instalación
Se instala mediante `apt`, pero suele estar instalado en la mayoría de las distribuciones por defecto.

```
sudo apt install zenity
```

### Ventanas de diálogo
#### Ventanas de información
Para crear una ventana de información se usa el parámetro `--info`. Por ejemplo:
```
zenity --info \
       --title="Título" \
       --height=300 \
       --width=250 \
       --text="Mensaje"
```
#### Ventanas de error
Para crear una ventana de error se usa el parámetro `--error`. Por ejemplo:
```
zenity --error \
       --title="Título"
       --height=300 \
       --width=250 \
       --text="Mensaje"
```
#### Ventana de advertencia
Para crear una ventana de advertencia , usar el parámetro `--warning`. Por ejemplo:
```
zenity --warning \
       --title="Título` \
       --height=300 \
       --width=250 \
       --text="Mensaje"
```
### Diálogo de pregunta
Para crear una ventana de diálogo que le consulte al usuario por si o no, usar el parámetro `--question`: 

```
zenity --question \
       --title="Título"
       --Text="Ingrese sí o no.
ans=$?
if [ $ans -eq 0 ]; then
       echo "Presionado: Si"
else
       echo "Presionado: No"
fi
```

### Diálogo de entrada de datos
Para crear una ventana de diálogo con un prompt para que el usuario ingrese información, usar el parámetro `--entry`:

```
nombre=$(zenity --entry \
                --title="Título" \
                --ok-label="Aceptar" \
                --cancel-label="Cancelar" \
                --text="¿Cuál es su nombre?"
ans=$?
if [ ans -eq 0 ]
then
        echo "Su nombre es ${nombre}"
else
        echo "Cancelado."
fi
```
### Dialogo de entrada de contraseñas
Funciona exactamente igual al diálogo de entrada de datos, pero se usa con el parámetro `--password`:
```
password=$(zenity --password \
                --title="Título" \
                --ok-label="Aceptar" \
                --cancel-label="Cancelar" \
                --text="Ingresar contraseña"
ans=$?
if [ ans -eq 0 ]
then
        echo "Su contraseña es ${password}"
else
        echo "Cancelado."
fi
```
### Listas
Para crear una lista, se usa el parámetro `--list`. Hay diferentes tipos de lista, se pueden usar **radio buttons**, **checkboxes** o simplemente una lista común y corriente. Por ejemplo:
```
componente=$(zenity --list \
                    --title="https://atareao.es" \
                    --height=200 \
                    --width=100 \
                    --ok-label="Aceptar" \
                    --cancel-label="Cancelar" \
                    --text="Selecciona un componente para tu pizza:" \
                    --radiolist \
                    --column="" \
                    --column="Componente" \
                    1 "Jamón" 2 "Queso" 3 "Huevo")
ans=$?
if [ $ans -eq 0 ]
then
    echo "Has elegido: ${componente}"
else
    echo "No has elegido ningún componente"
fi
```
Notar que esa lista tiene un parámetro llamado `--radiolist`. Es una lista con radio buttons. Se ve algo así:

<p align="center">
<img src="https://atareao.es/wp-content/uploads/2020/08/ejemplo_07-300x243.png" alt="Ejemplo de lista de radio button">
</p>

Para usar un checklist, se puede usar `--checklist`. 

<p align="center">
<img src="https://github.com/Laureanodeluca/proyecto-final-UNS/assets/41490085/53d73381-504c-44a7-bafe-e2260bfd35da" alt="Ejemplo de lista de checkboxes">
</p>

Si se quiere que sea simplemente una lista, no usar ningún parámetro.

### Selección de archivos
Para crear una ventana de diálogo que solicite seleccionar un archivo, usar el parámetro `--file-selection`:
```
archivo=$(zenity --file-selection \
                 --title="https://atareao.es" \
                 --height=200 \
                 --width=100 \
                 --text="Selecciona un archivo:" \
                 --file-filter="scripts | *.sh")
ans=$?
if [ $ans -eq 0 ]
then
    echo "Has elegido este archivo: ${archivo}"
else
    echo "No has elegido ningún archivo"
fi
```
<p align="center">
<img src="https://atareao.es/wp-content/uploads/2020/08/ejemplo_09-300x238.png" alt="Ejemplo de selección de archivos">
</p>

Si simplemente se quiere seleccionar un directorio, usar el parámetro `--directory`.

### Selección de colores
Para seleccionar un color, se usa el parámetro `--color-selection`. 
```
color=$(zenity --color-selection \
               --title="https://atareao.es" \
               --height=200 \
               --width=100 \
               --text="Selecciona un color:")
ans=$?
if [ $ans -eq 0 ]
then
    echo "Has elegido este color: ${color}"
else
    echo "No has elegido ningún color"
fi
```
<p align="center">
<img src="https://atareao.es/wp-content/uploads/2020/08/ejemplo_11-289x300.png" alt="Seleccionador de colores">
</p>

Si se quiere simplemente mostrar una paleta de colores, usar la opción `--show-palette`

<p align="center">
<img src="https://atareao.es/wp-content/uploads/2020/08/ejemplo_12-300x186.png" alt="Paleta de colores">
</p>

### Barra de progreso

Para la barra de progreso, usar la opción `--progress`. 

```
(
sleep 1
echo "10"
echo "# Paso 1"; sleep 1
echo "20"
echo "# Paso 2"; sleep 1
echo "30"
echo "# Paso 3"; sleep 1
echo "50"
echo "# Paso 4"; sleep 1
echo "70"
echo "# Paso 5"; sleep 1
echo "90"
echo "# Terminado"
echo "100"
) |
zenity --progress \
  --title="https://atareao.es" \
  --text="Iniciando el proceso" \
  --percentage=0

if [ "$?" = -1 ] ; then
        zenity --error \
          --text="Update canceled."
fi
```
<p align="center">
<img src="https://atareao.es/wp-content/uploads/2020/08/ejemplo_13.png" alt="Paleta de colores">
</p>

## Yad
Yad no suele venir instalado en todas las distribuciones, pero se puede instalar con el siguiente comando:
```
sudo apt install yad
```
Las ventanas que pueden crearse con Yad son las que se pueden crear con Zenity, y algunas más. Son demasiadas para poner en este documento, pero [la documentación oficial de Yad](https://yad-guide.ingk.se/) tiene una guía completa, detallada y ordenada sobre las diferentes ventanas que se pueden crear. 

## Documentación
- [Documentación oficial de Zenity](https://help.gnome.org/users/zenity/stable/)
- [Zenity en Atareao](https://atareao.es/tutorial/dialogos-para-scripts/zenity-dialogos-para-gnome-cinnamon-mate/)
- [Documentación oficial de Yad](https://yad-guide.ingk.se/)