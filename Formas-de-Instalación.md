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

## Reemplazo Total del Sistema

## Regresar la USB booteable a la normalidad

