---
tipo: nota
nombre: "Partes por POV (Dataview)"
tags: [dataview, L1-HdMN]
---

# Partes por POV

> [!info] Rastrea el hilo narrativo de cada personaje a través del libro.
> Aprovecha el método de POV variable por partes.

## Todas las partes, con su POV y cronología (orden de lectura)
```dataview
TABLE pov AS "POV", cronologia AS "Cronología", fecha AS "Fecha en escena", ubicacion AS "Lugar"
FROM #parte
SORT capitulo ASC, parte ASC
```

## Solo las partes de un POV concreto (ej. Aldric)
```dataview
TABLE capitulo AS "Cap", parte AS "Parte", fecha AS "Fecha", ubicacion AS "Lugar"
FROM #parte
WHERE pov = "Aldric"
SORT capitulo ASC, parte ASC
```

## Partes que son flashback / no-presente
```dataview
TABLE pov AS "POV", cronologia AS "Tipo", fecha AS "Fecha en escena"
FROM #parte
WHERE cronologia != "presente" AND cronologia != null
SORT capitulo ASC, parte ASC
```
