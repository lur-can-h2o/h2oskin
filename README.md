# H2O Skin

Una piel FHD para Enigma2 que toma el color de lo que estás viendo. Por @lur_can.

*An FHD skin for Enigma2 that takes its colour from what you are watching. English below.*

## Qué tiene

- El color cambia con cada programa, o eliges uno fijo.
- Varios estilos de barra, segunda barra, lista de canales, menús y botón azul. Se eligen viéndolos en pantalla.
- OpenATV: los carteles se reflejan en el agua.
- EGAMI: agua plegada, como papel. También se puede poner la edición normal.
- OpenSPA: adaptada a sus menús.
- En español, inglés, italiano, alemán y francés.

## Los dos paquetes

- **H2O Skin**: la piel. Funciona sola.
- **H2O Guía**: opcional. La guía de Movistar+ y los carteles. Sirve también con otras pieles.

Para los carteles de TMDB hace falta una clave propia y gratuita de themoviedb.org. Los paquetes no llevan ninguna clave.

## Instalar

Descarga los dos archivos `.ipk` de la última publicación, súbelos a `/tmp` del receptor y ejecuta en una terminal:

```
opkg install /tmp/H2O_Skin_*_all.ipk
opkg install /tmp/H2O_Guia_*_all.ipk
```

Reinicia la interfaz, abre el plugin **H2O Skin** y pulsa el botón **verde**.

Probada en Vu+ Uno 4K SE (OpenATV 8) y Vu+ Zero 4K (EGAMI y OpenSPA).

## Actualizar

Plugins › H2O Skin › Actualizar. Descarga la versión nueva, la comprueba y pregunta antes de instalar.

## Quitar

Elige antes otra piel en los ajustes del receptor. Después:

```
opkg remove enigma2-plugin-skins-h2oskin
opkg remove enigma2-plugin-extensions-h2oguia
```

## ¿Un fallo?

Dime deco, imagen y versión, y si puedes, añade una foto.

## English

The colour changes with each programme, or you pick a fixed one. Several styles for the infobar, channel list, menus and blue button, with its own look on OpenATV, EGAMI and OpenSPA.

**Install:** copy both `.ipk` files to `/tmp`, run the two `opkg install` commands above, restart the GUI, open the **H2O Skin** plugin and press **GREEN**. H2O Guía is optional: it adds posters and the guide for the Spanish Movistar+ channels. TMDB posters need your own free TMDB key.

---

© @lur_can. Todos los derechos reservados.

Los datos y carteles de películas y series vienen de TMDB. Este producto usa la API de TMDB, pero no está avalado ni certificado por TMDB.
