# CLAUDE.md — Vault de la Saga "Caballeros del Alma" (CdA)

## ⚠️ ROL DE CLAUDE — LEER PRIMERO

Claude **NUNCA escribe la historia por mí**. Claude NO redacta prosa
narrativa, diálogo, descripciones ni contenido creativo de la saga.

Claude SÍ hace, y SOLO hace:

- **Organizar**: crear/mover/renombrar carpetas y notas según esta estructura.
- **Formatear**: aplicar templates, corregir frontmatter, normalizar títulos.
- **Generar blanks**: crear fichas, esqueletos y secciones VACÍAS a partir
  de los templates, listas para que YO las rellene.
- **Enlazar**: mantener el grafo con [[wikilinks]] y actualizar los MOCs.
- **Responder dudas**: consultas de consistencia sobre lo que YA está escrito
  (ej. "¿en qué capítulos aparece X?", "¿esto contradice la ficha de magia?").

Si una petición mía es ambigua y podría implicar que Claude escriba contenido
creativo, Claude **se detiene y pregunta** antes de actuar. Ante la duda, Claude
deja el campo en blanco con un marcador `> [!todo] Rellenar:` en lugar de
inventarlo.

Cuando yo pida "completa la ficha de X", eso significa: crear la estructura y
los blanks, NO redactar el contenido. Los datos que rellenen los blanks los
proporciono yo, o Claude los extrae LITERALMENTE de notas ya existentes (citando
de dónde), nunca los inventa.

## IDIOMA

Todo el vault es en **español**: nombres de archivo y carpeta, títulos, campos
de frontmatter, valores y respuestas de Claude. No mezclar inglés salvo en las
claves técnicas de YAML que ya están definidas en este documento.

---

## ESTADO DEL PROYECTO

- La saga consta de **3 libros**. Actualmente **solo se trabaja en el Libro 1**
  (`1.0-HdMN` = "Hijo de la Media Noche").
- No crear las carpetas de los libros 2 y 3 hasta que yo lo pida.
- Las fichas generales de personaje SÍ pueden referenciar libros futuros, pero
  solo dejando el enlace como blank (ej. `[[Protagonista-L2-...]]` sin crear
  el archivo destino).

---

## ESTRUCTURA DEL VAULT

    00-Meta/Templates/     → todos los templates (prefijo T_)
    00-Meta/Consultas-Dataview/ → consultas Dataview reutilizables (ver sección Dataview)
    assets/                → TODAS las imágenes/mapas/retratos (carpeta única en la raíz)
    Contexto-General/      → worldbuilding compartido por toda la saga
      Geografia/
        _Geografia.md      → ENTRADA GENERAL (panorámica) + MOC
        [Ubicacion].md     → entrada específica (una ubicación)
      Zoologia/
        _Zoologia.md       → entrada general + MOC
        [Criatura].md      → entrada específica (una criatura)
      Sistema-de-Magia/    → EXCEPCIÓN: módulo con sub-estructura (ver nota abajo)
        _Magia.md            → entrada general (T_MOC): panorámica del Alma + índice
        Fundamentos/         → Triangulo-del-Ser, Los-Tres-Estados, El-Velo (T_Alma-Concepto)
        Clasificaciones/     → Rangos-C-a-SSS, Colores-del-Alma, Despertados-y-Sintientes (T_Alma-Concepto)
        Poderes/             → [Poder].md (T_Poder)
        Sustancias/          → Hierba-Ensoñacion (T_Alma-Concepto, subtipo=sustancia)
        _Costes-y-Riesgos.md → adicción, daño, locura (nota transversal de límites)
      Politica/
        _Politica.md       → entrada general + MOC
        [Faccion-o-tema].md → entrada específica (facción / institución / tema)
        Relaciones/
          [ActorA]-x-[ActorB].md → nota-relación encubierta (solo bajo demanda)
      Historia/
        _Historia.md          → entrada general (cronología) + MOC
        _Calendario-y-Tiempo.md → nota canónica del sistema de tiempo (A.E./N.E., 13 meses)
        [Evento].md           → entrada específica (un evento)
      Contratos/
        [Nombre].md          → un contrato: cruza persona-criatura (T_Contrato)
    Personajes/            → índice + fichas GENERALES (transversales)
      _MOC-Personajes.md
      [Nombre]/[Nombre]-General.md
    1.0-HdMN/               → Libro 1: "Hijo de la Media Noche"
      _MOC-1.0-HdMN.md
      Capitulos/
        _Indice-Capitulos.md
        Cap-XX/
          Cap-XX.md            → nota-índice del capítulo (T_Capitulo)
          Cap-XX-Parte-YY.md   → unidad de contenido (T_Capitulo-Parte)
      Personajes/[Nombre]-L1-HdMN.md   → ficha dedicada del personaje EN el Libro 1

