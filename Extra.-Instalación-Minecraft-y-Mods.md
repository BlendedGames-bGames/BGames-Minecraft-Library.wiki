[![es](https://img.shields.io/badge/lang-es-green.svg)](./Extra.-Instalación-Minecraft-y-Mods)
[![en](https://img.shields.io/badge/lang-en-blue.svg)](./Extra.-Minecraft-and-Mods-Installation-Tutorial)

## Prerrequisitos
Java 17 instalado.

## Instalación de Minecraft
### Adquisición de Minecraft
Minecraft no es un juego gratuito, por lo que es necesario adquirirlo antes de poder instalarlo. Para hacerlo, dirígete a la página oficial Minecraft.net, crea una cuenta con Microsoft e inicia sesión. Una vez en la página principal, haz clic en el botón "Obtén Minecraft".

![Página principal de Minecraft](https://drive.google.com/uc?export=view&id=1ZDMSNZIUWuXtZxuoehdkEnsXwB_Cic37)

Al hacer clic en "Obtén Minecraft", se abrirá una pestaña en la parte inferior de la página con un botón que dice "Comprar ahora". Haz clic en este botón para continuar.

![Página de compra de Minecraft](https://drive.google.com/uc?export=view&id=14l8T7xBNToOqV9Px258zJLIVnLm4-BPc)

Podrás adquirir dos versiones de Minecraft que se venden en un paquete por \$29.99. Este es el paquete más básico y el más adecuado para los fines de este proyecto. Selecciona el paquete y finaliza la compra. 

### Instalación del cliente
Después de finalizar la compra, podrás descargar el instalador de Minecraft Java. Es importante que descargues esta edición, ya que Minecraft Bedrock no es compatible con los modloaders utilizados en este proyecto.

Abre el instalador y sigue el proceso normal de instalación, como lo harías con cualquier otro programa. Finaliza el proceso iniciando sesión con la cuenta que acabas de crear. Una vez que veas la siguiente pantalla, habrás completado el proceso de instalación de Minecraft.

![Pantalla de inicio de Minecraft](https://drive.google.com/uc?export=view&id=1B_S-xulO61fCa8IXs-IDrupXdICTeEJg)

## Instalación de mods en Minecraft Forge
### Descarga de archivos necesarios
Visita el sitio web de [Forge](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.19.2.html) y descarga el instalador más reciente de la versión 1.19.2. Luego, accede la página de [bGames Library](https://www.curseforge.com/minecraft/mc-mods/bgames-library/files) y descarga la versión más reciente que contenga "Forge" y "1.19.2" en su nombre. Repite el proceso con [bGames example Mod](www.curseforge.com/minecraft/mc-mods/bgames-example-mod/files). 

*Importante: Si por algun motivo no se encuentran los archivos en CurseForge, puedes descargar desde Github: [bGames Library](https://github.com/BlendedGames-bGames/BGames-Minecraft-Library/releases), [bGames example Mod](https://github.com/BlendedGames-bGames/BGames-Example-Mod/releases)
.*

Ahora, abre Minecraft, ve a "Instalaciones", pulsa "Nueva instalación" y selecciona la versión 1.19.2. Haz clic en "Crear" y, al pasar el ratón sobre el perfil creado, selecciona "Jugar". Esto descargará los archivos necesarios de Minecraft. Una vez que se abra Minecraft, ciérralo.


### Instalación de archivos
Haz doble clic en el archivo descargado desde Minecraft Forge. Si Minecraft se instaló en su carpeta predeterminada, simplemente haz clic en "Aceptar". Esto creará un nuevo perfil en el iniciador de Minecraft y estará seleccionado al reiniciar el cliente.

![Pantalla de instalación de Minecraft](https://drive.google.com/uc?export=view&id=1WQw1ww4CHfE_SKR_B2bYC8aYO1jnC6E9)

Después de la instalación, ve a "Instalaciones" y en el perfil de Forge, debes hacer clic en el icono de la carpeta que aparece al pasar el ratón sobre el perfil.

![Perfil de Forge](https://drive.google.com/uc?export=view&id=1UevcJOYIzLbzZb9XdM4QNMHMfsS60W2w)

En la ruta que se abre debe existir una carpeta llamada "mods". Si no existe, debes crearla.

![Carpeta Mods](https://drive.google.com/uc?export=view&id=1QCemAdNgm7eFeoFo16LpMxpIunry-IsV)

Coloca ambos archivos descargados de CurseForge dentro de la carpeta "mods", recuerda solo colocar mods compatibles con Minecraft Forge.

![Carpeta con mods](https://drive.google.com/uc?export=view&id=1bOdZUd8YvN-yIraUOkVotx-HYkp7Es5o)

Finalmente, puedes abrir el juego con el cliente Forge y ambos mods estarán instalados.

![Minecraft con mods](https://drive.google.com/uc?export=view&id=1qHGH17TR_MH36qAeM2-_S-MpXlaFiZr7)
## Instalación de mods en Fabric Loader
### Descarga de archivos necesarios
Accede a la página de [Fabric](https://fabricmc.net/use/installer/) y descarga el instalador. Luego, visita la página de [bGames Library](https://www.curseforge.com/minecraft/mc-mods/bgames-library/files) y descarga la versión más reciente que contenga "Fabric" y "1.19.2" en su nombre. Repite el proceso con [bGames Example Mod](https://www.curseforge.com/minecraft/mc-mods/bgames-example-mod/files).

*Importante: Si por algun motivo no se encuentran los archivos en CurseForge, puedes descargar desde Github: [bGames Library](https://github.com/BlendedGames-bGames/BGames-Minecraft-Library/releases), [bGames example Mod](https://github.com/BlendedGames-bGames/BGames-Example-Mod/releases)
.*

En Fabric también es necesario usar [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api/files?version=1.19.2). Descarga la versión más reciente para la versión 1.19.2 de Minecraft.

Ahora, abre Minecraft, ve a "Instalaciones", pulsa "Nueva instalación" y selecciona la versión 1.19.2. Haz clic en "Crear" y, al pasar el ratón sobre el perfil creado, selecciona "Jugar". Esto descargará los archivos necesarios de Minecraft. Una vez que se abra Minecraft, ciérralo.


### Instalación de archivos
Abre el instalador de Fabric. Deberás seleccionar la versión de Minecraft 1.19.2 y, si Minecraft se instaló en la ruta predeterminada, selecciona "Instalar".

Con esto, se creará un perfil en Minecraft llamado "fabric-mloader". Deberás ir a "Instalaciones" y hacer clic en el icono de la carpeta.

![Pantalla de instalación de Fabric](https://drive.google.com/uc?export=view&id=1muuAO4g4Uik1sJ3UlXtRykv3K1NS6gHa)

Coloca los tres archivos descargados de CurseForge dentro de la carpeta "mods". Recuerda solo colocar mods compatibles con Fabric.

![Carpeta de mods con archivos de Fabric](https://drive.google.com/uc?export=view&id=12G_LDMRQUpAjFJ-dpvoN2IksrlHSqHpz)

Finalmente, puedes abrir el juego con el perfil Fabric y ambos mods estarán instalados. Para verificarlo, crea un nuevo mundo en modo supervivencia y revisa el inventario. Si hay dos botones, los mods se instalaron correctamente.

![Verificación de mods en el juego](https://drive.google.com/uc?export=view&id=167QEzPDSPzvH7ghlgMl-8FjYqy9O3643)
