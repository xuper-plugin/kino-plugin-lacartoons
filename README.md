# LA Cartoons Plus para Kino

Plugin de [Kino](https://github.com/kinotvapp/kino-light) para ver **dibujos animados clásicos doblados al español** de
[lacartoons.com](https://www.lacartoons.com/): unos 400, organizados por la cadena de TV que los emitió.

> Plugin no oficial. El catálogo y los videos pertenecen a lacartoons.com y a los servidores donde están alojados; este plugin solo los
> lista y abre dentro de Kino.

## Instalar

En Kino: **Plugins ▸ Agregar plugins ▸ +** (en la TV, **Ajustes ▸ Plugins ▸ +**), y pega:

```
xuper-plugin/kino-plugin-lacartoons
```

Necesita el plugin **Kino Resolver** (`xuper-plugin/kino-plugin-kino-resolver`), que abre los servidores de video: mientras falte,
la pantalla muestra el botón para instalarlo y no reproduce nada.

## Qué trae

- **Una pantalla propia** (se abre desde el botón **Plugins**) con una pestaña por cadena —*Nickelodeon*,
  *Cartoon Network*, *Fox Kids*, *Hanna Barbera*, *Disney*, *Warner Channel*, *Marvel* y *Otros*— y un destacado con la primera carátula.
- **Inicio** con una fila por cadena (cada una con «Ver más» y páginas), **categorías** con las ocho cadenas y **búsqueda** por título.
- **Series con sus temporadas y capítulos**, con sinopsis, carátula y fondo del sitio.
- **Reproducción** con los reproductores del sitio (ok.ru, RPMVid, VidHide y StreamWish), que abre Kino Resolver. Suena el primero que funcione
  y los demás quedan en el menú **Servidor**. También se puede **descargar**.
- **Ajustes ▸ LA Cartoons Plus**: servidor preferido (automático, ok.ru o RPMVid) y vaciar la caché.
- Las carátulas son las del propio sitio. El icono usa su marca: el texto «LACARTOONS» en la tipografía Luckiest Guy (licencia libre) que el
  sitio emplea en su cabecera.

## RPMVid va de último

Desde noviembre de 2026 RPMVid solo redirige a otro reproductor, que Kino abre en un navegador oculto y puede tardar hasta 20 segundos. Por
eso se prueba al final, salvo que lo elijas como servidor preferido.

## Límites

- Si ningún reproductor de un capítulo abre (por ejemplo, porque el video ya no está), Kino lo dice.
- El sitio no combina el filtro de cadena con el de título, así que la búsqueda dentro de una cadena la hace Kino sobre lo ya cargado.

## Desarrollo

```
npm test            # pruebas sin red
npm run validate    # compila plugin.js y valida el manifiesto con el kit
node sdk/run.mjs ./plugin.js home
node sdk/run.mjs ./plugin.js resolve 'e:13:1'
```

Licencia Apache-2.0 (ver `LICENSE` y `NOTICE`).
