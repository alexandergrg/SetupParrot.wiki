# SetupParrot
## Step 1 - Instalando Bspwm y Sxhkd
1. En resumen, primeramente ejecutaremos el siguiente comando:
> - `sudo apt install build-essential git vim xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libasound2-dev libxcb-xtest0-dev libxcb-shape0-dev -y`

2. Posteriormente, aplicaremos una actualización del sistema con el comando ‘apt update‘. Acto seguido, tenéis que dirigiros a la carpeta de descargas de vuestro equipo y descargar los proyectos ‘bswpm‘ y ‘sxhkd‘ con los siguientes comandos:
> - `git clone https://github.com/baskerville/bspwm.git`
> - `git clone https://github.com/baskerville/sxhkd.git`

3. Para instalar cada uno de estos, lo que debéis hacer es meteros en ambos directorios por separado y ejecutar los comandos ‘make‘ y ‘sudo make install‘.

4. Finalmente, instalaremos ‘bspwm‘. 
> * ‘sudo apt install bspwm -y‘.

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

**Nota.-** Verificar que despues de la ruta /home/, mantenga su usuario creado o logueado

5.- Instalamos kitty y locate 
> * `sudo apt install kitty -y`
> * `sudo apt install locate -y`
> * `sudo updatedb`

6.- Creamos la carpeta `.config/bspwm/scripts/` creamos el archivo `~/.config/bspwm/scripts/bspwm_resize`, y agregamos las siguientes configuraciones.
> * `mkdir -p ~/.config/bspwm/scripts`
> * [Configuraciones bspwm_resize](https://github.com/alexandergrg/SetupParrot/blob/main/bspwm_resize)

7.- Asignamos permisos de ejecución.
> * `chmod +x ~/.config/bspwm/scripts/bspwm_resize`

## Step 3 - Instalación de la Polybar

1.- Instalar una serie de dependencias previas a la instalación de la Polybar
> * `sudo apt install cmake cmake-data pkg-config python3-sphinx libcairo2-dev libxcb1-dev libxcb-util0-dev libxcb-randr0-dev libxcb-composite0-dev python3-xcbgen xcb-proto libxcb-image0-dev libxcb-ewmh-dev libxcb-icccm4-dev libxcb-xkb-dev libxcb-xrm-dev libxcb-cursor-dev libasound2-dev libpulse-dev libjsoncpp-dev libmpdclient-dev libuv1-dev libnl-genl-3-dev -y`

2.- Posteriormente, debes clonar en la carpeta de descargas el repositorio de la polybar: 
> * `git clone --recursive https://github.com/polybar/polybar`

3.- Una vez hecho, ingresamos a la carpeta creada `polybar` resultante de haber clonado previamente el repositorio y ejecutar los siguientes comandos:
> * `mkdir build`
> * `cd ~/Downloads/polybar/build`
> * `cmake ..`
> * `make -j$(nproc)`
> * `sudo make install`

## Step 4 - Instalación de Picom y retocando el sxhkdrc

1.- instalar ciertas dependencias previas:
> * `sudo apt install meson libxext-dev libxcb1-dev libxcb-damage0-dev libxcb-xfixes0-dev libxcb-shape0-dev libxcb-render-util0-dev libxcb-render0-dev libxcb-composite0-dev libxcb-image0-dev libxcb-present-dev libxcb-xinerama0-dev libpixman-1-dev libdbus-1-dev libconfig-dev libgl1-mesa-dev libpcre2-dev libevdev-dev uthash-dev libev-dev libx11-xcb-dev libxcb-glx0-dev -y`

2.- Instalar `rofi`, mediante la ejecución del siguiente comando:
> * `sudo apt install rofi -y`

3.- Posteriormente, descargamos el repositorio picom a través del siguiente comando ejecutado en la carpeta de descargas:
> * `git clone https://github.com/ibhagwan/picom.git`

4.- Una vez hecho, nos metemos en el directorio creado y ejecutamos los siguientes comandos:
> * `git submodule update --init --recursive`
> * `meson --buildtype=release . build`
> * `ninja -C build`
> * `sudo ninja -C build install`

5.- Cerrar la sesion y al volver a iniciar la sesion cambiamos el entorno de ventamas y escogemos bspwm 
![image](https://user-images.githubusercontent.com/12953259/206817992-d16e8161-9e88-4bbd-9ee9-d26eac72c641.png)

**Nota.-** al Iniciar la sesión no mostrará ningún contenido, por lo que, podemos utilizar las teclas `control + enter `, para abrir una bash.

## Step 5 - Configurando la Kitty, fuentes y Feh

1.- Vamos a descargar las fuentes por lo que vamos la ruta `/usr/local/share/fonts`
> * `cd /usr/local/share/fonts`

2.- Descargamos la fuente _Hack Nerd Fonts_ de la siguiente ruta y se guardara en al ruta de `/Downloads`
> * [Link HarhNerdFonts](https://github.com/ryanoasis/nerd-fonts/releases/download/v2.2.2/Hack.zip)

3.- Movemos el archivo de la carpeta downloads y descomprimimos
> * `sudo mv ~/Downloads/Hack.zip /usr/local/share/fonts`
> * `sudo unzip /usr/local/share/fonts/Hack.zip`
> * `sudo rm -rf /usr/local/share/fonts/Hack.zip`

4.- Vamos a configurar la kitty, creamos el directorio `~/.config/kitty`
> * `~/.config/kitty`
> * `cd ~/.config/kitty`

5.- Instalamos zsh con el siguiente comando
> * `sudo apt install zsh -y`
> * `sudo apt install zsh-autosuggestions -y`
> * `sudo apt install zsh-autocomplete -y`
> * `sudo apt install zsh-syntax-highlighting -y`

6.- Dentro dela ruta `~/.config/kitty`, creamos los archivos `kitty.conf` y color.ini
> * `touch kitty.conf color.ini`
> * [Configuración color.ini](https://github.com/alexandergrg/SetupParrot/blob/main/color.ini)
> * [Configuración kitty.conf](https://github.com/alexandergrg/SetupParrot/blob/main/kitty.conf)

7.- Descargar los archivos de kitty de ruta [Linux arm64 binary bundle](https://github.com/kovidgoyal/kitty/releases/download/v0.26.5/kitty-0.26.5-x86_64.txz), y creamos la carpeta `/opt/kitty`
> * `cd /opt`
> * `sudo mkdir kitty`
> * `sudo chown -R usuario:usuario kitty`
> * `mv ~/Downloads/kitty-0.26.5-x86_64.txz /opt/kitty`
> * `tar -xvf kitty-0.26.5-x86_64.txz`
> * `rm -rf kitty-0.26.5-x86_64.txz`

8.- Cambiamos de sesion a root con el comando `sudo -i`
> * `cp /home/usuario/.config/kitty/* /root/.config/kitty/`

9.- Instalar feh
> * `sudo apt install feh -y`

## Step 6 - Configurando Feh y desplegando la Polybar

1.- Descargamos las siguientes herramientas, para que visualizar imagenes en al consola.
> * `sudo apt install imagemagick -y`

2.- Previsualizamos la imagen que vamos utlizar de fondo, con la herramienta kitty
> * `kitty +kitten icat fondo.jpg`

3.- Agregamos la configuraciones de feh a bspwmrc para establecer inicio del fonfo.
> * `echo "feh --bg-fill /home/usuario/Desktop/fondo/fondo.jpg &" >> /home/usuario/.config/bspwm/bspwmrc`

4.- Descargamos el repositorio de [blue-sky](https://github.com/VaughnValle/blue-sky.git) en la carpeta downloads.
> * `git clone https://github.com/VaughnValle/blue-sky.git`

5.- Ingresamos a la carpeta blue-sky/polybar
> * `cd /home/usuario/Downloads/blue-sky/polybar`

6.- Copiamos los archivos de la carpeta polybar
> * `cp -r /home/usuario/Downloads/blue-sky/polybar/* ~/.config/polybar`

7.- Agregamos el archivo launch.sh, al archivo bspwmrc y copiamos las fuentes a la ruta `/usr/share/fonts/truetype`
> * `echo '~/.config/polybar/./launch.sh' >> ~/.config/bspwm/bspwmrc`
> * `sudo cp ~/Downloads/blue-sky/polybar/fonts/* /usr/share/fonts/truetype`

## Step 7 - Configurando los bordeados, las sombras y los difuminados con Picom

1.- Crear la carpeta picom y agregar el archivo picom.conf
> * `mkdir -p ~/.config/picom`
> * `touch ~/.config/picom/picom.conf` y copiar la configuración [picom.conf](https://github.com/alexandergrg/SetupParrot/blob/main/picom.conf)
> * `echo 'picom &' >> ~/.config/bspwm/bspwmrc`
> * `echo 'bspc config border_width 0' >> ~/.config/bspwm/bspwmrc` # Esta configuración quita los bordes 

## Step 8 - Configurando la ZSH e instalando Powerlevel10k

1.- Descargamos el repositorio de powerlevel10k de github, esto se debe ejecutar en la carpeta home del usuario
> * `git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k`
> * `echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc`

2.- Despues Ejecutamos zsh, con el usuario no privelegiado y configuramos el template de acuerdo a las necesidades.

3.- Dar permisos al archivo `/usr/local/zsh/site-functions/_bsp`, como usuario y grupo root
> * `chown root:root /usr/local/share/zsh/site-functions/_bspc`

4.- Creamos un enlace simbólico de la configuración `.zshrc` al usuario root
> * `ln -s -f /home/usuariologueado/.zshrc /root/.zshrc`

4.- Repetimos el paso 1 pero logueado como usuario root, y en la carpeta home, y despues repetimos el paso 2.
> * `git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k`
> * `echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc`

## Step 9 - Instalando batcat, lsd y fzf.

1.- Configurar el archivo `~/.zshrc`
> * [Configuración zshrc](https://github.com/alexandergrg/SetupParrot/blob/main/zshrc)

2.- Configurar archivo batcat
> [Github batcat](https://github.com/sharkdp/bat/releases/download/v0.22.1/bat_0.22.1_amd64.deb)

3.- Instalamos bat con el comando dpkg
> * `sudo dpkg -i ~/Downloads/bat_0.22.1_amd64.deb`

4.- Instalamos ls con el comando dpkg, descargar el archivo de la siguiente ruta [Github lsd](https://github.com/Peltoche/lsd/releases/download/0.23.1/lsd_0.23.1_amd64.deb)
> * `sudo dpkg -i ~/Downloads/lsd_0.23.1_amd64.deb`

5.- Instalación de fzf de github, esto se debe ejecutar para usuario root y el logueado
> * `git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf`
> * `~/.fzf/install`

6.- En el archivo `.config/bspwm/bspwmrc`, agrega al inicio la configuiración para java script
> * `wmname LG3D &`

## Step 9 - Configurando la Polybar

1.- Configurar el archivo de la polybar `~/.config/polybar/launch.sh`, recordar que el archivo debe tener permisos de ejecución
> * [Configuración launch.sh](https://github.com/alexandergrg/SetupParrot/blob/main/launch.sh)

2.- Configurar el archivo `~/.config/polybar/current.ini`
> * [Configuración current.ini](https://github.com/alexandergrg/SetupParrot/blob/main/current.ini)

3.- Agregamos la configuración del arvchivo `~/.config/bin/ethernet_status.sh`
> * [Config ethernet_status.sh](https://github.com/alexandergrg/SetupParrot/blob/main/ethernet_status.sh)

4.- Agregamos la configuración del archivo `~/.config/bin/hackthebox_status.sh`
> * [Configuración hackthebox_status](https://github.com/alexandergrg/SetupParrot/blob/main/hackthebox_status.sh)

## Step 10 - Creando nuevos módulos en la Polybar

1.- Configurar el archivo target_to_hack.sh
> * [Configuraciones target_to_hack](https://github.com/alexandergrg/SetupParrot/blob/main/target_to_hack.sh)

## Step 11 - Instalando plugins en la ZSH, NVChad, Neovim, i3lock-fancy

1.- Configurando el archivo workspace.ini
> * Agregar las confiraciones del archivo [Configuracion workspace.ini](https://github.com/alexandergrg/SetupParrot/blob/main/workspace.ini)

2.- Agregamos el plugin de la sudo zsh [GitHub sudo-zsh](https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/sudo/sudo.plugin.zsh)
> * Cambiamos de usuario a usuarrio root, `sudo -i`
> * `cd /usr/share ` # Ingresamos a la carpeta share
> * `mkdir zsh-sudo` # Crear la carpeta y dar permisos al usuario no logueano no root.
> * `chown s3cur1ty3c:s3cur1ty3c zsh-sudo`
> * `exit` # Salir de usuario root
> * `wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/plugins/sudo/sudo.plugin.zsh`
> * `chmod +x sudo.plugin.zsh`

3.- Actualizar la configuración de la [zshrc](https://github.com/alexandergrg/SetupParrot/blob/main/zshrc)

4.- Instalación NeoVIM, ejecutar este proceso como usuario root. `sudo su`
> * `apt remove neovim -y`
> * `apt install npm -y`
> * `npm install tree-sitter-cli@0.18.3`
> * `cd /opt`
> * [Github nvim](https://github.com/neovim/neovim/releases/download/v0.8.1/nvim-linux64.tar.gz) # Descargar paquete nvim
> * `mv /home/s3cur1ty3c/Downloads/nvim-linux64.tar.gz .`
> * `tar -xf nvim-linux64.tar.gz`
> * `rm -rf nvim-linux64.tar.gz`
> * `cd nvim-linux64/bin`
> * `./nvim --version` # Para verificar la versión y salimos de nvim

5.- Descargar nvchad de Github esto se debe ejecutar para usuario root y usuario local
> * `rm -rf ~/.config/nvim`
> * `git clone https://github.com/NvChad/NvChad ~/.config/nvim --depth 1`
> * `./nvim` # Ejecutamos ./nvim para instalar 

6.- Agregar la ruta `/opt/nvim-linux64/bin:`, en la variable $PATH, del archivo `/root/.zshrc`

7.- Configuración de i3lock-fancy, descargar [Github i3lock-fancy](https://github.com/meskarune/i3lock-fancy.git)
> * `git clone https://github.com/meskarune/i3lock-fancy.git` # en la carpeta Downloads
> * `cd i3lock-fancy`
> * `sudo make install`
> * `sudo apt install i3lock -y`
> * `sudo mv ~/Downloads/i3lock-fancy /opt`

8.- Agregar la ruta `/opt/i3lock-fancy:`, en la variable $PATH, del archivo `/root/.zshrc`

9.- Agregar la configuración `/root/.zshrc`
> * `# i3lock-fancy`
> * `super + shift + x`
> * `  i3lock-fancy`

## Step 12 - Tuneando el Rofi ingresamos a la carpeta `~/Downloads/blue-sky`
> * `mkdir -p ~/.config/rofi/themes`
> * `cp nord.rasi ~/.config/rofi/themes`
> * `rofi-theme-selector`

<img width="484" alt="image" src="https://user-images.githubusercontent.com/12953259/207512269-09b7c3e7-a35d-4950-8258-2515c3fda2d2.png">

_**Nota:**_ Selecionamos el tema nord. y presionamos `enter` para seleccionar y despues teclas `alt + a`

<img width="287" alt="image" src="https://user-images.githubusercontent.com/12953259/207513250-387eb3d0-cc21-41e5-9ec3-88cfb0d4d775.png">

_**Nota:**_ Verificamos el nuevo tema 
