---
title: "Libro de Kindle a PDF o EPUB en un Mac, con Parallels"
slug: "kindle-book-to-pdf-or-epub-on-mac-with-parallels"
date: 2026-11-28
draft: false
description: "Tutorial paso a paso para convertir un libro de Kindle que has comprado en un PDF o EPUB sin DRM en un Mac con Apple Silicon: Windows 11 ARM en Parallels para dos pasos, la app Kindle 1.1.5634 instalada a mano, el archiver de DeDRM_tools v10.0.35 de Satsuoni, y Calibre con el plugin KFX Input. Cada clic, con capturas de pantalla."
summary: "Todas las guías dicen que la app de Kindle para Windows no funciona en un Mac con Apple Silicon. La Microsoft Store se niega a instalarla, pero la app funciona sin problemas si la instalas de otra forma. Aquí tienes cada paso, con capturas, desde una máquina virtual de Parallels vacía hasta un PDF o EPUB en tu Mac."
tags: ["kindle", "calibre", "dedrm", "ebooks", "pdf", "epub", "mac", "parallels"]
categories: ["How-to"]
showTableOfContents: true
showHero: false
---

{{< figure src="featured.jpg" figureClass="fig-right fig-50" alt="Un PDF de Orgullo y prejuicio abierto en Vista Previa, con el mismo libro en EPUB en una ventana estrecha de un lector de libros electrónicos delante" caption="El resultado final: un libro que has comprado, en PDF y en EPUB en tu Mac." >}}

Compré un libro de texto en Amazon. No fue barato. Luego intenté leerlo como leo todo lo demás (en una pantalla grande, junto a mis apuntes, en un lector de PDF en el que puedo buscar y hacer anotaciones) y descubrí que no podía. Solo se abre en la app Kindle de Amazon.

Las herramientas gratuitas que lo solucionan dan por hecho que tienes un PC con Windows y un procesador Intel o AMD. Yo tengo un Mac con Apple Silicon. Todas las guías que encontré decían que la nueva app de Kindle no funciona en Windows para ARM, que es lo que ejecuta un Mac con Apple Silicon en una máquina virtual. Resulta que eso es solo media verdad. La Microsoft Store se niega a instalarla, pero la app en sí funciona perfectamente si la instalas de otra forma. Esta entrada recoge cada paso, en orden, con capturas de pantalla.

## Antes de empezar: ¿es legal?

No soy abogado, y la respuesta depende de dónde vivas. Quitar el DRM está restringido en muchos países incluso en libros que has comprado (la DMCA de Estados Unidos y la normativa de derechos de autor de la UE prohíben eludir las medidas de protección). Lo que yo hago es convertir libros que he comprado, para leerlos yo, en mis propios dispositivos. No comparto los archivos, y tú tampoco deberías.

## ¿Por qué no usar simplemente Kindle para Mac?

Porque ya no hay nada gratuito capaz de leer sus libros. La app actual de Kindle para Mac guarda su clave de cifrado en un sitio que nadie ha encontrado, las versiones antiguas ya no pueden descargar libros (Amazon las bloquea en sus servidores), y Amazon eliminó la opción "Descargar y transferir vía USB" en febrero de 2025. La única vía que sigue funcionando pasa por la app de Kindle para Windows. Así que el plan es: Windows en una máquina virtual para dos pasos, y todo lo demás en el Mac.

## ¿Por qué Parallels y no UTM?

Primero probé UTM. UTM es una interfaz para QEMU, que en el modo "Emulate" ejecuta código Intel por software. Descargué el instalador normal de Windows 11 y era tan lento que resultaba inutilizable. Apple Silicon solo puede ejecutar a toda velocidad la versión ARM de Windows, y Windows ARM ejecuta las apps de Intel a través de un traductor integrado llamado Prism. Parallels te configura Windows ARM automáticamente y tiene una prueba gratuita de 14 días. UTM en modo "Virtualize" con un instalador de Windows ARM también debería funcionar, pero no lo he probado.

## ¿Qué necesitas?

