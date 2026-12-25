<p align="center">
  <img src="assets/portada.png" alt="Anpakku. Descomprime sin necesitar el doble de espacio." width="100%">
</p>

<p align="center">
  <a href="https://github.com/garrys859/anpakku/raw/descargas/Anpakku-instalador.exe"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fgarrys859%2Fanpakku%2Fdescargas%2Fversion.json&query=%24.version&label=versi%C3%B3n&color=8b6cf6&labelColor=0f0931" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Windows%2011-64%20bits-8b6cf6?labelColor=0f0931" alt="Windows 11 de 64 bits">
  <img src="https://img.shields.io/badge/formatos-RAR%20%C2%B7%207z%20%C2%B7%20ZIP%20%C2%B7%20tar-8b6cf6?labelColor=0f0931" alt="RAR, 7z, ZIP y tar">
</p>

<h3 align="center"><a href="https://github.com/garrys859/anpakku/raw/descargas/Anpakku-instalador.exe">Descargar Anpakku para Windows</a></h3>

Para descomprimir un archivo de 60 GB hacen falta 120: los 60 del comprimido y los 60 de lo que sale. Si te quedan 62 libres, WinRAR y 7-Zip te dicen que no cabe.

Anpakku va borrando del disco la parte del comprimido que ya ha leído. El espacio se recupera mientras extrae, y esos 60 GB entran en los 62.

El nombre viene de *anpakku* (アンパック), que es como suena «unpack» en japonés.

![La ventana de Anpakku, con una carpeta llena de comprimidos](assets/explorador.png)

## Qué hace

**Extrae sin pedir el doble.** Antes de empezar te dice cuánto espacio necesita y cuánto tienes. Tú eliges: liberar espacio según avanza o conservar el comprimido, como toda la vida.

![El plan antes de extraer: 618 MB en vez de 1,5 GB](assets/plan.png)

**Se puede dejar a medias.** Pausas o cierras la ventana, y cuando vuelves a abrir el comprimido sigue donde iba.

![Una extracción en marcha, con el espacio que ya ha liberado](assets/extrayendo.png)

**También comprime.** En 7z, ZIP o tar, con tres niveles, contraseña si quieres y en partes de 700 MB, 4 GB o 25 GB.

![Las opciones para comprimir una carpeta](assets/comprimir.png)

**Abre los comprimidos como si fueran carpetas.** Miras lo que hay dentro y sacas solo lo que necesitas. El resto se queda como estaba.

![Un ZIP abierto, con sus carpetas](assets/dentro.png)

**Está en el clic derecho.** Extraer aquí, extraer en una carpeta con el nombre del comprimido, o comprimir lo que tengas seleccionado.

**Junta las partes sola.** Abres `algo.part1.rar` y encuentra las demás.

<sub>Las capturas de esta página usan archivos de ejemplo.</sub>

## Formatos

| Formato | Extraer | Comprimir |
| --- | --- | --- |
| 7z | Sí | Sí |
| ZIP | Sí | Sí |
| tar | Sí | Sí |
| RAR (versión 5) | Sí, también por partes | No |
| tar.gz, tar.xz, tar.zst | Sí | No |

## Instalar

1. Baja [`Anpakku-instalador.exe`](https://github.com/garrys859/anpakku/raw/descargas/Anpakku-instalador.exe) y ábrelo.
2. Windows puede avisar de que no conoce el programa, porque el instalador no está firmado. Pulsa **Más información → Ejecutar de todas formas**.
3. Te pedirá permiso de administrador una vez. Es para que sus opciones salgan en el menú nuevo de Windows 11. Si dices que no, Anpakku funciona igual y las encuentras en «Mostrar más opciones».

Se instala solo para tu usuario. Cuando salga una versión nueva, pulsa **Buscar actualizaciones** en la ventana: la baja, comprueba que el archivo ha llegado entero y se reinicia ya actualizado.

**Qué PC necesitas.** Windows 11 de 64 bits. Para liberar espacio, el comprimido tiene que estar en un disco NTFS, que es lo normal en Windows.

## Ten en cuenta

**Si eliges liberar espacio, el comprimido desaparece al terminar.** De eso va el programa, pero conviene saberlo: si cancelas a medias, la parte que ya se había extraído no vuelve al comprimido. Cuando el archivo te importe y te sobre disco, elige «Conservar el comprimido».

Algunos comprimidos van empaquetados en un solo bloque (los llaman «sólidos»). Con esos también se libera espacio, pero no se puede parar y seguir otro día. Anpakku te avisa y te pide confirmación antes de tocar nada.

## Preguntas

**¿Y si se cuelga a mitad?** Anpakku apunta por dónde va en un archivo pequeño junto al comprimido. Lo hemos probado matando el programa en plena extracción y sigue bien. Un apagón de verdad no lo hemos probado.

**¿Puedo abrir un archivo de dentro con doble clic?** Todavía no. Hay que extraerlo primero.

**Abro un `.tar.gz` y solo veo un `.tar`.** Es así por ahora: la ventana enseña una capa cada vez.

**¿Se conecta a internet?** Solo a GitHub, para buscar actualizaciones. No hay cuentas ni se envía nada.

**Algo no va bien.** Cuéntalo en [Issues](https://github.com/garrys859/anpakku/issues): qué comprimido era, cuánto pesaba y qué pasó.

## Con qué está hecho

Qt 6 para la ventana, Rust para el motor y [7-Zip](https://www.7-zip.org) para leer y escribir los formatos. Las letras son [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) y [Nunito](https://fonts.google.com/specimen/Nunito). Cada uno mantiene su licencia. Este repositorio aloja las descargas.
