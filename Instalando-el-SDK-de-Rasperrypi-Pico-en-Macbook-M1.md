# Install ARM Toolchain via Homebrew

```
brew install --cask gcc-arm-embedded
```

# Install GNU tool cha in

[GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)

# Instalando las dependencias necesarias para correr ARM y CMake

```
brew install cmake
brew tap ArmMbed/homebrew-formulae
brew install arm-none-eabi-gcc

```

Tomado de: [RaspberryPi SDK](https://www.robertthasjohn.com/post/how-to-set-up-the-raspberry-pi-pico-for-development-on-macos)

# Entrar al lugar donde quedará el SDK
```
cd ~
git clone -b master https://github.com/raspberrypi/pico-sdk.git
cd pico-sdk
git submodule update --init

```

# Obtener el FULL PATH de dónde está instalado el SDK
`pwd`

# Ingresar esta dirección como una variable de ambiente
```
sudo nano ~/.bash_profile
```

Quedando de una forma similar a esta:
```
export PICO_SDK_PATH=EL_PATH_ANTERIOR
export PICO_PATH=EL_PATH_ANTERIOR
```

Se cierra y se reinicia el bash_profile
`source ~/.bash_profile`

# Ahora hay que descargar un ejemplo para probarlo

Luego desde el terminal se entra al archivo donde se encuentre la descarga y correr el CMake y luego el build para crear los archivos necesarios para la programación, entre ellos el más importante el .uf2
```
cd ~/Documents/GitHub/RaspberryPi-Pico/Blinking_LED/build
cmake ..
make -j8

```

# Finalmente
Se desconecta el RaspberryPi pico y **al mismo tiempo que se presiona el botón de Bootsel, se conecta al puerto USB de la computadora**

Esto generá que aparezca un dispositivo de almacenamiento externo en Finder. Ahí se debe arrastrar el archivo **project.uf2**. Y ya queda configurado el RaspberryPi