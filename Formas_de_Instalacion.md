Existen muchas maneras de usar Linux, la forma de instalar el sistema operativo en sí es muy parecido entre cada una de ellas sin embargo la forma en la que se utiliza cambia, a continuación te mostramos las 3 principales:

- [Dual Booting](#dual-booting): Consideramos que esta es la mejor forma de instalar y usar Linux. Con esta forma se obtiene lo mejor de ambos mundos, puedes usar Linux cuando quieras sin perder tu sistema operativo original, así puedes regresar cuando gustes a tu entorno conocido.
- [Reemplazo del sistema original](#reemplazo-total-del-sistema): Con esta forma, reemplazas el sistema operativo de tu computadora por Linux, no la recomendamos para principiantes pues una vez se realiza *no hay marcha atrás*.
- [VM (Virtual Machine)](#virtual-machine): Esta forma solo es recomendable para probar una Distro o ver de qué va esto de Linux, no la recomendamos para uso diario o prolongado por más de unos pocos días.

# Instalación
Para poder instalar satisfactoriamente Linux es necesario que primero selecciones una distro a instalar, para esta guía utilizaremos Ubuntu como ejemplo sin embargo para todas las otras distros los pasos son muy parecidos.

1. Busca y descarga el .ISO de tu distro. En este caso como estamos instalando Ubuntu, sigue el link a su [página de descargas](https://ubuntu.com/download/desktop). Te recomendamos descargar la versión LTS (Long Term Support), pues es la versión que el equipo de Ubuntu mantendrá por varios años y es la más estable.

2. Una vez descargado el .ISO puedes utilizarlo directamente para crear una [VM (Virtual Machine)](#virtual-machine) o crear un USB Booting Device como te mostraremos más adelante.

## Creación del Booting Device
Esta es la parte más complicada de la instalación para la mayoría de las distros introductorias. Por favor lee atentamente todos los pasos y las opciones que te aparezcan en los popups de las aplicacioenes/páginas que visitaras.

Si estas en esta sección es porque deseas instalar Linux de forma [Dual Booting](#dual-booting) o [reemplazando al sistema original](#reemplazo-total-del-sistema). Para poder hacer esto se necesita una USB que tenga el instalador del sistema operativo a instalar, si alguna vez has instalado Windows en alguna máquina, esta USB es el equivalente al disco que había que insertar en las máquinas para instalarles Windows. Los pasos para crear esta USB (llamada USB Booting Device) varían si estás en Windows, Mac o Linux.

Es necesario que la USB que desees utilizar para volverla un Booting Device no tenga archivos que te importen, pues la conversión a un Booting Device los eliminará y no los podrás recuperar. Es importante notar que, después de la instalación, la USB puede ser regresada a su estado original y puede seguir siendo usada como cualquier USB normal, solo sigue los pasos de la sección [Regresar la USB booteable a la normalidad](#regresar-la-usb-booteable-a-la-normalidad)

Para crear una booting USB se necesita una USB, no necesita tener mucho almacenamiento, con 4-8GB es más que suficiente para la mayoría de distros, asegúrate que sea como mínimo un poco más grande que el .ISO que descargaste de tu distro. Hay varios programas que se pueden utilizar para crear un disco booteable:
* **Windows**: [Rufus](https://rufus.ie/en/) es el programa que mejor nos ha funcionado, es fácil de usar y no tiene virus.
* **Mac**: [Balena Etcher](https://etcher.balena.io/) es un programa muy sencillo pero útil, funciona perfecto en Mac aunque en Windows es posible que no funcione.

### Balena Etcher
Para crear el disco usando [Balena Etcher](https://etcher.balena.io/) sigue los siguientes pasos:
1. Selecciona la opción "Flash from file" y selecciona el .ISO de tu distro que descargaste.
![Balena Etcher flash from file](resources/balena_etcher_1.png)

2. Selecciona tu USB de la lista de USB's.
![Balena Etcher USB list](resources/balena_etcher_2.png)

3. Da click a FLASH!.

Listo! Ya tienes una USB booting device desde la cual puedes comenzar a instalar Linux.

### Rufus
Para crear el disco usando [Rufus](https://rufus.ie/en/) sigue los siguientes pasos:
1. Selecciona el USB que quieres volver un bootable device.
![Rufus USB list](resources/rufus_1.png)

2. Selecciona la opción de "Disk or ISO image" y da click en el botón de "SELECT" de la derecha.
![Rufus ISO selection](resources/rufus_2.png)

3. Una vez seleccionada la ISO, presiona el botón de start.
![Rufus done](resources/rufus_3.png)

Listo! Tu USB se está convirtiendo en un dispositivo desde el cual puedes instalar Linux.

Ahora que tienes tu booting device necesitas iniciar el proceso de instalación de Linux. Para esto puedes ir a las secciones de [Dual Booting](#dual-booting) o [Reemplazo total del sistema](#reemplazo-total-del-sistema) las cuales necesitan de este dispositivo para funcionar.

## Dual Booting

## Virtual Machine
Después de haber realizado lo indicado en la sección de [Instalación](#Instalacion) deberás seguir los siguientes pasos para poder crear tu máquina virtual.
1. Asegúrate de tener por lo menos 40 GB de espacio disponible para la instalación de la máquina virtual.
2. Dirígete a la página oficial de [UTM](https://mac.getutm.app/), después presiona el botón *Download* y espera a que se termine de descargar el archivo.
3. Cuando ya tengas el archivo descargado, dirígete a la carpeta en donde se encuentra y haz doble clic sobre él, después arrastra el icono de UTM a la sección de aplicaciones.![Imagen](resources/VM/vm1.png)
4. Dirígete a la sección de aplicaciones y ejecuta la aplicación de UTM.![Imagen](resources/VM/vm2.png)
5. Después de ejecutar vas a encontrarte con la siguiente interfaz.![Imagen](resources/VM/vm3.png)
6. Haz clic en "Create a new virtual machine" y aparecerá la siguiente ventana. ![Imagen](resources/VM/vm4.png)
7. Para el siguiente paso debes de saber el procesador de tu MacBook, si tu MacBook utiliza un procesador M1 o M2 selecciona la opción de "Virtualize", en el otro caso que son los procesadores de Intel o AMD debes de elegir la opción de "Emulate".
8. En la ventana siguiente debes de elegir la opción correspondiente a Linux.
![Imagen](resources/VM/vm5.png)
9. A continuación podrás ver la siguiente ventana, asegúrate de desmarcar la casilla de "Use apple virtualization", ahora debes de presionar el botón de "Browse". ![Imagen](resources/VM/vm6.png)
10. Después de presionar este botón se desplegará un explorador de archivos y deberás de buscar el archivo .ISO de Ubuntu o la distribución que hayas elegido.![Imagen](resources/VM/vm7.png)
11. Presiona el botón de "open" y después el botón "continue" en la siguiente ventana.
12. Ahora asignarás los recursos necesarios a la máquina virtual. En la ventana que se desplegara deberás de asignar una cantidad de RAM para la que la máquina virtual use, en este caso se asignaran 4 GB, si tienes más RAM podrías darle una cantidad mayor. De igual manera le darás 4 núcleos y dejarás en blanco la casilla de "OpenGL acceleration". ![Imagen](resources/VM/vm8.png)
13. En la siguiente venta le asignarás un espacio para poder almacenar el sistema y también para poder guardar los archivos con los que trabajes dentro de la máquina virtual. El espacio recomendado es más de 40 GB y en este caso le daremos 64 GB. ![Imagen](resources/VM/vm9.png)
14. Ahora podrás hacer que una carpeta de tu sistema Mac Os pueda ser compartida con la máquina virtual, o se podrás acceder a los archivos de tu computadora desde la quina virtual. Puedes elegir cualquier carpeta o un directorio como puede ser "Downloads" en este caso. ![Imagen](resources/VM/vm10.png)
15. Ahora solo te queda nombrar tu máquina virtual y presionar el botón "Save". ![Imagen](resources/VM/vm11.png)
16.	Para iniciar tu máquina virtual solo debes de presionar el botón "Play" que aparece en la parte superior.![Imagen](resources/VM/vm12.png) 


## Reemplazo Total del Sistema
**ADVERTENCIA**: Este proceso borrará todos los archivos que tengas dentro de tu sistema operativo, pues consiste en borrar Windows o MacOS de tu computadora e instalar Linux en su lugar. Por se recomienda realizar una backup por lo menos de archivos personales.

Una vez se tenga la [memoria booteable](#creacion-del-booting-device) y la backup de los archivos de tu sistema podemos iniciar con el proceso:
1. Apaga tu computadora y conecta la [memoria booteable](#creacion-del-booting-device).
2. Enciende la computadora y entra a la BIOS. El proceso para entrar a la BIOS cambia de computadora a computadora.

Ten mucho cuidado al momento de cambiar cosas en la BIOS, las configuraciones expuestas en este programa afectan directamente el funcionamiento de tu computadora. No te recomendamos cambiar cosas sin una buena razón para hacerlo.
    - Windows: Para Windows, dependiendo del fabricante se puede ingresar a la BIOS manteniendo apachado f12 o f2 mientras la computadora se enciende. Puede que aveces sea f10. Busca las instrucciones según tu computadora.
    - Mac: 

3. Si estás en Windows, desactiva el **Secure Boot**. Con esta opción activada Windows no permite que la computadora encienda con el linux que instalaste en la máquina booteable.
4. Si realizaste los pasos anteriores correctamente, tu computadora debería de haber iniciado en el booting manager de la distro de Linux que instalaste. Es posible que se vea algo así:
![Grub boot window](resources/grub_screen.webp)

Si en su lugar iniciaste en Windows o Mac, por favor regresa a los pasos anteriores y revisa que los hayas realizado correctamente.

5. Selecciona la opción de Ubuntu o de la distro que seleccionaste.

6. Sigue los pasos del instalador, estos variarán dependiendo de la distro. Recuerda que como quieres reemplazar el sistema de tu computadora debes seleccionar el disco principal de tu computadora en lugar de alguna USB externa o disco externo que tengas conectada.

## Regresar la USB booteable a la normalidad