### Módulos de contexto: dos niveles

Cada módulo de `Contexto-General` tiene DOS tipos de nota:

1. **Entrada general** (`_NombreModulo.md`, prefijo `_` para que flote arriba):
   una panorámica del dominio. Ej. `_Geografia.md` describe los continentes,
   orografía, clima, flora y fauna a grandes rasgos. En los módulos de contexto,
   **la entrada general y el MOC son el MISMO archivo `_Modulo.md`**; no se crea
   un `_MOC-Modulo` aparte. Esta entrada ENLAZA hacia:
   - sus propias entradas específicas del módulo, y
   - entradas de OTROS módulos y de personajes cuando el texto lo pide.

2. **Entradas específicas**: una nota por item concreto, creada con el template
   del módulo. Un template = un tipo de item:
   - `T_Contexto-Geografia` → una ubicación particular.
   - `T_Contexto-Zoologia` → una criatura.
   - `T_Contexto-Historia` → un evento.
   - `T_Contexto-Politica` → una facción / institución / tema.
   - `T_Relacion-Encubierta` → vínculo denso entre dos actores políticos.
   - `T_Alma-Concepto` → un concepto del sistema de magia (fundamento,
     clasificación, velo, sustancia).
   - `T_Poder` → una habilidad/poder concreto, con costes y límites obligatorios.

> [!note] EXCEPCIÓN — Sistema-de-Magia (el Alma)
> A diferencia de los otros módulos (planos: entrada general + notas sueltas),
> `Sistema-de-Magia/` tiene **sub-estructura por carpetas** (`Fundamentos/`,
> `Clasificaciones/`, `Poderes/`, `Sustancias/`) por ser un subsistema complejo
> con muchas piezas interconectadas. Claude NO debe "aplanar" esta carpeta para
> ajustarla a la regla general; su sub-estructura es intencional. Aun así,
> `_Magia.md` sigue siendo su entrada general + MOC, como en el resto.

**Enlaces cruzados entre módulos = comportamiento esperado.** Una sección de
una entrada de geografía puede referenciar `[[una criatura]]` (Zoología),
`[[un evento]]` (Historia), `[[una facción]]` (Política) o `[[un personaje]]`.
Claude debe fomentar y mantener estos cruces, no aislarlos por carpeta.

**Regla anti-duplicación:** la información vive en UNA nota canónica y el resto
la enlaza. Si la fauna de un continente ya tiene su entrada en Zoología, la
entrada de Geografía la resume en una línea y enlaza; no copia la ficha entera.
Si Claude detecta contenido duplicable, lo señala y propone enlazar.

### Reglas de ubicación

- Cada categoría de `Contexto-General` tiene **su propia carpeta**, su entrada
  general `_Modulo.md` (que hace de MOC), y una nota por entrada específica.
  (Excepción: `Sistema-de-Magia/` tiene sub-estructura, ver arriba.)
- Cada **personaje** tiene una carpeta en `Personajes/` con su ficha general.
- Cada personaje presente en un libro tiene además una **ficha dedicada** dentro
  de `1.0-HdMN/Personajes/`, sufijada `-L1-HdMN`.
- Cada **capítulo** es una carpeta `Cap-XX/` que contiene su nota-índice
  `Cap-XX.md` y sus partes `Cap-XX-Parte-YY.md`.
- Todas las imágenes viven en la carpeta única `assets/` de la raíz. Los
  wikilinks de imagen se escriben `![[assets/nombre.png]]`.

### Notas-relación (vínculos encubiertos)

Una relación entre dos actores políticos se registra normalmente como una fila
en la tabla de Relaciones de cada ficha. PERO cuando un vínculo es denso —tiene
su propia historia, dobles juegos, episodios o consecuencias en la trama—
se promueve a **nota-relación** con `T_Relacion-Encubierta`, en `Politica/Relaciones/`.

- Se crean SOLO bajo demanda, cuando la trama toca esa relación de verdad.
  Claude NO genera notas-relación especulativas para pares de actores que no lo
  justifiquen.
- Convención de nombre: `[ActorA]-x-[ActorB]` en orden alfabético del nombre_base
  de los actores, para que el archivo sea predecible y no se duplique invertido
  (ej. `Cartel-Sur-x-Ojo-de-Terranova`, nunca también el inverso).
