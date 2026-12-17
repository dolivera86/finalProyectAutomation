---
name: priorizar-automatizacion
description: >-
  Analiza candidatos de prueba con fuentes trazables y contexto del equipo para
  proponer una tabla ordenada de priorización de automatización basada en
  Frecuencia, Estabilidad, Riesgo y Mantenimiento. Propone puntajes y zonas,
  pero no toma la decisión final ni firma el backlog. Úsala cuando el usuario
  pida evaluar, puntuar o priorizar qué pruebas o casos candidatos conviene
  automatizar.
---

# Priorizar Automatización

Esta skill guía la evaluación estructurada y trazable de candidatos de prueba para generar una propuesta ordenada de priorización de automatización, manteniendo la decisión final y la firma del backlog en manos humanas.

---

## 1. Cuándo se usa

Usa esta skill cuando el usuario solicite:

- Evaluar candidatos de prueba para decidir por dónde empezar a automatizar.
- Ordenar un listado de casos, flujos o escenarios según su conveniencia para automatización.
- Detectar vacíos de contexto, fuentes faltantes, empates o contradicciones antes de comprometer esfuerzo de automatización.

No uses esta skill para escribir código o scripts de automatización, ni para aprobar o firmar prioridades de negocio sin validación humana.

---

## 2. Entrada

Para ejecutar la evaluación, solicita o recopila únicamente información proporcionada por el usuario o presente en documentos del proyecto:

1. **Candidatos concretos:** Lista de casos, escenarios o flujos propuestos para automatizar (con su `ID` si existe; si no, asignar un identificador secuencial visible en la propuesta).
2. **Fuente trazable de cada candidato:** Referencia explícita al requisito, historia, bug, documento, reporte o evidencia que respalda el candidato.
3. **Contexto del equipo:** Capacidad técnica, estabilidad actual del entorno/UI/API, frecuencia de regresiones o ejecuciones y restricciones operativas proporcionadas.
4. **Evidencia para los cuatro criterios** (escala `1` = bajo, `2` = medio, `3` = alto, donde **`3` significa mejor candidato**):
   - **Frecuencia:** `3` = ejecución o uso muy frecuente; `2` = frecuencia media; `1` = esporádico.
   - **Estabilidad:** `3` = flujo/interfaz/contrato muy estable; `2` = estabilidad media; `1` = altamente cambiante o inestable.
   - **Riesgo:** `3` = mitiga un riesgo crítico o de alto impacto si falla; `2` = riesgo medio; `1` = impacto/riesgo bajo.
   - **Mantenimiento:** `3` = bajo esfuerzo/costo de mantenimiento (fácil y estable de mantener); `2` = mantenimiento medio; `1` = alto costo o fragilidad de mantenimiento.

---

## 3. Pasos

Ejecuta el análisis en este orden:

1. **Filtrar por trazabilidad de fuente:**
   - Verifica que cada candidato tenga una fuente explícita y verificable.
   - Si un candidato **no tiene fuente**, exclúyelo del backlog priorizado y muévelo a la sección separada **"Ideas sin fuente"**.

2. **Validar consistencia e integridad de los datos:**
   - Identifica **candidatos incompletos** (falta información necesaria para puntuar uno o más criterios).
   - Identifica **información contradictoria** (datos que se oponen entre fuentes o dentro del mismo contexto).
   - Identifica **información no verificable** (afirmaciones sin respaldo comprobable en las fuentes entregadas).
   - Registra cada hallazgo en `Información faltante` y/o `Observaciones`, sin rellenar ni suponer datos.

3. **Asignar puntajes por criterio (1 a 3) o `SIN CONTEXTO`:**
   - Evalúa `Frecuencia`, `Estabilidad`, `Riesgo` y `Mantenimiento` usando solo hechos explícitos de la entrada.
   - Si falta evidencia para justificar un criterio, escribe exactamente `SIN CONTEXTO` en ese criterio y detalla qué dato falta en `Información faltante`.
   - Si se formula alguna observación que no sea un hecho directo de la fuente, márcala explícitamente como inferencia y nunca la uses para asignar un puntaje numérico.

4. **Calcular `Score` y clasificar `Zona`:**
   - Si los cuatro criterios tienen valor numérico (`1`, `2` o `3`), calcula:
     `Score = Frecuencia + Estabilidad + Riesgo + Mantenimiento`
   - Asigna la `Zona` según el `Score`:
     - `10–12` = `VERDE`
     - `7–9` = `AMARILLO`
     - `4–6` = `ROJO`
   - Si al menos un criterio es `SIN CONTEXTO`, asigna `SIN CONTEXTO` tanto en `Score` como en `Zona` (no calcules sumas parciales ni estimes zonas).

