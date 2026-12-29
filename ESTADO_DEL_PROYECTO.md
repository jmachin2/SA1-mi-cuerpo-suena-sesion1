# ESTADO DEL PROYECTO — Música · 1.º de Primaria

**Repositorio oficial:** https://github.com/jmachin2/SA1-mi-cuerpo-suena-sesion1  
**Web:** https://jmachin2.github.io/SA1-mi-cuerpo-suena-sesion1/  
**Rama principal:** `main`  
**Revisión documental inicial:** 3 de noviembre de 2026

> Este documento es el punto de continuidad del proyecto entre conversaciones. Refleja los archivos localizados en GitHub, no certifica por sí solo que GitHub Pages haya terminado cada despliegue. Antes de modificar archivos, volver a consultar el árbol y el último commit de `main`.

## Identidad y alcance

Web para conducir sesiones musicales en 1.º de Primaria, diseñada para el uso en clase y pizarra digital. Las **cuatro sesiones existentes se consideran contenido pedagógico conservado**. La documentación no autoriza a modificar sus actividades, textos, imágenes, audios, tiempos, navegación o evaluación sin una petición expresa.

El nombre del repositorio contiene «sesion1» por razones históricas, pero aloja **las sesiones 1, 2, 3 y 4**. No renombrar el repositorio sin planificar redirecciones y revisar enlaces externos.

## Sesiones existentes

