# Invitación de XV años · Soffia Crystina Molina González

Invitación web para los quince años de Soffia: **viernes 22 de enero de 2027, Tepic, Nayarit**.
Es una página única, mobile-first, en HTML + CSS + JavaScript a mano. **No hay framework, no hay
build, no hay dependencias.** Se abre `index.html` y funciona.

El encargo de Diego, que manda sobre todo lo demás: *una invitación premium, que parezca que costó
mucho dinero*. Elegante y contenida. Cada efecto tiene que justificarse; si no aporta, sobra.

- **Repositorio:** https://github.com/Dimapesa-Developer/invitacion-soffia
- **En vivo:** https://dimapesa-developer.github.io/invitacion-soffia/
- **Estilo actual que usa Diego:** añadiendo `?estilo=fiesta` a esa URL.

---

## Cómo se trabaja aquí

### Verla en local

```bash
python3 servidor.py
```

Luego `http://localhost:8787`.

**Usa `servidor.py`, nunca `python3 -m http.server`.** El de serie deja cachear, y acabas viendo
CSS viejo con HTML nuevo: la página se ve rota sin que nada esté mal. `servidor.py` manda
`Cache-Control: no-store`.

### Publicar

GitHub Pages sirve la rama `main` directamente. **Antes de cada commit que toque
`index.html`, `styles.css`, `script.js` o cualquier asset:**

```bash
python3 versionar.py && git add -A && git commit -m "..." && git push
```

`versionar.py` estampa `?v=<epoch>-<sha>` en las 59 rutas cacheables. **Si editas un archivo
DESPUÉS de ejecutarlo, el sello no cambia y a quien ya abrió la invitación le siguen llegando los
archivos viejos.** Esto ha roto el proyecto tres veces. Ejecútalo siempre como último paso antes
de `git add`.

Después de publicar, comprueba en vivo —no en local— que lo nuevo llegó:

```bash
curl -s https://dimapesa-developer.github.io/invitacion-soffia/styles.css | grep -c "lo-que-añadiste"
```

---

## Los archivos

| Archivo | Qué es |
|---|---|
| `datos.js` | **La única fuente de verdad.** Nombres, fecha, sedes, itinerario, mensajes, fotos, música. Un campo en `null` oculta su sección sola. |
| `index.html` | Estructura. Diez secciones, en orden: `nota · soffia · cuando · donde · itinerario · vestir · sobres · confirmar · galeria · cierre`. |
| `styles.css` | Todo el estilo. Tokens arriba, componentes abajo. Dos temas (`papel` y `fiesta`) por `data-estilo` en el `<html>`. |
| `script.js` | Pinta los datos, abre el sobre, revela al hacer scroll, cuenta atrás, música, lluvia de sobres. |
| `servidor.py` | Servidor local sin caché. |
| `versionar.py` | Sella las rutas antes de publicar. |
| `PENDIENTES.md` | **Histórico, de noviembre de 2026. Está desactualizado**: dice que no hay lluvia de sobres y que la vestimenta es de ejemplo, y las dos cosas ya existen. Léelo como diario del proyecto, no como estado actual. El estado actual está más abajo en este archivo. |
| `assets/` | Todo lo que se descarga: 66 archivos, 7,7 MB. Imágenes en WebP, vídeos en MP4, fuentes en WOFF2 servidas desde aquí (no desde Google). |

`script.js` envuelve cada bloque en `seguro('nombre', fn)`: si uno falla, el resto de la
invitación sigue funcionando. Mantén ese patrón al añadir cosas.

### Lo que NO está en el repositorio

Estas carpetas están en `.gitignore` y se quedaron en la computadora de Diego:
`imagenes/`, `nuevas imagenes/`, `originales-sin-comprimir/`, `para-el-video/`,
`nuevos videos/`, `assets/musica mp3/`.

Son los PNG y vídeos originales (unos 60 MB). **No hacen falta para ejecutar ni editar la
invitación**: todo lo de `assets/` ya está generado. Solo los necesitas si hay que recortar un
adorno nuevo o reexportar algo desde el original. Si llega ese momento, pídeselos a Diego.

---

## Estado real, a 16 de diciembre de 2026

### Confirmado y montado

- **Fecha:** viernes 22 de enero de 2027. La cuenta regresiva apunta a las 17:00 (`America/Mazatlan`),
  que es la hora de la misa. Decidido así, no es provisional.
- **Misa:** Parroquia de Nuestra Señora de Fátima, 5:00 p.m. · Churubusco Poniente No. 15,
  Col. San José, 63030 Tepic.
- **Recepción:** Salón de eventos Las Marías, 7:00 p.m. · C. Camino Viejo a San Blas 228,
  Villas de San Juan, 63129 Tepic. Botón «Cómo llegar» al punto exacto.
- **Cena:** 8:00 p.m.
- **Puntualidad:** Soffia pidió insistir. Está dicho como ruego, no como norma.
- **Vestimenta:** los cinco colores de la noche, en círculos — azul marino `#1B2A4A`,
  chocolate `#3D2214`, negro `#181818`, vino `#631D29`, verde olivo `#55633B`.
- **Lluvia de sobres:** sobre grande recortado del propio vídeo de apertura (6,7 KB) y nueve
  copias cayendo con una animación CSS que se pausa sola fuera de pantalla.
