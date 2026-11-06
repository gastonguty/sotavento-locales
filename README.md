# Sotavento Living — páginas de los locales

Acá viven las páginas de cada local de Sotavento. Cada ciudad tiene **su propia carpeta** y se ve
dentro del sitio oficial:

| Carpeta | Versión | Se ve en |
|---|---|---|
| `pergamino1/` | v1 (mismo estilo que el sitio) | https://sotaventoliving.com.ar/pergamino1 |
| `pergamino2/` | v2 (estilo nuevo, con el armador) | https://sotaventoliving.com.ar/pergamino2 |
| `neuquen1/` | v1 | https://sotaventoliving.com.ar/neuquen1 |
| `neuquen2/` | v2 | https://sotaventoliving.com.ar/neuquen2 |

Las dos versiones de cada ciudad están para probar cuál funciona mejor con la pauta.

**Todo lo que guardan acá se publica solo, en uno o dos minutos.** No hace falta pedirle nada a nadie.

## Cómo cambiar algo (sin instalar nada)

1. Entrá a este repositorio en github.com con tu usuario.
2. Abrí la carpeta de tu ciudad y después `index.html`.
3. Tocá el **lápiz** (arriba a la derecha), hacé el cambio y apretá **Commit changes**.
4. Esperá un par de minutos y recargá la página de tu ciudad.

Si trabajan con Claude, pueden pasarle el `index.html`, pedirle el cambio y pegar el resultado.

## Cómo subir fotos

Dentro de la carpeta de tu ciudad, entrá a `img/` → **Add file → Upload files**. En la página, la foto
se usa así: `img/nombre-de-la-foto.webp`. Conviene subirlas livianas (menos de 300 KB, formato webp o jpg).

## Lo que falta completar

- **El WhatsApp de cada local.** Hoy todas las páginas mandan al WhatsApp central de Sotavento
  (`5491149715679`), y ese número aparece **entre 10 y 15 veces** en cada página (botones, menú y,
  en la v2, también el armador). Hay que cambiarlo **en todas**: lo más fácil es pedirle a Claude
  "reemplazá 5491149715679 por <número del local> en todo el archivo". **Ojo con el formato:**
  `549` + código de área sin 0 + número sin 15. Ejemplo, un celular de Pergamino (02477) 15 123456:
  `5492477123456`. Si falta el **9** después del 54, WhatsApp dice que el número no es válido.
- **La dirección del showroom de Neuquén** (la de Pergamino ya está).
- El mail de contacto de cada local, si tienen uno propio (hoy dice `hola@sotaventoliving.com.ar`).

## Reglas para que nada se rompa

- Todo lo de una ciudad, **adentro de su carpeta**. Las fotos se nombran `img/...`, nunca `../img/...`.
- No borren la línea `<script src="/js/analytics.js" defer></script>`: es la que mide las visitas
  y los contactos para las campañas.
- **¿Una ciudad o una versión nueva?** Creen la carpeta copiando una existente y avísennos: hay
  que habilitar la dirección (es un minuto de nuestro lado).
