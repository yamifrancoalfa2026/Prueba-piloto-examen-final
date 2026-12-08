# Piloto del examen final – Informática aplicada a los negocios
**Instituto Alfa · Tecnicaturas en Higiene y Seguridad, Comercio Exterior, Marketing Digital, Seguros y Administración de Empresas**

---

## 1. Qué tenés que lograr

Armar, dentro de este repositorio, el **módulo de tu tecnicatura** del caso *Chipería Tierra Colorada*, con tres herramientas: **Perplexity** (investigación), **NotebookLM** (síntesis e informe) y **Gamma** (presentación).

Este piloto tiene la misma estructura y los mismos criterios de evaluación que el examen final.

**Se evalúa únicamente lo que quede en tu repositorio.**

## 2. Antes de empezar

1. Leé el caso: [`caso/enunciado.md`](caso/enunciado.md)
2. Los datos del caso están en [`caso/datos_base.md`](caso/datos_base.md).
3. Abrí **solo la consigna de tu tecnicatura** en la carpeta [`consignas/`](consignas/).

**Herramientas permitidas:** GitHub, Perplexity, NotebookLM (Gemini), Gamma y Word (para visualizar lo realizado y mejorar de ser necesario).

**Reglas:** Los enlaces deben estar en modo "cualquier persona con el enlace puede ver". Probalos en una pestaña de incógnito.

## 3. Paso a paso

### Etapa 0 · Preparación
1. Hacé clic en **Use this template → Create a new repository**. Nombre: `piloto-informatica-APELLIDO`. Visibilidad: **Public**.
2. Completá `00-estudiante.md`.
3. **Commit:** `etapa 0: datos del estudiante`

### Etapa 1 · Investigación con Perplexity
1. Abrí un hilo nuevo en Perplexity y hacé las **3 búsquedas** de tu consigna, una a continuación de la otra en el mismo hilo.
2. Hacé clic en **Compartir** y copiá el enlace del hilo.
3. En `01-investigacion/fuentes.md`, pegá el enlace debajo del título y anotá, en cada búsqueda, la pregunta que hiciste y el dato obtenido.
4. **Commit:** `etapa 1: investigación en Perplexity`

### Etapa 2 · Síntesis con NotebookLM
1. Creá un cuaderno nuevo en NotebookLM y cargá como fuentes:
   - la investigación de Perplexity (probá con el enlace compartido; si NotebookLM no puede leerlo, pegá el texto de las respuestas como *Texto copiado*);
   - el contenido de `caso/datos_base.md`, pegado como *Texto copiado*.
2. Pedile a NotebookLM que arme la síntesis en un archivo .docx, siguiendo las indicaciones de `01-investigacion/sintesis.md`, y subilo a la carpeta `01-investigacion` únicamente.
3. **Commit:** `etapa 2: síntesis en NotebookLM`

### Etapa 3 · Informe con NotebookLM
1. En el mismo cuaderno, escribí un prompt que le pida a NotebookLM redactar el informe con la estructura que figura en `informe/estructura-informe.md`.
2. Guardá el resultado como archivo .docx (podés abrirlo en Word para verlo y mejorarlo) y subilo a la carpeta `informe` únicamente.
3. **Commit:** `etapa 3: informe`

### Etapa 4 · Presentación en Gamma
1. Generá en Gamma la presentación a partir del texto de tu informe (5 láminas, estructura en `04-presentacion/enlace-gamma.md`).
2. Pegá el enlace público en `04-presentacion/enlace-gamma.md`.
3. **Commit:** `etapa 4: presentación`

## 4. Cómo se evalúa

| Criterio | Puntos |
|---|---|
| Investigación en Perplexity (3 búsquedas pertinentes y enlace compartido que abre) | 15 |
| Síntesis en NotebookLM (archivo .docx en `01-investigacion`) | 20 |
| Informe (archivo .docx en `informe`, con la estructura pedida) | 25 |
| Presentación en Gamma (5 láminas, gráfico en la lámina 4 y enlace público) | 25 |
| Coherencia entre investigación, síntesis, informe y presentación, y orden del repositorio | 15 |
| **Total** | **100** |