| Sesión | Título | Entrada en el repositorio | URL pública prevista |
|---|---|---|---|
| 1 | Mi cuerpo suena | `sesion1.html` | [Sesión 1](https://jmachin2.github.io/SA1-mi-cuerpo-suena-sesion1/sesion1.html) |
| 2 | Mi cuerpo tiene pulso | `sesion2/index.html` | [Sesión 2](https://jmachin2.github.io/SA1-mi-cuerpo-suena-sesion1/sesion2/) |
| 3 | Mi voz saluda | `sesion3/index.html` | [Sesión 3](https://jmachin2.github.io/SA1-mi-cuerpo-suena-sesion1/sesion3/) |
| 4 | Caminamos con la Pandorga | `sesion4/index.html` | [Sesión 4](https://jmachin2.github.io/SA1-mi-cuerpo-suena-sesion1/sesion4/) |

### Sesión 4 — nueva sesión (15/11/2026)

- Ruta: `sesion4/index.html`. Siete pantallas: presentación, escucha de La Palma, pasos y pulso, percusión corporal, dirección, cierre y evaluación.
- Vinculación pedagógica: SA1, recepción de música canaria y seguimiento del pulso; criterios de referencia 1.1 y 1.2.
- Carpeta de origen: [Letra P en Google Drive](https://drive.google.com/drive/folders/1ivLT8DZe4aUR75MprPoqSmgk88n6to_l).
- Se localizó la base orquestal `orquestal de la Pandorga palmera - BASE MUSICAL orquestal  (1) (1).mp3` y otros audios. **El MP3 no quedó incorporado a GitHub**, porque la transferencia dio error. La web ofrece el enlace al archivo de Drive y un control «Cargar MP3» para reproducir una copia local. No se debe afirmar que la música se reproduce automáticamente sin descarga.
- Pulso generado por la web: metrónomo didáctico con control de velocidad, independiente de la grabación; no se ha medido el tempo de la polca.
- Evaluación: registro en el navegador, exportación CSV y ficha imprimible, sin conexión automática con Google Sheets.
- La identidad de la Pandorga y la Danza de los Enanos se distingue expresamente: el recurso escolar asocia el cuento de la Pandorga con música relacionada con los Enanos; no se propone una danza tradicional auténtica.
- **Revisión visual 15/11/2026:** siete pantallas rediseñadas con consignas cortas y retos interactivos para el alumnado: huellas con pulso, elección de percusión corporal, dirección por señales, creación e interpretación de una secuencia de cuatro pulsos. Ayuda docente separada, evaluación y ficha mantenidas. MP3 de Drive incrustado, pendiente de comprobación real de permisos y reproducción en GitHub Pages.
- La navegación, los audios y la impresión requieren comprobación práctica en el aula.

### Sesión 3 — estado observado

- La página contiene **7 pantallas**, incluida una pantalla final de evaluación.
- La evaluación docente incluye indicadores 1–4, guardado local en el navegador, exportación CSV y opciones de impresión. **Ese guardado no sincroniza automáticamente con Google Sheets ni con GitHub.**
- Recursos MP3 locales existentes: `sesion3/el-cuco-modelo.mp3`, `sesion3/el-cuco-cancion.mp3`, `sesion3/hablo-o-canto.mp3` y `sesion3/rap-de-la-semilla.mp3`.
- Los videos externos de YouTube pueden necesitar conexión a Internet; los MP3 locales no.
- La rúbrica de aula del Google Sheets «ANOTACIONES DE CLASE», pestaña **MUSICA**, es un registro independiente: https://docs.google.com/spreadsheets/d/1FcmNTAAs2vT47S7zkXs0DKbrN4ygy4BBpcGUtdoCQmk/edit#gid=1193601695. **No copiar nombres, notas ni información personal del alumnado a este repositorio público.**

## Estructura REAL del repositorio (sin reordenarla)

```text
/
├── index.html                   # Portada de las tres sesiones
├── sesion1.html                # Sesión 1
├── sesion2/
│   └── index.html              # Sesión 2
├── sesion3/
│   ├── index.html              # Sesión 3, incluye evaluación
│   ├── el-cuco-cancion.mp3
│   ├── el-cuco-modelo.mp3
│   ├── hablo-o-canto.mp3
│   └── rap-de-la-semilla.mp3
├── sesion4/
│   └── index.html              # Sesión 4, escucha y movimiento
├── app.js                      # Código de la web original / sesión 1
├── styles.css                  # Estilos de la web original / sesión 1
├── *.png                       # Ilustraciones originales en la raíz
├── *.mp3                       # Audios originales en la raíz
├── download                    # Archivo vacío preexistente
├── README.md                   # Guía del repositorio
├── ESTADO_DEL_PROYECTO.md      # Estado y decisiones
└── PROCEDIMIENTO_ACTUALIZACION.md # Cómo editar y publicar
```

Las ilustraciones y audios de la raíz, y el HTML de las sesiones 1 y 2, **se mantienen tal como están**. La estructura anterior describe los archivos; no representa un plan de moverlos a otras carpetas.

## Decisiones consolidadas

1. **GitHub es la fuente oficial del código y los recursos de la web.** No crear variantes paralelas como versión maestra ni reemplazar la web con un ZIP independiente.
2. **Publicación mediante GitHub Pages** en la URL del repositorio; comprobar la configuración actual en Settings → Pages antes de cambiarla.
3. **Edición conservadora:** identificar el archivo afectado, editar solamente lo solicitado y conservar intactos los demás.
4. **Los archivos multimedia se referencian por rutas relativas** cuando están alojados dentro del repositorio. No depender de enlaces de Google Drive como única reproducción.
5. **Diseño didáctico:** primera infancia, legible en pizarra, botones claros, pantalla adaptable, imágenes amables y música audible con controles.
6. **Evaluación:** observación de la ejecución, actividades vocales/rítmicas, artefactos imprimibles y escala 1–4 con interpretación explícita; mantener los datos personales fuera del repositorio.
7. **Nada de datos privados en GitHub público:** no subir listados de alumnos, puntuaciones, CSV de evaluación, credenciales ni grabaciones identificables.

## Comprobaciones después de cada modificación

- La portada abre las sesiones 1, 2, 3 y 4.
- La navegación anterior/siguiente y el modo pantalla completa siguen funcionando.
- No hay botones superpuestos ni controles cortados en ordenador o pizarra.
- Las imágenes cargan sin enlaces rotos.
- Los MP3 de la sesión 3 se pueden iniciar y detener; el audio no se reproduce simultáneamente de forma accidental.
- La pantalla 7/7 de sesión 3 permite abrir evaluación, usar la escala 1–4 y generar impresión/CSV.
- GitHub Pages publica el commit esperado; no confundir «commit guardado» con «web publicada y verificada».
- Verificar en ventana privada o con recarga forzada si se sospecha caché.

## Pendiente / futuras tareas

- Confirmar desde Settings → Pages la fuente de publicación (rama/carpeta o workflow); el árbol del repositorio no demuestra por sí solo cuál está configurada.
- Validar la web publicada en los navegadores y tamaños de pantalla que se usan en el aula.
- Incorporar sesiones futuras **solo cuando se soliciten** y enlazarlas desde la portada.
- Mantener este documento actualizado cuando cambien las rutas o los recursos.

## Continuar en un chat nuevo

> Trabaja sobre `jmachin2/SA1-mi-cuerpo-suena-sesion1` como fuente oficial. Lee `README.md`, `ESTADO_DEL_PROYECTO.md` y `PROCEDIMIENTO_ACTUALIZACION.md`, inspecciona la rama `main` antes de editar y conserva las tres sesiones y todos sus recursos. Modifica únicamente lo que pida y verifica tanto el commit como GitHub Pages.

## Registro de documentación

- **2026-11-15 (mejora):** rediseño interactivo y visual de la sesión 4, con menos texto visible y tareas corporales accionables. No afecta a S1–S3.
- **2026-11-15:** sesión 4 creada, portada enlazada, recursos de la letra P localizados en Drive; falta verificar GitHub Pages y transferir MP3 local, si procede.
- **2026-11-03:** documentación inicial del estado y del procedimiento de actualización segura, sin cambios pedagógicos ni reestructuración de los recursos.


## Segundo trimestre — SA2: Juntos hacemos música (29/12/2026)

- Nueva entrada `sa2/index.html` desde la portada raíz; se conservan las sesiones 1–4 sin modificar sus archivos.
- Semanas S17–S26 conforme a la Semana Vista de Música: 9 sesiones nucleares y S23 de recuperación. Seis pasos de 45 min en total en cada clase: ritmo (5), voz (5), enseñanza y práctica (10), cuaderno (5), arreglo (17), evidencia (3).
- `sa2/sesiones.js` contiene contenidos y recursos de la planificación; `sa2/sa2.css` contiene estilos. Vídeos de YouTube mediante reproductor oficial de carga voluntaria, con enlace alternativo; enlaces a fuentes externas no YouTube. No se descargan ni se reproducen automáticamente grabaciones.
- `sa2/Cuaderno_de_Musica_1_Primaria_2_trimestre.pdf`: versión de 18 páginas, fichas P1–P9, cancionero, repertorio complementario y guía. Se enlaza la página pertinente de cada semana.
- Fuente: [Semana Vista Música](https://docs.google.com/document/d/1GPl2pEOgrDsp7VYnSZ5mVBlu48E9jh7lvO6kPQGfHh8/edit). No se registran datos del alumnado en la web. Verificar despliegue, permisos de reproducción de YouTube y navegador PDF en el aula.
