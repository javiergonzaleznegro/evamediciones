# Toma de medidas · Eva Textil Hogar

Aplicación interna para tomar medidas de estores, cortinas y rieles en casa del
cliente y generar un PDF por estancia, listo para enviar al proveedor.

**Versión actual: v1.3.9**

---

## Qué hace

- Una ficha por estancia con todos los campos fijos, para que no se olvide ninguno.
- Cada artículo (estor enrollable, noche y día, estor veneciano, estor con varilla, cortina o visillo, visillo con cejilla, cortina vertical, enagua, riel) muestra solo sus propios campos.
- Distingue de forma obligatoria **ancho de tejido** y **ancho de mecanismo**.
- Dibuja el esquema con las cotas según se escriben las medidas.
- Genera un **PDF A4 por estancia** con el formato de las hojas de siempre.
- Permite **pasar un trabajo a medias** de un dispositivo a otro en un archivo `.txt`.
- Botones **A− / A+** para agrandar la letra; el tamaño elegido se recuerda.
- Funciona **sin cobertura** una vez abierta la primera vez.

## Dónde se guardan los datos

En el propio dispositivo, en el navegador. **No se sube nada a internet ni a
ningún servidor.** Publicar este repositorio expone solo el programa, nunca los
datos de clientes. Al pulsar «Empezar un trabajo nuevo» se borra lo que hubiera.

---

## Publicar con GitHub Pages

1. Repositorio: `javiergonzaleznegro/evamediciones`, **Public** (el nombre `eva-medidas` solo se usa como prefijo interno de la caché).
2. Subir estos archivos a la raíz (`Add file` → `Upload files` → `Commit changes`):
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `README.md`
3. `Settings` → `Pages` → en **Source** elegir `Deploy from a branch`,
   rama `main` y carpeta `/ (root)` → `Save`.
4. Esperar uno o dos minutos. La dirección será:
   `https://javiergonzaleznegro.github.io/evamediciones/`

## Instalar en el móvil o la tablet

1. Abrir esa dirección con **Chrome** (Android).
2. Menú `⋮` → **Añadir a pantalla de inicio**.
3. Aparece con su icono y se abre a pantalla completa, como cualquier app.

---

## Actualizar a una versión nueva

1. Subir el `index.html` nuevo **con el mismo nombre**, encima del anterior.
2. En `sw.js`, cambiar la línea `const CACHE = "eva-medidas-vX.Y.Z";` al número
   de la versión nueva. Sin esto, los dispositivos pueden seguir con la copia
   antigua guardada.
3. Comprobar en el móvil: abrir la app y mirar el número de versión al final de
   la página. Si no ha cambiado, cerrarla del todo y volver a abrirla.

## Historial de versiones

| Versión | Cambios |
|---|---|
| v1.0.0 | Primera versión: fichas por estancia, esquema con cotas, PDF por estancia, borradores en `.txt`, icono propio. |
| v1.1.0 | Se puede desmarcar una opción pulsándola otra vez. Botones fuera de la barra fija. Logotipo real en la cabecera e iconos en secciones y botones. |
| v1.2.0 | Fecha en casilla de texto con botón «Hoy» (el calendario de Android se desbordaba). Cabecera de tamaño fijo. Esquema que se adapta al ancho disponible. |
| v1.2.1 | Icono con la regla de cinco marcas y en azul #0060C0, con más contraste. |
| v1.3.0 | Cada artículo abre su propio menú con sus datos: cortina o visillo, visillo con cejilla, cortina vertical, noche y día y enagua. La enagua de capa calcula sola sus medidas (mesa + 2×alto − 4 cm) y dibuja la forma de la mesa. |
| v1.3.1 | Pestañas plegables: «Datos del trabajo» y cada estancia se pliegan tocando su cabecera. Al cargar un trabajo con varias estancias, vienen plegadas con su nombre a la vista. |
| v1.3.2 | Apuntes de Miguel: tubo 18/28/43 mm; «Estor exterior» sustituido por «Estor veneciano» y «Estor con varilla» (sin salida, motor, tubo ni guías; tipo de mecanismo cordón/cadeneta/oculto). Cortina: alto suelo/techo bajo el ancho mecanismo, vuelo en metros en el dibujo y línea de puntos si es partido. Visillo con cejilla: acabado cejilla+bastilla o bastilla abierta, con sus cm en el dibujo; sin riel. Vertical: color del mecanismo. Enagua: «alto de la mesa», alto de la enagua = alto mesa − 2, dibujo de la tapa; formas «canto romo» y «petaca» de lados curvos. Riel: proveedor. Dibujo en SVG. |
| v1.3.3 | Estor veneciano: número de cintas. Enagua de machos: se indica que no tiene fórmula fija (confirmado por Miguel). |
| v1.3.4 | (entregada, no publicada) Cabecera de estancia solo con número, nombre y flecha; Duplicar y Borrar pasan a la primera línea del cuerpo. Con la letra grande en móvil, los botones tapaban el nombre y se salían del recuadro. |
| v1.3.5 | Entregada, no publicada. Consolida los cambios de v1.3.4, corrige el README al repositorio real `evamediciones` y deja `validador.js` solo en Drive. |
| v1.3.6 | PDF de Cortina o visillo: ANCHO MECANISMO y ALTO SUELO/TECHO pasan debajo de METROS DE TELA, en ese orden, según corrección de Miguel del 25/09/2026. |
| v1.3.7 | PDF: las OBSERVACIONES pasan justo debajo de las líneas del artículo, antes de los recuadros (medidas de la enagua, tejido), según indicación de Miguel del 11/11/2026 sobre una hoja de enagua. Supuesto anotado: se aplica a todos los artículos, porque la hoja es la misma para todos. El borrador `.txt` no cambia. |
| v1.3.8 | Enagua de capa (07/12/2026): alto de la enagua = alto de la mesa − 3 cm (antes − 2), y las medidas bajan con él: medida de la mesa + 2 × alto de la enagua (= 2 × alto de la mesa − 6 cm; antes − 4). La fórmula vive en un solo sitio. Supuesto anotado: el alto de la enagua con − 3 también se muestra en las de machos, como antes el − 2; sus medidas siguen sin fórmula. Tapa ovalada: lados largos rectos y cortos en semicírculo (antes, óvalo). La redonda no cambia. |
| v1.3.9 | Enagua de machos (08/12/2026): el alto de la enagua sigue siendo alto de la mesa − 2 cm; solo la de capa resta 3. Anula el supuesto de v1.3.8. La v1.3.8 llegó a Drive pero no se publicó. |