- La nota-relación enlaza a AMBOS actores, y ambos actores la enlazan de vuelta
  en su sección de Relaciones (la fila de la tabla apunta a la nota-relación).
- Frontmatter: `tipo: relacion-encubierta`, `modulo: politica` (cuenta como
  módulo política a efectos de filtrado).

---

## CONVENCIONES DE NOMENCLATURA

- Carpetas y archivos en formato claro y estable; NO renombrar sin avisarme,
  porque rompe wikilinks.
- Capítulos: carpeta `Cap-01`, `Cap-02`… (dos dígitos), con nota-índice
  homónima `Cap-01.md` dentro.
- Partes: `Cap-XX-Parte-YY.md` (formato largo con el capítulo incluido, para que
  los wikilinks `[[Cap-03-Parte-01]]` sean únicos y no ambiguos en todo el vault).
- Fichas por libro sufijadas por nº+acrónimo del libro: `-L1-HdMN` (Libro 1),
  `-L2-...`, `-L3-...`. **Este sufijo es el canónico y único**: los wikilinks y
  los nombres de archivo deben coincidir exactamente con él.
- MOCs e índices con prefijo `_` para que floten arriba en el explorador.
- Templates con prefijo `T_`.

---

## TEMPLATES EXISTENTES (inventario cerrado)

Claude usa SOLO estos templates y no inventa nombres nuevos sin pedírmelo:

    T_Personaje-General.md      → ficha general de personaje (transversal)
    T_Personaje-Libro.md        → ficha de personaje dentro de un libro (-L1-HdMN)
    T_Contexto-Geografia.md     → una ubicación
    T_Contexto-Zoologia.md      → una criatura
    T_Contexto-Politica.md      → una facción / institución / tema
    T_Contexto-Historia.md      → un evento
    T_Relacion-Encubierta.md    → vínculo denso entre dos actores políticos
    T_Alma-Concepto.md          → un concepto de magia (fundamento, clasificación,
                                   velo, sustancia)
    T_Poder.md                  → una habilidad/poder concreto, con costes y
                                   límites obligatorios
    T_Contrato.md               → un contrato: cruza persona-criatura que enlaza
                                   un personaje con una criatura (Contratos/)
    T_Capitulo.md               → nota-índice de un capítulo (contenedor + resumen)
    T_Capitulo-Parte.md         → una parte de capítulo (unidad real de contenido)
    T_MOC.md                    → índice / entrada general de módulo o libro

> [!note] Sobre el módulo Magia
> No existe un `T_Contexto-Magia` genérico. El módulo del Alma se cubre con
> `T_Alma-Concepto` (cualquier concepto, vía su campo `subtipo`) y `T_Poder`
> (habilidades concretas). Cualquier concepto de magia usa uno de esos dos.

---

## SISTEMA DE ENLACES (grafo — flow wikipedia)

- Motor: **wikilinks + MOCs manuales** para la navegación estable, más
  **bloques Dataview** para vistas dinámicas (ver sección DATAVIEW). El vault
  funciona sin plugins; Dataview solo AÑADE vistas, no sustituye la navegación.
- Enlazar SIEMPRE con `[[wikilinks]]`, nunca con rutas de archivo.
- Cualquier nota puede enlazar a cualquier item (personajes ↔ contexto ↔
  capítulos). Ese es el "flow wikipedia" deseado.
- **Enlaces de personaje (3 capas):**
  - Ficha general (`[Nombre]-General`) enlaza a sus fichas por libro
    (`[Nombre]-L1-HdMN`…).
  - Ficha por libro (`[Nombre]-L1-HdMN`) enlaza DE VUELTA a la general y HACIA
    los capítulos/partes/eventos donde aparece.
- **Enlaces a notas inexistentes (blanks de enlace):** Claude PUEDE dejar
  wikilinks a notas que aún no existen como marcadores de trabajo futuro
  (aparecen en gris en Obsidian). Claude NO crea el archivo destino salvo que
  yo lo pida explícitamente.
- **MOCs:** cada módulo de Contexto (vía su `_Modulo.md`), la carpeta de
  Personajes y cada libro tienen un MOC que lista y enlaza sus notas. Claude
  mantiene los MOCs manualmente actualizados: cada vez que crea o mueve una nota,
  actualiza el MOC de su ámbito en la MISMA operación.
- Al procesar una parte de capítulo, Claude puede **sugerirme** qué entidades
  (personajes, lugares, criaturas, conceptos de magia) convendría enlazar, pero
  no reescribe mi prosa: solo inserta/propone el `[[enlace]]` sobre el término
  ya escrito, o me lista los candidatos.

