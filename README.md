H2O Skin

Skin FHD para receptores Enigma2 con OpenATV y OpenSPA. Por @lur_can.

• El color de toda la interfaz cambia con el programa que estás viendo, o se queda fijo si lo prefieres.
• Barra principal: Cine, Línea o Tarjeta.
• Segunda barra: Cine, Franja, Agenda o Datos.
• Lista de canales: Cine, Mosaico o Tira.
• Menús: Lista, Fichas o Lateral. En OpenSPA, además: Barra, Iconos o Panel.
• Pantalla Inicio en OpenATV: la tele, las próximas grabaciones, el disco, la antena y lo que tienes a medias.

Los dos paquetes

Paquete	Para qué sirve
H2O Skin	El skin. Funciona solo.
H2O Guía	Opcional. La guía de Movistar+ y las carátulas. Sirve también con otros skins.

Para los carteles de TMDB hace falta una clave propia y gratuita de themoviedb.org. Los paquetes no llevan ninguna clave.

Instalar

1. Descarga los dos archivos .ipk de la última publicación y súbelos a /tmp del receptor.
2. En una terminal del receptor:

opkg install /tmp/H2O_Guia_*_all.ipk /tmp/H2O_Skin_*_all.ipk

3. Reinicia la interfaz.
4. Abre el plugin H2O Skin y pulsa el botón verde para ponerlo.

Actualizar

Plugins › H2O Skin › Actualizar. Descarga la versión nueva, la comprueba y pregunta antes de instalar.

Quitar

Elige antes otro skin en los ajustes del receptor. Después:

opkg remove enigma2-plugin-skins-h2oskin
opkg remove enigma2-plugin-extensions-h2oguia

© @lur_can. Todos los derechos reservados.

Los datos y carteles de películas y series vienen de TMDB. Este producto usa la API de TMDB, pero no está avalado ni certificado por TMDB.
