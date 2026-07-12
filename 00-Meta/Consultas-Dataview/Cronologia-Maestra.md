---
tipo: nota
nombre: "Cronología Maestra (Dataview)"
tags: [dataview, historia]
---

# Cronología Maestra

> [!info] Todos los eventos del módulo Historia, ordenados por el campo `orden`.
> Pega este bloque en [[_Historia]] o donde quieras la vista.

```dataview
TABLE
  fecha_abs AS "Fecha abs.",
  sistema_abs AS "Sistema",
  fecha_conceptual AS "vs. La Llegada",
  escala AS "Escala",
  ambito AS "Ámbito"
FROM #historia
WHERE tipo = "contexto"
SORT orden ASC
```

## Variante: solo eventos que tocan la saga
```dataview
TABLE fecha_abs AS "Fecha", fecha_conceptual AS "Conceptual"
FROM #historia
WHERE fecha_conceptual != null AND fecha_conceptual != ""
SORT orden ASC
```
