UNS-Pacman es un administrador de paquetes pensado para DistroUNS. Apunta a la administración de programas utilizados en las carreras del DCIC. 

# Uso
UNS-Pacman se ejecuta o bien haciendo doble click en el icono del escritorio, o ejecutando
```
uns-pacman
```
en la consola.

Al ejecutarlo se va a abrir una ventana con una lista de programas
![imagen](https://github.com/Laureanodeluca/proyecto-final-UNS/assets/41490085/1a5ba191-a31a-48ce-8ba7-4d621889b250)

Por defecto, los programas vienen ordenados de acuerdo al primer año en el que se usa. Es decir, los programas que se usan en primero aparecen antes que los que se usan en segundo, etcétera. Además, los programas que no se usan necesariamente en la universidad, aparecen arriba del todo. 

Si se hace doble click en ese programa, o si se lo selecciona y se aprieta el botón "Seleccionar", se abre una ventana de diálogo. Si el programa no está instalado, la ventana de diálogo tendrá dos botones: "Instalar" y "Cancelar".

<p align="center">

<img src="https://github.com/Laureanodeluca/proyecto-final-UNS/assets/41490085/4ee607b1-05ef-4647-829f-70fd2fd59789">

</p>

Si el programa está instalado, se abre una ventana de diálogo con dos botones: "Desinstalar" y "Cancelar"

<p align="center">

<img src="https://github.com/Laureanodeluca/proyecto-final-UNS/assets/41490085/2212fd36-c039-4bad-bb95-5324598b8626">

</p>

Si se pulsa "Instalar", se procede a instalar el programa seleccionado. Si se pulsa "Desinstalar", se procede a desinstalar el programa seleccionado. Si se pulsa "Cancelar", se vuelve a la ventana anterior. 

## Chequeo de versión
Si se ejecuta el siguiente comando en la consola
```
uns-pacman --version
```
se imprime por consola la versión de UNS-Pacman instalada. 

Además, automáticamente, al abrir UNS-Pacman, el programa chequea si se lanzó una versión más nueva que la que se tiene instalada. Si ese es el caso, entonces se muestra un cuadro de diálogo preguntando si se quiere actualizar a la versión más nueva. 

Si se presiona "Aceptar", iniciará la descarga de la versión más nueva y se procederá a instalarla. Será necesario reiniciar UNS-Pacman para ver los cambios. 

# Soporte
En el siguientes cuadro está el software necesario en la carrera y el soporte por parte del proyecto (es decir, si está presente en UNS-Pacman)

## Ingeniería en Sistemas de Información
| Año | Software | Materia | Instalación | Desinstalación | Detalles |
| :---: | :--------: | :-------: | :------: | :-----: | :-----: | 
| 1° | Lazarus | RPA | ✔️ | ✔️ | |
| 1° | BlueJ | IPOO | ✔️ | ✔️ | |
| 1° | Java | IPOO | ✔️ | ✔️ | | 
| 2° | Eclipse | Estructuras de Datos, TDP | ✔️ | ✔️ | |
| 2° | StarUML | Modelos de Software | ✔️ | ✔️ | |
| 2° | Infostat | Estadística | ✔️ | ✔️ | _Usa Wine._ |
| 2° | CodeBlocks | Orga | ✔️ | ✔️ | |
| 3° | Logisim | Arquitectura de Computadoras | ✔️ | ✔️ | |
| 3° | Swi-Prolog | Lógica | ✔️ | ✔️ | |
| 3° | MySQL | Bases de Datos | ✔️ | ✔️ | |
| 3° | Alloy | Métodos Formales | ✔️ | ✔️ | |
| 3° | VirtualBox | Sistemas Operativos | ✔️ | ✔️ | |
| 4° | Android Studio | Arqui y Diseño | ✔️ | ✔️ | |
| 4° | IntelliJ IDEA | Arqui y Diseño | ✔️ | ✔️ | |
| 4° | Jira | Arqui y Diseño | ❌ | ❌ | _Imposible de automatizar_ |
| 4° | Kotlin | Arqui y Diseño | ✔️ | ✔️ | |
| 4° | Visual Studio Code | IAWeb | ✔️ | ✔️ | |
| 4° | NPM | IAWeb | ✔️ | ✔️ | |
| 4° | React | IAWeb | ✔️ | ✔️ | _No es necesario instalar, se  usa NPM_ |
| 4° | Vue | IAWeb | ✔️ | ✔️ | _No es necesario instalar, se usa NPM_ |
| 4° | PHP | IAWeb | ✔️ | ✔️ | |
| 4° | PostgreSQL | IAWeb | ✔️ | ✔️ | |
| 4° | NodeJS | IAWeb | ✔️ | ✔️ | _Se instala al instalar npm_ |
| 4° | Postman | IAWeb, VyVS | ✔️ | ✔️ | |
| 4° | ProjectLibre | PSS | ✔️ | ✔️ | |
| 4° | PMD | VyVS | ✔️ | ✔️ | |
| 4° | SonarQube | VyVS | ❌ | ❌ | _Imposible de automatizar_ |
| 4° | Selenium IDE / WebDriver | VyVS | ✔️ | ✔️ | _Es una extensión de Google Chrome_ |
| 4° | TAPIR | VyVS | ✔️ | ✔️ | _Es una extensión de Eclipse_ |
| 4° | Jenkins | VyVS | ✔️ | ✔️ | |
| 4° | Newman | VyVS | ✔️ | ✔️ | _No es necesario instalar, se usa NPM_ |
| 5° | Arduino IDE | Física II | ✔️ | ✔️ | |

## Programas extra
Soporte para programas que no son estrictamente necesarios en ninguna materia, pero son útiles.

| Nombre | Instalación | Desinstalación |
| :----: | :---------: | :------------: |
| Google Chrome | ✔️ | ✔️ |
| GitHub Desktop | ✔️ | ✔️ |
| Discord | ✔️ | ✔️ |

## ¿Funcionará en mi distribución?
UNS-Pacman está diseñado usando el gestor de paquetes [APT](https://en.wikipedia.org/wiki/APT_(software)). No utiliza ningún software en particular que no exista en otras distribuciones, por lo que si se tiene instalada alguna distribución basada en Debian, seguramente funcione. 