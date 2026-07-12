---
tipo: nota
nombre: "Personajes por Clasificación (Dataview)"
tags: [dataview, personaje]
---

# Personajes por Clasificación del Alma

> [!info] Vistas de los usuarios del Alma según las tres clasificaciones.
> Pega el bloque que quieras en [[_MOC-Personajes]].

## Todos los personajes despiertos, por color y rango
```dataview
TABLE estado_alma AS "Estado", color_alma AS "Color", rango_alma AS "Rango", rol AS "Rol"
FROM #personaje
WHERE tipo = "personaje-general" AND estado_alma != null
SORT rango_alma DESC
```

## Sintientes de un color concreto (ej. azul)
```dataview
TABLE rango_alma AS "Rango", faccion AS "Facción"
FROM #personaje
WHERE estado_alma = "sintiente" AND color_alma = "azul"
SORT rango_alma DESC
```

## Personajes por relevancia narrativa
```dataview
TABLE rol AS "Rol", status AS "Status", faccion AS "Facción"
FROM #personaje
WHERE tipo = "personaje-general"
SORT relevancia ASC
```
