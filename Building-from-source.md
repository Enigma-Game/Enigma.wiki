# Installation instructions

## Basic

````sh
git clone git@github.com:Enigma-Game/Enigma.git
cd Enigma
./autogen.sh
./configure
make
````

If successful, this will create the executable `./enigma`.
Note: it must be invoked from the `Enigma` directory.

## Installing prerequisite libraries

### Fedora Linux (Fedora 32) 

````sh
sudo dnf install gcc-c++ autoconf shtool automake xerces-c-devel libcurl-devel SDL-devel SDL_image-devel SDL_mixer-devel SDL_ttf-develgit 
````
