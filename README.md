# Calculadora PLPP-01 — medición del ángulo A-B-C

Página estática, **sin backend y sin almacenamiento**. Mide el ángulo de ascenso sobre una
foto de la curva PPG y entrega **una línea de texto** que se pega en AppSheet.

**Publicada en:** https://hemodinamiath-collab.github.io/plpp-medicion/

No envía nada a ningún servidor: todo el cálculo ocurre en el navegador. La foto nunca sale
del teléfono y no se guarda.

```
index.html    la app completa (HTML + CSS + JS, sin dependencias)
manifest.json para instalar como PWA
sw.js         caché offline (solo se activa en HTTPS)
icon.svg      icono
```

No requiere build, ni npm, ni CDN. Funciona abriendo `index.html` con doble clic.

---

## 1. Uso

1. Abrir la página. Si viene de AppSheet, el `id_estudio` ya está escrito (`?id=`).
2. Importar la **misma foto** que se adjuntó en AppSheet (galería, cámara, arrastrar o
   `Ctrl+V`).
3. Marcar **A** (pie del pulso), **B** (flanco de ascenso) y **C** (punto de referencia
   **debajo del ápice**: en la línea base y a la derecha de B). Se pueden arrastrar para corregir.
4. Revisar las advertencias: orden A→B→C, línea base horizontal, rango 5–175°, ID válido.
5. **Copiar código** y pegarlo en la fila de `Mediciones` de AppSheet, campo `medicion_raw`.

El resultado primario es el ángulo en **A**. El **índice de forma** (%sístole) es el
co-desenlace invariante a la escala:

```
S = cot(A) / (cot(A) + cot(C)) = 100 / (1 + tan A / tan C)     solo si A < 90 y C < 90
```

Un estiramiento horizontal de la imagen cambia el ángulo en grados, pero **no** cambia `S`.
Si la asociación aparece en el ángulo y desaparece en `S`, es un artefacto de captura.

---

## 2. Formato del código

```
PLPP2|PLPP-A1B2C3|584|712|504|312|10:10;50:5;90:10|1920x1080|OBS-01|original|2026-11-25|2.1|OK|0AC3X7E
```

| # | Campo | Contenido |
|:--:|---|---|
| 1 | marca | `PLPP2` |
| 2 | `id_estudio` | `PLPP-` + 6 caracteres |
| 3 | ángulo A | décimas de grado (`584` = 58,4°) |
| 4 | ángulo B | décimas |
| 5 | ángulo C | décimas |
| 6 | índice de forma | décimas de % (`312` = 31,2 %) |
| 7 | puntos | `Ax:Ay;Bx:By;Cx:Cy` en píxeles de la imagen original |
| 8 | dimensiones | `ancho x alto` |
| 9 | observador | `OBS-01` |
| 10 | momento | `original` / `inter_observador` / `retras_2sem` |
| 11 | fecha | `AAAA-MM-DD` |
| 12 | versión | `2.1` |
| 13 | estado | `OK` o `REVISAR` |
| 14 | checksum | FNV-1a/32 en base36 de los 13 segmentos previos |

**Sin comas.** Las coordenadas usan `:` y `;` para que el código no rompa un CSV aunque se
pegue sin entrecomillar.

**El checksum no es seguridad.** Detecta que el texto se copió incompleto o se alteró. Si no
coincide, `scripts/ingesta_watch.py` conserva lo que pudo leer y marca la medición
`calidad_medicion = revisar` con el motivo; no inventa ni descarta datos.

`scripts/ingesta_watch.py` y esta página implementan el mismo checksum. Si se cambia el
formato, hay que cambiar los dos y subir la versión.

---

## 3. Publicación en GitHub Pages

Ya está publicada. Para republicar tras un cambio: subir el archivo al repo y esperar el
build (~1 minuto).

> **Cómo publicar desde esta máquina (2026-12-03).** `git push` usa la credencial guardada
> de la cuenta personal `electrofisiohigueras`, que **no tiene permiso de escritura** sobre
> `hemodinamiath-collab/plpp-medicion` (GitHub responde 403). Opciones:
> (a) subir los archivos por la **web de GitHub** con la cuenta `hemodinamiath-collab`
> (Add file → Upload files → Commit changes), o
> (b) dar permiso de escritura a la cuenta personal en *Settings → Collaborators*, o
> configurar `git credential-manager` con la cuenta de la organización.

Si otro equipo necesita publicarla de cero:

1. Repositorio **público** con el contenido de esta carpeta en la raíz.
2. **Settings → Pages → Source: Deploy from a branch**.
3. Rama `main`, carpeta `/ (root)`.
4. La URL queda `https://<usuario>.github.io/<repo>/`.

> La calculadora **no contiene datos de pacientes**. No publicar el repositorio del estudio
> completo: solo esta carpeta.

En AppSheet, crear una acción sobre `Pacientes_PPG`:

```appsheet
LINKTOURL(
  "https://<usuario>.github.io/<repo>/?id=" & ENCODEURL([id_estudio]) &
  "&obs=" & ENCODEURL([observador_1])
)
```

---

## 4. Verificar el checksum

```powershell
cd "C:\Users\LABOR\Documents\PANCHO\PLETISMO-PPG 2.0"
.\.venv\Scripts\python.exe scripts\ingesta_watch.py --codigo "PLPP2|PLPP-A1B2C3|584|712|504|312|10:10;50:5;90:10|1920x1080|OBS-01|original|2026-11-25|2.1|OK|0AC3X7E"
```

Debe imprimir `"errores": []` y los ángulos en grados.

Pruebas geométricas de referencia:

| Triángulo | A | B | C | Σ | S |
|---|---|---|---|---|---|
| A(0,0) B(50,−50) C(100,0) | 45° | 90° | 45° | 180° | 50 % |
| A(0,0) B(100,−50) C(100,0) | 26,57° | 63,43° | 90° | 180° | no calculable |

---

## 5. Limitaciones

- **El ángulo en grados depende de la escala horizontal** (velocidad de barrido, ganancia,
  recorte, relación de aspecto). Por eso se registra `velocidad_barrido`, `ganancia` y
  `resolucion_px`, y se reporta el índice de forma como co-desenlace.
- La medición es manual: tres toques. No hay detección automática del pulso.
- No corrige la inclinación de la línea base; solo advierte si `|y_C − y_A|` supera el 5 %
  de la altura.
- La imagen se decodifica en el teléfono. Fotos de más de ~20 MP pueden tardar unos
  segundos en equipos antiguos.
