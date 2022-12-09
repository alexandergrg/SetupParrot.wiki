# SetupParrot
## Step 1
### Instalando Bspwm y Sxhkd
1. En resumen, primeramente ejecutaremos el siguiente comando:

> - `apt install build-essential git vim xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libasound2-dev libxcb-xtest0-dev libxcb-shape0-dev`

2. Posteriormente, aplicaremos una actualización del sistema con el comando ‘apt update‘. Acto seguido, tenéis que dirigiros a la carpeta de descargas de vuestro equipo y descargar los proyectos ‘bswpm‘ y ‘sxhkd‘ con los siguientes comandos:

> - `git clone https://github.com/baskerville/bspwm.git`
> - `git clone https://github.com/baskerville/sxhkd.git`

3. Para instalar cada uno de estos, lo que debéis hacer es meteros en ambos directorios por separado y ejecutar los comandos ‘make‘ y ‘sudo make install‘.

4. Finalmente, instalaremos ‘bspwm‘ con el comando ‘sudo apt install bspwm‘.

## Step 2 
### Configurando el Sxhkd

1. Creamos los directorios bspwm y sxhkd, esto se debe ejecutar con el usuario no privilegiado

> - `mkdir -p ~/.config/bspwm`
> - `mkdir -p ~/.config/sxhkd`

2. Copiamos los archivos de `bspwmrc `y `sxhkdrc `de la ruta `~/Downloads/bspwm/examples/`

> * `cp ~/Downloads/bspwm/examples/bspwmrc ~/.config/bspwm`
> * `cp ~/Downloads/bspwm/examples/sxhkdrc ~/.config/sxhkd`

3. Dar permisos de ejecución al archivo `bspwmrc`

> * `chmod +x ~/.config/bspwm/bspwmrc`

4. Modificar el archivo `~/.config/sxhkd/sxhkdrc` y verificar que se mantenga las configuraciones del siguiente link:

> * [Configuraciones sxhkdrc](https://github.com/alexandergrg/SetupParrot/blob/main/sxhkdrc)

5.- Instalamos kitty 

> * `sudo apt install kitty -y`

Para que lo tengáis más accesible, por aquí os comparto el archivo de configuración ‘sxhkdrc‘ que hemos toqueteado para esta clase:

https://hack4u.io/wp-content/uploads/2022/09/sxhkdrc.txt
Asimismo, por aquí os comparto el script ‘bspwm_resize‘:

https://hack4u.io/wp-content/uploads/2022/09/bspwm_resize.txt
Acordaros de quitar la extensión ‘.txt‘ una vez lo depositéis en vuestra máquina de Parrot.