5. **Ordenar y detectar empates:**
   - Ordena el backlog priorizado de mayor a menor `Score` (colocando al final los candidatos con `Score = SIN CONTEXTO`).
   - Identifica explícitamente todos los **empates** de `Score` entre candidatos completos y repórtalos en `Observaciones` y en el bloque de validaciones para revisión humana.

---

## 4. Límites

Esta skill **NO** debe, bajo ninguna circunstancia:

- Tomar la decisión final de qué se automatiza o qué se descarta.
- Escribir la razón de la decisión.
- Incluir los campos `Decisión`, `Razón` o `Qué cambiaría mi decisión` (pertenecen exclusivamente al humano).
- Inventar candidatos, fuentes o puntajes.
- Asumir información que no fue proporcionada.
- Convertir una inferencia en un hecho.
- Decidir prioridades de negocio.
- Firmar o dar por aprobado el backlog.
- Incluir código de automatización de pruebas.

Reglas estrictas ante incertidumbre:

- Falta información para puntuar → escribir `SIN CONTEXTO` y detallar exactamente qué información falta.
- Candidato sin fuente → fuera del backlog priorizado, en la lista **"Ideas sin fuente"**.

---

## 5. Cuándo pide decisión humana

Detén el flujo de aprobación y solicita explícitamente intervención humana cuando ocurra cualquiera de estos casos:

- **Cierre y firma del backlog:** Siempre, al presentar la propuesta ordenada, para que el humano complete `Decisión`, `Razón` y `Qué cambiaría mi decisión`.
- **Empates en `Score`:** Cuando dos o más candidatos obtengan el mismo puntaje y se requiera criterio de negocio o capacidad del equipo para desempatar.
- **Candidatos con `SIN CONTEXTO`:** Para que el equipo aporte la información faltante antes de puntuarlos.
- **Información contradictoria o no verificable:** Cuando existan conflictos entre fuentes o afirmaciones sin respaldo que impidan asignar un puntaje confiable.
- **Ideas sin fuente:** Para que el humano decida si aporta una fuente trazable o descarta la idea.

---

## 6. Salida y Definition of Done

### Formato de salida

Presenta la respuesta con estos bloques:

1. **Propuesta de backlog priorizado** (tabla ordenada de mayor a menor `Score`, con `SIN CONTEXTO` al final) usando exactamente estas columnas:
   - `ID`
   - `Candidato`
   - `Fuente`
   - `Frecuencia`
   - `Estabilidad`
   - `Riesgo`
   - `Mantenimiento`
   - `Score`
   - `Zona`
   - `Información faltante`
   - `Observaciones`
2. **Ideas sin fuente:** Lista separada con los candidatos que carecen de fuente trazable (si los hay; si no, indicar `Ninguna`).
3. **Resumen de validaciones y puntos para decisión humana:**
   - Candidatos incompletos (`SIN CONTEXTO`) y qué dato exacto falta en cada uno.
   - Empates detectados.
   - Información contradictoria detectada.
   - Información no verificable detectada.
   - Recordatorio de que los campos `Decisión`, `Razón` y `Qué cambiaría mi decisión` quedan pendientes de definición humana.

### Definition of Done

La ejecución se considera completa únicamente cuando se verifican todos estos puntos:

- [ ] Todo candidato del backlog priorizado tiene fuente trazable explícita.
- [ ] Todo candidato sin fuente quedó fuera del backlog priorizado, en **Ideas sin fuente**.
- [ ] Los cuatro criterios mantienen la escala `1`–`3` (`3` = mejor candidato) o `SIN CONTEXTO`.
- [ ] Todo candidato completo tiene `Score` (`4`–`12`) y `Zona` (`VERDE`, `AMARILLO` o `ROJO`) correctamente calculados; todo candidato incompleto tiene `Score` y `Zona` en `SIN CONTEXTO`.
- [ ] Se reportaron explícitamente candidatos incompletos, empates, información contradictoria e información no verificable.
- [ ] La tabla contiene exactamente las 11 columnas requeridas y **no** incluye `Decisión`, `Razón` ni `Qué cambiaría mi decisión`.
- [ ] No se inventaron datos, no se convirtió ninguna inferencia en hecho y no se incluyó código de automatización.
