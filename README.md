# Sotavento Living — páginas de los locales

Acá viven las páginas de cada local de Sotavento. Cada ciudad tiene **su propia carpeta** y se ve
dentro del sitio oficial. Quedó **una sola versión por ciudad** (la del armador «Armá tu galería»):

| Carpeta | Qué es | Se ve en |
|---|---|---|
| `neuquen/` | **Página definitiva de Neuquén** (la que posiciona en Google) | https://sotaventoliving.com.ar/neuquen/ |
| `pergamino/` | **Página definitiva de Pergamino** | https://sotaventoliving.com.ar/pergamino/ |
| `neuquen2/` | Copia de `neuquen/` en la dirección vieja (a la que hoy apuntan los anuncios) | https://sotaventoliving.com.ar/neuquen2/ |
| `pergamino2/` | Copia de `pergamino/` en la dirección vieja | https://sotaventoliving.com.ar/pergamino2/ |
| `neuquen1/`, `pergamino1/` | Versión anterior (v1). No se mejora más | https://sotaventoliving.com.ar/neuquen1/ · `/pergamino1/` |

Las carpetas viejas (`…1` y `…2`) no aparecen en Google (`noindex`) y le indican al buscador que la
página buena es la definitiva (`canonical`). Se borran cuando se complete el paso de abajo.

**Todo lo que guardan acá se publica solo, en uno o dos minutos.** No hace falta pedirle nada a nadie.

## Paso pendiente (Gastón): pasar a las direcciones nuevas

1. **Habilitar las direcciones** `/neuquen/` y `/pergamino/` en el sitio principal (hoy dan «no encontrada»).
2. Comprobar que https://sotaventoliving.com.ar/neuquen/ y https://sotaventoliving.com.ar/pergamino/ abren bien.
3. Recién ahí, **redirigir con 308** (permanente): `/neuquen1` y `/neuquen2` → `/neuquen/`; `/pergamino1` y
   `/pergamino2` → `/pergamino/`. No antes: si la dirección nueva no está habilitada, la redirección rompe
   lo que hoy está publicado y los anuncios.
4. Cambiar el destino de los anuncios a la dirección nueva y borrar las carpetas `neuquen1/`, `neuquen2/`,
   `pergamino1/` y `pergamino2/`.

Mientras tanto, en las copias `neuquen2/` y `pergamino2/` el enlace del pie a la otra ciudad
(`/pergamino/`, `/neuquen/`) da «no encontrada»: se arregla solo con el paso 1.

## Cómo cambiar algo (sin instalar nada)

Los `index.html` **se editan a mano**: son la fuente de verdad. El generador viejo
(`tools/build_landings.py`) quedó desactualizado y ya no se usa: si lo corren, pisa todos los arreglos.

1. Entrá a este repositorio en github.com con tu usuario.
2. Abrí la carpeta de tu ciudad (`neuquen/` o `pergamino/`) y después `index.html`.
3. Tocá el **lápiz** (arriba a la derecha), hacé el cambio y apretá **Commit changes**.
4. **Mientras existan las copias**, repetí el mismo cambio en `neuquen2/` o `pergamino2/`. Tienen que ser
   iguales a la definitiva salvo cuatro líneas del principio del archivo: `robots` (`noindex, follow`),
   `og:url`, `og:image` y `twitter:image` (que apuntan a la propia carpeta para que la vista previa al
   compartir funcione). El `canonical` apunta siempre a la definitiva.
5. Esperá un par de minutos y recargá la página de tu ciudad.

Si trabajan con Claude, pueden pasarle el `index.html`, pedirle el cambio y pegar el resultado.

## Cómo subir fotos

Dentro de la carpeta de tu ciudad, entrá a `img/` → **Add file → Upload files**. En la página, la foto
se usa así: `img/nombre-de-la-foto.webp`. Conviene subirlas livianas (menos de 300 KB, formato webp o jpg).

- **Una foto nueva va siempre con nombre nuevo.** Las imágenes quedan guardadas un año en el navegador
  de quien ya visitó la página (para que cargue rápido): si reemplazan una foto con el mismo nombre,
  esa gente sigue viendo la vieja. Súbanla con otro nombre y cambien el nombre en el `index.html`.
- Las fotos grandes tienen tres tamaños (`foto.webp`, `foto-1200.webp` y `foto-800.webp`) para que el
  celular baje la más chica. Si cambian una, hay que generar también las dos reducidas o sacar el
  `srcset` de esa imagen en el `index.html`.
- `img/compartir.jpg` (1200×630) es la imagen que se ve al compartir la página por WhatsApp o redes.

## De dónde viene cada contacto

Cada botón de WhatsApp termina el mensaje con una referencia, por ejemplo `(Ref. NQN-hero)` o
`(Ref. PGM-armador)`: la ciudad (`NQN` Neuquén, `PGM` Pergamino) y el botón (`hero`, `encabezado`, `menu`,
`barra`, `flotante`, `viento`, `armador`, `showroom`, `envio`, `proyecto`, `preguntas`, `catalogo`, `pie`,
`pie-contacto`). El mismo nombre está en el atributo `data-wa` de cada enlace, por si se quiere medir
desde `analytics.js`. No hace falta que el cliente lo borre: sirve para saber qué botón funciona.

## Lo que falta completar

- **El WhatsApp de cada local.** Hoy todas las páginas mandan al WhatsApp central de Sotavento
  (`5491149715679`), y ese número aparece **unas 15 veces** en cada página (botones, menú y el
  armador). Hay que cambiarlo **en todas**: lo más fácil es pedirle a Claude
  "reemplazá 5491149715679 por <número del local> en todo el archivo". **Ojo con el formato:**
  `549` + código de área sin 0 + número sin 15. Ejemplo, un celular de Pergamino (02477) 15 123456:
  `5492477123456`. Si falta el **9** después del 54, WhatsApp dice que el número no es válido.
- El mail de contacto de cada local, si tienen uno propio (hoy dice `hola@sotaventoliving.com.ar`).
- El teléfono fijo de Pergamino, si tienen (Neuquén ya muestra el suyo).
- Los horarios salen del inicio del sitio: Neuquén, lunes a viernes de 9 a 18 y sábados de 10 a 13;
  Pergamino, con cita previa. Si cambian, hay que cambiarlos en la portada, en el bloque del showroom,
  en la pregunta «¿Puedo ver los muebles antes de comprar?», en el pie y en los datos para Google
  (`openingHoursSpecification`, cerca del principio del archivo).

## Reglas para que nada se rompa

- Todo lo de una ciudad, **adentro de su carpeta**. Las fotos se nombran `img/...`, nunca `../img/...`.
- No borren la línea `<script src="/js/analytics.js" defer></script>`: es la que mide las visitas
  y los contactos para las campañas.
- No prometan en la página lo que el catálogo no trae: el PDF **no tiene precios**; los precios se pasan
  por WhatsApp.
- En el armador solo se ofrecen las líneas que tienen el juego completo para ese espacio. Para comedor
  hoy es solo Pacífico; Índico y Mediterráneo figuran como «consultar» hasta que Sotavento pase las piezas
  y medidas (se cambia en `window.LANDING`, cerca del final del archivo: `sets` y `kinds.comedor.consultar`).
- **¿Una ciudad nueva?** Creen la carpeta copiando una existente y avísennos: hay que habilitar la
  dirección (es un minuto de nuestro lado).