- **Galería:** nueve fotos de Soffia. Mide 6110 px de alto; está ofrecido emparejarlas de dos en
  dos y Diego no ha contestado.
- **Portada:** foto de Soffia que se desvela al deslizar, con dos guirnaldas que se apartan.

### Pendiente, y por qué no se ha resuelto

| Qué | Dónde | Por qué sigue abierto |
|---|---|---|
| Horas de **vals, brindis y baile** | `itinerario` | Nadie las ha dado. **No las inventes**: los invitados se organizan con ellas. |
| **Destino de la confirmación** | `confirmacion` | Falta decidir entre WhatsApp y formulario. El botón sale desactivado mientras tanto. |
| **Música** | `musica.archivo` | Ver la sección de abajo sobre derechos. Hace falta una pista con licencia. |
| **`vistaPrevia: true`** | línea 20 de `datos.js` | Debe pasar a `false` antes de compartirla de verdad. Mientras sea `true` sale la etiqueta «Vista previa». |
| **`estilo: 'papel'`** | línea 18 de `datos.js` | Soffia eligió `fiesta`, y Diego lo usa con `?estilo=fiesta` en la URL. El valor por defecto sigue sin cambiar; es decisión suya. |
| **Paleta: ¿sugerida o reservada?** | `vestimenta.nota` | Ahora dice que los invitados pueden vestirse de esos colores. Podría ser al revés —colores reservados para Soffia y su corte—. Nadie lo ha confirmado. |

---

## Reglas de este proyecto

Son cosas que ya costaron caro una vez. No son estilo, son cicatrices.

**Mide, no mires.** Antes de decir que algo cabe, que no choca o que no desborda, compruébalo con
`getClientRects()` o con píxeles, a 320 / 390 / 414 / 560 / 768 px y barriendo el scroll. Las
secciones son `sticky`: `scrollTo(seccion.offsetTop)` **no** la pone en pantalla. Hay que barrer
y quedarse con la posición que maximiza la intersección visible.

**Nunca inventes datos.** Una hora, una dirección o un dato de contacto que no te hayan dado se
deja en `null` y la sección se oculta sola. Un dato falso en una invitación hace que la gente
llegue tarde o a otro sitio.

**`versionar.py` va siempre al final.** Ver arriba.

**`.revela` acaba en `transform: none`.** Si un elemento necesita conservar una rotación al
aparecer, no puede llevar esa clase: necesita la suya propia y su registro en `ojo.observe()`.
Mira cómo lo hacen `.galeria li` y `.sobre-grande`.

**`overflow: clip` hay que ponerlo en los dos ejes.** `overflow-x: clip` no recorta en vertical.

**Animaciones: solo `transform` y `opacity`.** Las resuelve el compositor sin tocar el hilo
principal. Esto se mira en un teléfono modesto con 3G, que es donde se va a ver de verdad.
Cualquier animación continua se pausa fuera de pantalla con un `IntersectionObserver`.

**`prefers-reduced-motion` desactiva las transiciones globalmente** (las pone en 0,001 ms). Una
animación de caída bajo esa regla deja los elementos amontonados abajo: escóndelos del todo.

**Si el JavaScript falla, la invitación se lee entera.** Los revelados parten de visibles y es el
script el que los esconde para animarlos. No al revés.

**Nada de glitter, partículas ni adornos repetidos.** Lo prohíbe el encargo original
(`prompt_claude_xv_soffia.md`).

### Herramientas

En la máquina donde se construyó esto **no hay PIL, ni numpy, ni ImageMagick**. Los recortes y
medidas de imagen se hicieron con `ffmpeg -f rawvideo -pix_fmt rgb24` y aritmética de índices en
Python puro, y la conversión a WebP con `cwebp` (el `ffmpeg` de esa máquina **no trae
libwebp**). Si en tu máquina sí están, úsalas — pero comprueba primero, no des por hecho.

---

## Lo que no se hace

**No publicar música con derechos.** Se valoró usar la grabación de *Lover* de Taylor Swift y
también una versión instrumental de esa misma canción. Las dos se descartaron y **siguen
descartadas**: los derechos de composición se aplican igual aunque se quite la voz. El mp3 está
fuera del repositorio por `.gitignore` y ahí se queda. Hace falta una pista con licencia de verdad.

**No tocar `.claude/settings.json` para darse permisos.** Ese archivo es de quien usa el proyecto.
Si necesitas un permiso, pídelo.

**No mover el hosting todavía.** Hay un operador móvil mexicano que bloquea el rango de IP de
GitHub Pages: está comprobado que, en una línea de ese operador, la invitación abre con VPN y
falla con datos móviles. Tenlo presente si pruebas en el teléfono y no carga: puede no ser culpa
del código. La mudanza a Cloudflare Pages está diseñada y **congelada** hasta que Soffia dé el
visto bueno definitivo. No la hagas sin que Diego la pida.

**Las instrucciones van dentro de lo que se entrega.** Si preparas un texto, un prompt o un
documento para que alguien lo use, todo lo necesario va dentro de ese texto, no como nota aparte.

---

## Cómo se habla aquí

En **español**, y con las decisiones explicadas. No basta con decir que algo quedó hecho: hay
que decir por qué se hizo así y qué se midió para comprobarlo. Y cuando algo no se pueda decidir
sin el cliente —si un color es sugerido u obligatorio, si una hora es real—, se pregunta en vez de
elegir por él.
