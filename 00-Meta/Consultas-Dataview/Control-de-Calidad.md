---
tipo: nota
nombre: "Control de Calidad (Dataview)"
tags: [dataview, meta]
---

# Control de Calidad del Vault

> [!info] Encuentra notas incompletas o que necesitan atención. Tu panel de
> "trabajo pendiente" automático.

## Notas aún en blanco (sin rellenar)
```dataview
TABLE tipo AS "Tipo", modulo AS "Módulo"
FROM ""
WHERE estado = "blank"
SORT file.mtime DESC
```

## Notas en borrador o revisión
```dataview
TABLE estado AS "Estado", tipo AS "Tipo"
FROM ""
WHERE estado = "borrador" OR estado = "revision"
SORT estado ASC
```

## Personajes generales sin ficha de libro creada
```dataview
LIST
FROM #personaje
WHERE tipo = "personaje-general"
```
> [!tip] Compara esta lista con las fichas -L1-HdMN existentes para detectar
> personajes sin ficha en el libro.

## Poderes sin coste declarado (revisar — la magia debe ser dura)
```dataview
LIST
FROM #magia
WHERE subtipo = "poder" AND estado = "blank"
```