| Elemento | Dónde conseguirlo |
|---|---|
| Un Mac con Apple Silicon | M1 o posterior |
| Parallels Desktop | [parallels.com](https://www.parallels.com/products/desktop/) (prueba gratuita de 14 días) |
| DeDRM_tools de Satsuoni, **v10.0.35** | [Página de releases en GitHub](https://github.com/Satsuoni/DeDRM_tools/releases) (solo necesitas un programa) |
| Calibre para Mac, más su plugin gratuito KFX Input | [calibre-ebook.com](https://calibre-ebook.com/download_osx) |

Calcula una hora la primera vez, casi toda esperando a que se instale Windows. Las capturas y los nombres de los menús están en inglés, tal como aparecen en mi equipo.

## Paso 1: Instala Parallels y Windows 11

1. Instala Parallels Desktop.
2. Deja que descargue e instale Windows 11. En Apple Silicon siempre es la versión ARM.
3. Cuando Windows te pida una clave de producto, elige **I don't have a product key**. Para esto, Windows sin activar sirve.

## Paso 2: Detén las actualizaciones de la Microsoft Store

La herramienta que extrae tus libros solo funciona con una compilación concreta de la app de Kindle. Si Windows actualiza Kindle sin que te enteres, la herramienta deja de funcionar. Así que, antes de nada, abre la **Microsoft Store**, haz clic en tu foto de perfil, elige **Settings** y desactiva **App updates**.

{{< figure src="img/01-store-updates-paused.jpg" alt="Configuración de la Microsoft Store con las actualizaciones de aplicaciones en pausa" caption="Fíjate en que dice en pausa, no desactivado. El 1 de enero la Store actualizaría Kindle sin avisar y lo rompería todo." >}}

Ese interruptor solo pone las actualizaciones en pausa. Para bloquearlas del todo, abre un PowerShell de administrador: haz clic en Inicio, escribe `powershell`, haz clic derecho en **Windows PowerShell**, elige **Run as administrator** y haz clic en **Yes**. Después pega:

```powershell
New-Item -Path HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore -Force | Out-Null
Set-ItemProperty -Path HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore -Name AutoDownload -Value 2 -Type DWord
Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore
```

{{< figure src="img/02-admin-powershell-policy.jpg" alt="PowerShell de administrador mostrando AutoDownload con valor 2" caption="La primera línea de la salida debería mostrar `AutoDownload : 2`." >}}

## Paso 3: Mira cómo la Microsoft Store dice que no

Busca Amazon Kindle en la Microsoft Store. En ARM puede que ni siquiera aparezca en la búsqueda. Si es así, pulsa **Win+R** y ejecuta `ms-windows-store://pdp/?productid=9P8JQ0JJSTLL` para abrir la ficha directamente. Verás esto:

{{< figure src="img/03-store-will-not-work.jpg" alt="Ficha de Amazon Kindle en la Microsoft Store con el mensaje This app will not work on your device" caption="Aquí es donde se paran la mayoría de las guías. Tú no." >}}

Ese mensaje viene de cómo Amazon etiqueta el paquete, no de nada que la app necesite de verdad. Así que vamos a descargar el mismo paquete directamente de los servidores de Microsoft.

## Paso 4: Descarga Kindle de los propios servidores de Microsoft

1. En Edge, dentro de Windows, ve a [store.rg-adguard.net](https://store.rg-adguard.net). Genera enlaces de descarga directa desde la Microsoft Store.
2. Pon el desplegable en **ProductId**, escribe `9P8JQ0JJSTLL`, pon el siguiente desplegable en **Retail** y haz clic en la marca de verificación.
3. Descarga exactamente dos archivos: el de Kindle `1.1.5634.0 ... .msixbundle` (532 MB) y `Microsoft.VCLibs.140.00.UWPDesktop ... x64 ... .appx`.

{{< figure src="img/04-rg-adguard-files.jpg" alt="Resultados de rg-adguard con el paquete de Kindle 1.1.5634 y sus dependencias" caption="Necesitas las dos filas verdes. Ignora todos los .BlockMap. Los enlaces caducan en menos de una hora." >}}

Guarda una copia de ese .msixbundle en un sitio seguro. Es la compilación con la que encaja la herramienta de extracción, y las compilaciones antiguas desaparecen de estos generadores de enlaces.

## Paso 5: Instálalo con PowerShell

Abre un PowerShell normal (Inicio, escribe `powershell`, haz clic). Parallels muestra la carpeta de inicio de tu Mac como `\\Mac\Home`, así que tu carpeta Descargas del Mac está ahí mismo. Copia primero el paquete de Kindle al disco de Windows; instalarlo desde la carpeta compartida puede fallar.

```powershell
cd \\Mac\Home\Downloads
Add-AppxPackage -Path .\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64__8wekyb3d8bbwe.appx
mkdir C:\Kindle
Copy-Item .\AMZNKindle.AmazonKindleReadingApp_1.1.5634.0_neutral_~_m1sc522ngdk36.Msixbundle C:\Kindle\
cd C:\Kindle
Add-AppxPackage -Path .\AMZNKindle.AmazonKindleReadingApp_1.1.5634.0_neutral_~_m1sc522ngdk36.Msixbundle
```

{{< figure src="img/05-add-appxpackage.jpg" alt="PowerShell después de que Add-AppxPackage instale el paquete de Kindle sin mostrar nada" caption="Que no salga nada es buena señal. PowerShell no imprime nada cuando la instalación funciona." >}}

## Paso 6: Haz una instantánea

En la barra de menús del Mac elige **Actions > Take Snapshot** y ponle un nombre como "Kindle 1.1.5634 installed". Si Kindle llega a actualizarse de todos modos, vuelve a esta instantánea y en unos segundos todo funciona otra vez.

{{< figure src="img/06-parallels-snapshot.jpg" alt="Diálogo Take Snapshot de Parallels con el nombre Kindle 1.1.5634 installed" caption="Un seguro barato. (Iconos del escritorio difuminados.)" >}}

## Paso 7: Inicia sesión y descarga tus libros

1. Abre Kindle e inicia sesión con tu cuenta de Amazon.
2. Comprueba la compilación: **Settings > About Kindle** debería decir **Version: 1.1.5634**.
3. Haz doble clic en cada libro que quieras y espera a que termine de descargarse.
4. **Cierra Kindle por completo.** Pulsa Ctrl+Mayús+Esc y finaliza cualquier proceso de Kindle que siga abierto.

{{< figure src="img/07-about-kindle-version.jpg" alt="Diálogo Acerca de Kindle mostrando la versión 1.1.5634" caption="El número de compilación que tiene que coincidir con la herramienta de extracción. (Nombre del dispositivo tapado.)" >}}

Para las capturas a partir de aquí he usado una novela de dominio público, Orgullo y prejuicio, en lugar de mi libro de texto.

{{< figure src="img/08-kindle-library.jpg" alt="Biblioteca de Kindle con Orgullo y prejuicio descargado y otros libros en la nube" caption="Solo se extraen los libros descargados en este PC. Sin icono de nube significa descargado." >}}

## Paso 8: Ejecuta el archiver

En la [página de releases de DeDRM_tools en GitHub](https://github.com/Satsuoni/DeDRM_tools/releases), despliega **Assets** bajo v10.0.35 y descarga `DeDRM_tools.zip`. Que la etiqueta **Pre-release** no te eche para atrás: v10.0.35 es la versión que añade compatibilidad con Kindle 1.5634. Descomprímelo en `C:\DeDRM_tools` dentro de Windows (no en la carpeta compartida del Mac). Después, con Kindle cerrado:

{{< figure src="img/09-github-release-assets.jpg" alt="Página de la release de DeDRM_tools v10.0.35 en GitHub con Assets desplegado" caption="Despliega Assets y descarga DeDRM_tools.zip. Que sea Pre-release no importa." >}}

```powershell
cd C:\DeDRM_tools
.\MSIXKFXArchiver_x64_1_5634.exe
```

Cuando termina, una nueva carpeta `archived_kfx` contiene un `.kfx-zip` por cada libro descargado.

{{< figure src="img/10-dedrm-tools-folder.jpg" alt="Carpeta DeDRM_tools mostrando el archiver, archived_kfx y los archivos de claves" caption="Ejecuta el archiver; crea archived_kfx. Este es el paso que nadie había publicado funcionando en un Mac con Apple Silicon." >}}

{{< figure src="img/11-archived-kfx.jpg" alt="Carpeta archived_kfx con un archivo kfx-zip nombrado por su ASIN" caption="Un archivo por libro, con el ASIN de Amazon como nombre." >}}

**Algo que no me esperaba: esos archivos ya no tienen DRM.** Otras guías, incluida la mejor que encontré, te dicen que cargues el archivo de clave que también genera el archiver (`oldbooks.k4i`) en un segundo plugin de Calibre llamado DeDRM. Lo probé: con DeDRM desactivado y sin ninguna clave cargada, un libro de texto con DRM se importó y se convirtió sin problemas. Así que no necesitas ni DeDRM ni la clave. Aun así, guarda `oldbooks.k4i` en un sitio privado, por si alguna vez necesitas el plan B del final.

{{< alert >}}
**Si pides ayuda en internet, no pegues la salida completa del archiver.** Incluye una línea que empieza por `Working secret` y que se deriva de tu cuenta de Amazon.
{{< /alert >}}

Copia los libros al Mac:

```powershell
mkdir \\Mac\Home\Documents\Kindle
Copy-Item C:\DeDRM_tools\archived_kfx\*.kfx-zip \\Mac\Home\Documents\Kindle\
```

Aquí termina Windows. A partir de ahora todo funciona de forma nativa en el Mac.

## Paso 9: Configura Calibre en el Mac

1. Instala [Calibre](https://calibre-ebook.com/download_osx) y ábrelo.
2. **KFX Input:** Preferences > Plugins > **Get new plugins**, busca `KFX Input`, instálalo y reinicia. Es el único plugin que necesitas.
3. **Añade el botón From KFX:** Preferences > **Toolbars & menus** > **The main toolbar**, selecciona **From KFX** en Available actions, haz clic en la flecha y luego en **Apply**.

{{< figure src="img/12-calibre-preferences.jpg" alt="Ventana de Preferencias de Calibre" caption="Los dos ajustes están aquí." >}}

{{< figure src="img/13-kfx-input-plugin.jpg" alt="Lista de complementos de Calibre con KFX Input instalado" caption="KFX Input es el único plugin que necesitas." >}}

{{< figure src="img/14-from-kfx-toolbar.jpg" alt="Barras de herramientas y menús de Calibre con From KFX en las acciones actuales" caption="Se configura una sola vez." >}}

## Paso 10: Importa y convierte

Arrastra los archivos `.kfx-zip` de `Documents/Kindle` a Calibre y mira la línea Formats. **KFX** significa que está listo para convertir. **KFX-ZIP** significa que algo ha fallado; mira el plan B del final.

{{< figure src="img/15-calibre-imported-kfx.jpg" alt="Biblioteca de Calibre con Orgullo y prejuicio importado, formato KFX" caption="KFX significa listo para convertir." >}}

Ahora convierte. Calibre te da dos formas de hacerlo, y no son iguales:

| Método | Formatos que ofrece | Úsalo para |
|---|---|---|
| Botón **From KFX** de la barra de herramientas | Depende del libro. Novelas: **solo EPUB**. Libros de texto y cómics (maquetación fija): **EPUB, PDF, CBZ** | El libro con su maquetación original. Para un libro de texto, elige PDF |
| Clic derecho > **Convert books > Convert individually** | Cualquiera: PDF, EPUB, AZW3, MOBI... | Un formato que From KFX no ofrece, casi siempre un **PDF de una novela**. O para cambiar fuentes, márgenes y tamaño de página |

{{< figure src="img/16-from-kfx-novel.jpg" alt="Menú From KFX ofreciendo solo EPUB para una novela" caption="Una novela: From KFX solo ofrece EPUB." >}}

{{< figure src="img/17-from-kfx-textbook.jpg" alt="Menú From KFX ofreciendo EPUB, PDF y CBZ para un libro de texto" caption="Un libro de texto: EPUB, PDF y CBZ. (Datos del libro difuminados.)" >}}

**¿Por qué From KFX para libros de texto?** El conversor propio de Calibre se diseñó para libros cuyo texto se reajusta a la pantalla. Los libros de texto, los cómics y el manga suelen tener maquetación fija: cada página está compuesta como la impresa. From KFX se salta el conversor de Calibre y genera el archivo directamente a partir del libro de Kindle. Con mi libro de texto fue más rápido y el PDF quedó claramente mejor.

{{< figure src="img/18-calibre-jobs.jpg" alt="Ventana de trabajos de Calibre con una conversión al 1 por ciento" caption="Haz clic en Jobs, abajo a la derecha, para seguir el proceso. Con un libro grande, el porcentaje puede quedarse quieto varios minutos." >}}

{{< figure src="img/19-calibre-formats-done.jpg" alt="Panel de detalles de Calibre con los formatos EPUB, KFX y PDF" caption="Listo. Clic derecho, Open containing folder." >}}

## ¿PDF o EPUB?

El PDF mantiene las páginas fijas, lo que va bien en un portátil o un monitor grande y para hacer anotaciones. El EPUB normalmente se reajusta a la pantalla, mejor para un móvil o un lector de libros electrónicos. El problema: un libro de Kindle con maquetación fija te da un EPUB con maquetación fija. El EPUB de mi libro de texto se veía perfecto en el visor de Calibre, pero el texto no se reajustaba en absoluto. Para un libro así, el PDF es mejor opción.

{{< figure src="img/20-pdf-in-preview.jpg" alt="PDF de Orgullo y prejuicio abierto en Vista Previa en el capítulo 2" caption="El PDF: páginas fijas y texto en el que se puede buscar." >}}

{{< figure src="img/21-epub-wide.jpg" alt="EPUB de Orgullo y prejuicio en una ventana ancha del visor de Calibre" caption="El EPUB en una ventana ancha. (Las notas al margen de esta edición están difuminadas.)" >}}

{{< figure src="img/22-epub-narrow.jpg" alt="El mismo EPUB en una ventana del ancho de un móvil, con el texto reajustado" caption="La misma página con el ancho de un móvil. Una novela se reajusta; un libro de texto no." >}}

## ¿Y si no funciona?

| Síntoma | Solución |
|---|---|
| Kindle no aparece en la búsqueda de la Microsoft Store | Es lo normal en ARM. Usa Win+R y el enlace del paso 3 |
| `Add-AppxPackage` dice que falta un paquete | Descarga el archivo x64 de ese paquete desde la misma página de rg-adguard e instálalo primero |
| El archiver no encuentra ningún libro | Kindle sigue abierto, los libros no están descargados o la compilación no es la 1.1.5634 |
| El archiver `MSIXKFXArchiver_x64_1_5634.exe` dice "Could not get any secrets" | Mueve la carpeta DeDRM_tools a `C:\Data` y vuelve a ejecutarlo |
| "Layout that is incompatible with calibre conversion" | Libro con maquetación fija. Usa From KFX |
| Funcionaba el mes pasado y ahora no | Kindle se ha actualizado. Vuelve a la instantánea del paso 6 |
| El libro se importa como KFX-ZIP | Usa el plan B de DeDRM de abajo |

### El plan B con DeDRM (seguramente no lo necesitarás)

Con este archiver nunca me ha hecho falta. Pero si algún libro se importa como **KFX-ZIP**, instala el plugin DeDRM y dale el archivo de clave:

1. **Preferences > Plugins > Load plugin from file**, elige `DeDRM_plugin.zip` de la descarga de DeDRM_tools (el zip tal cual, sin descomprimirlo) y reinicia Calibre.

{{< figure src="img/23-dedrm-plugin.jpg" alt="Lista de complementos de Calibre mostrando DeDRM 10.0.35" caption="DeDRM instalado." >}}

2. Selecciona **DeDRM**, haz clic en **Customize plugin** y luego en **Kindle for Mac/PC ebooks**. No uses el botón "Set Keyfile".

{{< figure src="img/24-dedrm-customize.jpg" alt="Diálogo Customize DeDRM con Kindle for Mac/PC ebooks resaltado" caption="Kindle for Mac/PC ebooks, no Set Keyfile." >}}

3. Haz clic en **Import Existing Keyfiles**, elige `oldbooks.k4i` de la misma ejecución del archiver, cierra la lista, haz clic en **OK** (Cancel descarta el cambio) y reinicia Calibre.
4. Borra el libro de Calibre y vuelve a arrastrarlo. DeDRM solo actúa al importar.

{{< figure src="img/25-dedrm-import-keyfile.jpg" alt="Lista de claves de Kindle de DeDRM con el botón Import Existing Keyfiles" caption="Import Existing Keyfiles, luego OK, luego reiniciar." >}}

## En resumen

En un Mac, todas las vías gratuitas de conversión están muertas excepto esta, y esta depende de una única compilación de Kindle que Amazon puede desactivar cuando quiera. Si tienes libros de Kindle que te importan, conviértelos ahora, mientras todavía funciona. A partir de ahí, son unos cinco minutos por cada libro nuevo.

## Fuentes

- [Releases de DeDRM_tools de Satsuoni](https://github.com/Satsuoni/DeDRM_tools/releases) (GitHub); la v10.0.35 añadió compatibilidad con Kindle 1.1.5634
- [Removing DRM from Kindle Ebooks in 2026](https://akitaonrails.com/en/2026/07/30/removing-drm-from-kindle-ebooks-in-2026/), AkitaOnRails, la guía más completa que encontré (su paso de importar la clave resultó innecesario con este archiver), en inglés
- [Plugin KFX Input](https://www.mobileread.com/forums/showthread.php?p=3594876), MobileRead (documentación del plugin, incluida la acción From KFX), en inglés
- [Por qué From KFX es mejor que la conversión de Calibre para libros con maquetación fija](https://www.mobileread.com/forums/showthread.php?p=4449609), MobileRead, en inglés
- [Kindle DRM FAQ](https://www.mobileread.com/forums/showpost.php?p=4426935), guía de la comunidad MobileRead, en inglés
- [store.rg-adguard.net](https://store.rg-adguard.net), generador de enlaces de la Microsoft Store
- [Amazon Kindle en la Microsoft Store](https://apps.microsoft.com/detail/9p8jq0jjstll) (ID de producto 9P8JQ0JJSTLL)
- [Parallels Desktop y Windows 11 en Arm](https://www.parallels.com/products/desktop/microsoft-authorized-solution-windows-11-arm/)
- [Calibre para macOS](https://calibre-ebook.com/download_osx)
