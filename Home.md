# SetupParrot
## Step 1 - Instalando Bspwm y Sxhkd
1. En resumen, primeramente ejecutaremos el siguiente comando:
> - `sudo apt install build-essential git vim xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libasound2-dev libxcb-xtest0-dev libxcb-shape0-dev`

2. Posteriormente, aplicaremos una actualización del sistema con el comando ‘apt update‘. Acto seguido, tenéis que dirigiros a la carpeta de descargas de vuestro equipo y descargar los proyectos ‘bswpm‘ y ‘sxhkd‘ con los siguientes comandos:
> - `git clone https://github.com/baskerville/bspwm.git`
> - `git clone https://github.com/baskerville/sxhkd.git`

3. Para instalar cada uno de estos, lo que debéis hacer es meteros en ambos directorios por separado y ejecutar los comandos ‘make‘ y ‘sudo make install‘.

4. Finalmente, instalaremos ‘bspwm‘. 
> * ‘sudo apt install bspwm‘.

## Step 2 - Configurando el Sxhkd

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

6.- Creamos la carpeta `.config/bspwm/scripts/` creamos el archivo `~/.config/bspwm/scripts/bspwm_resize`, y agregamos las siguientes configuraciones.
> * `mkdir -p ~/.config/bspwm/scripts`
> * [Configuraciones bspwm_resize](https://github.com/alexandergrg/SetupParrot/blob/main/bspwm_resize)

7.- Asignamos permisos de ejecución.
> * `chmod +x ~/.config/bspwm/scripts/bspwm_resize`

8.- Instalación de la Polybar
> * `sudo apt install polybar -y`

## Step 3 - Instalación de la Polybar

1.- Instalar una serie de dependencias previas a la instalación de la Polybar
> * `sudo apt install cmake cmake-data pkg-config python3-sphinx libcairo2-dev libxcb1-dev libxcb-util0-dev libxcb-randr0-dev libxcb-composite0-dev python3-xcbgen xcb-proto libxcb-image0-dev libxcb-ewmh-dev libxcb-icccm4-dev libxcb-xkb-dev libxcb-xrm-dev libxcb-cursor-dev libasound2-dev libpulse-dev libjsoncpp-dev libmpdclient-dev libuv1-dev libnl-genl-3-dev -y`

2.- Posteriormente, debes clonar en la carpeta de descargas el repositorio de la polybar: 
> * `git clone --recursive https://github.com/polybar/polybar`

3.- Una vez hecho, ingresamos a la carpeta creada `polybar` resultante de haber clonado previamente el repositorio y ejecutar los siguientes comandos:
> * `mkdir build`
> * `cd build`
> * `cmake ..`
> * `make -j$(nproc)`
> * `sudo make install`