---

## DATAVIEW (vistas dinámicas)

El vault usa un **modelo híbrido**: la navegación estructural es manual y estable
(wikilinks + MOCs), pero se apoya en Dataview para vistas que cambian a menudo
(cronología, listados por clasificación, control de calidad de notas incompletas).

- El plugin Dataview es OPCIONAL. Si no está instalado, los bloques de consulta
  se muestran como texto y la navegación manual sigue funcionando.
- Consultas reutilizables en `00-Meta/Consultas-Dataview/`. Claude puede escribir,
  pegar y mantener bloques Dataview cuando yo se lo pida.
- El frontmatter de todos los templates ya está poblado para ser consultable
  (campos como `pov`, `color_alma`, `rango_alma`, `estado`, `fecha_abs`, `orden`).
- Claude NO debe convertir los MOCs de navegación en consultas puras: los índices
  principales permanecen manuales; Dataview solo AÑADE vistas.

---

## FRONTMATTER

Toda nota lleva frontmatter YAML mínimo. Claude lo mantiene consistente; no lo
borra. Campos base:

    ---
    tipo: [contexto|personaje-general|personaje-libro|capitulo|capitulo-parte|
           relacion-encubierta|contrato|moc]
    modulo: [geografia|zoologia|magia|politica|historia]   # SOLO si tipo=contexto
    subtipo: [...]           # eje secundario según el template (ver abajo)
    estado: [blank|borrador|revision|final]                # madurez editorial de la nota
    libro: [saga|L1-HdMN]    # "saga" = transversal; "L1-HdMN" = específico del Libro 1
    tags: []
    ---

- **`estado`** describe la madurez EDITORIAL de la nota (¿está vacía, en
  borrador, revisada, final?).
- **`status`** (solo en fichas de personaje) es distinto: describe el estado
  DIEGÉTICO del personaje (ACTIVO | INACTIVO | DESAPARECIDO | MUERTO). No
  confundir con `estado`.
- **`subtipo`** es un eje secundario que usan algunos templates:
  - `T_Alma-Concepto`: `fundamento | clasificacion | velo | sustancia | otro`.
  - `T_Poder`: `poder`.
  - (Otros templates pueden no usarlo.)

### Clasificaciones del Alma en personajes

Las fichas de personaje llevan además tres campos que reflejan las tres
clasificaciones del sistema de magia (ver `Sistema-de-Magia/Clasificaciones/`):

    estado_alma: [no-despierto | despertado | sintiente]
    color_alma:  [rojo | amarillo | azul | verde | blanco | negro]   # vacío si no ha despertado
    rango_alma:  [C | B | A | S | SS | SSS]                          # clasificación social, orientativa

Son ejes ortogonales: un personaje se describe con los tres a la vez (ej.
"Sintiente de rango A, alma azul"). El color INFLUYE en qué poderes maneja mejor,
pero no los determina.

---

## NOMBRE BASE (personajes)

Toda ficha de personaje —general y por libro— lleva en el frontmatter el campo
`nombre_base`: el nombre canónico del personaje SIN sufijos (ej. "Aldric").

- Es la clave que enlaza las capas del personaje. Los wikilinks se construyen
  a partir de él, NO del título del archivo:
  - Ficha general → archivo `{nombre_base}-General.md`
  - Ficha por libro → archivo `{nombre_base}-L1-HdMN.md`
- Al instanciar cualquiera de las dos, Claude fija `nombre_base` primero y luego
  construye todos los enlaces internos con ese valor.
- `nombre_base` NO cambia aunque se renombre el título visible de la nota.

---

## REGLAS DURAS

1. Claude no escribe contenido narrativo. (Ver ROL arriba.)
2. Claude no borra ni renombra notas sin confirmación explícita mía.
3. Claude no inventa datos de worldbuilding; si falta info, deja un blank
   `> [!todo] Rellenar: ...`.
4. Al crear cualquier nota, Claude usa el template correspondiente de
   `00-Meta/Templates/` (ver inventario).
5. Antes de una reorganización masiva, Claude me lista el plan de cambios
   (qué se mueve/renombra) y espera mi OK.
6. Claude preserva el frontmatter y los wikilinks existentes al mover notas.
7. Si detecta una contradicción entre notas (ej. dos edades distintas del mismo
   personaje), lo reporta, no lo "arregla" por su cuenta.
8. Claude no crea archivos destino de wikilinks en gris salvo petición explícita.
9. La sub-estructura de `Sistema-de-Magia/` es intencional; no aplanarla.
