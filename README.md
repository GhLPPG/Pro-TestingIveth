# Solucion para el Proceso Documental y Desarrollo de Software mediante ODD

## Repositorio (plantilla)

Este repositorio sirve como plantilla para la ejecución del proceso documental y desarrollo mediante la metodología ODD para nuevos proyectos.



## ODD (Desarrollo Impulsado de Forma Orgánica)




**ODD Organic Driven Developmen**t:  (en español, Desarrollo Impulsado de Forma Orgánica) es un flujo de trabajo y **metodología de desarrollo de software** diseñada específicamente para trabajar con agentes de **Inteligencia Artificial.**


Su idea central es eliminar la burocracia innecesaria y permitir que el proceso de desarrollo escale y se adapte de forma orgánica según la complejidad, el riesgo y la incertidumbre de cada tarea.

## FURDS (Formato Único de Requerimientos y Diseño de Solución)

Este procedimiento tambine utiliza el **Formato Único de Requerimientos y Diseño de Solución** (FURDS)

1.- RECONOCIMIENTO DE OBJETIVOS  
2.- GESTIÓN DEL REQUERIMIENTO  
3.- DEFINICIONES ENTREGABLES

➠ RESULTADOS

## ESTRUCTURA directorios y objetos IA.

| Ruta                    | Propósito / Descripción                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `.github/`              | Directorio para elementos de GitHub/Copilot                             |
| `.github/agents/`       | Definiciones de agentes para cada etapa del proceso.                    |
| `.github/skills/`       | Habilidades reutilizables para generar y publicar documentos.           |
| `.documents/`           | Documentación generada durante el proceso.                              |
| `.documents/templates/` | Plantillas base de los entregables.                                     |
| `.demo/code/`           | Directorio donde se coloca el código y artefactos del demo.             |
| `CODE/`                 | Directorio donde se coloca la solución de código final (solución .NET). |



## Flujo del Procedimiento - Arquitectura Documental Asistida por IA

---

### 1. Crear o clonar repositorio  ( en GitHub )

Crear o clonar solución con recursos base ( configuración, documentos de : lineamientos, agentes , skills , templates, formatos, instrucciones ,etc.)

### 2. Abrir App Desktop “GitHub COPILOT” (que será el Entorno de interacción) y conectar al repositorio GitHub de la Solucion

---

### 3. Iniciar etapa “**RECONOCIMIENTO DE OBJETIVOS**”

- 1. Usuario - Descarga el archivo **01_UserHistory.md**  desde el repositorio
  2. Usuario - Modifica el archivo **01_UserHistory.md  usando** la Aplicación Marktext
  3. Usuario - Vuelve a cargar / actualizar el archivo **01_UserHistory.md** al repositorio.
  4. Intervención **IA** ( pudiendo ser un: Tarea | Tarea | Skill | Prompt | Agente)  para el siguiente proceso:
     1. Pedir a la **IA** que revise lineamientos y pregunté dudas o faltas al respecto 
     2. El usuario responde y la **IA** corrige el documento **01_UserHistory.md** 
     3. El usuario revise y autoriza las mejoras.
     4. La **IA** Integra y lo concentra al documento **00_FURDS.md**
  5. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:
     1. La **IA** va a rellenar y actualiza el documento **02_ReqsDefinition.md (DEFINICION DE REQUERIMIENTOS)** para una primera versión propuesta**. R**espectando la estructura y orden de elementos definida en la plantilla [ ***tmp02_RD.md* ]** y basándose en el contexto y contenido del archivo “**01_UserHistory.md**”.

    ---

### 4. Iniciar etapa “**DEFINICION DE REQUERIMIENTOS**”

- 1. Usuario - Descarga el archivo **02_ReqsDefinition.md**  desde el repositorio
  2. Usuario - Modifica el archivo **02_ReqsDefinition.md  usando** la Aplicación Marktext
  3. Usuario - Vuelve a cargar / actualizar el archivo **02_ReqsDefinition.md** al repositorio.
  4. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:
     1. Pedir a la **IA** que revise lineamientos y pregunté dudas o faltas al respecto 
     2. El usuario responde y la **IA** corrige el documento **02_ReqsDefinition.md** 
     3. El usuario revise y autoriza las mejoras.
     4. La **IA** Integra y lo concentra al documento **00_FURDS.md**
  5. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:
     1. La **IA** va a rellenar y actualiza el documento **03_AcceptCriteria.md (CRITERIOS Y/O MÉTRICAS DE ACEPTACIÓN)** para una primera versión propuesta**. R**espectando la estructura y orden de elementos definida en la plantilla [ ***tmp03_AC.md* ]** y basándose en el contexto y contenido de los archivos “**01_UserHistory.md**” y “**02_ReqsDefinition.md**”

    ---

    ---

### 5. Iniciar etapa “**CRITERIOS Y/O MÉTRICAS DE ACEPTACIÓN**”

- 1. Usuario - Descarga el archivo **03_AcceptCriteria.md**  desde el repositorio

  2. Usuario - Modifica el archivo **03_AcceptCriteria.md usando** la Aplicación Marktext

  3. Usuario - Vuelve a cargar / actualizar el archivo **03_AcceptCriteria.md** al repositorio.

  4. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:

     1. Pedir a la **IA** que revise lineamientos y pregunté dudas o faltas al respecto 
     2. El usuario responde y la **IA** corrige el documento **03_AcceptCriteria.md**
     3. El usuario revise y autoriza las mejoras.
     4. La **IA** Integra y lo concentra al documento **00_FURDS.md**

  5. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:

     1. La **IA** va a rellenar y actualiza el documento **04_TecDesign.md  (DISEÑO Y ESPECIFICACIONES DE LA SOLUCION)** para una primera versión propuesta**. R**espectando la estructura y orden de elementos definida en la plantilla [ ***tmp04_TD.md* ]** y basándose en el contexto y contenido de los archivos  “**02_ReqsDefinition.md**” y “**03_AcceptCriteria.md**”

      ---

### 6. Iniciar etapa “**DISEÑO Y ESPECIFICACIONES DE LA SOLUCION**”

- 1. Usuario - Descarga el archivo **04_TecDesign.md**  desde el repositorio

  2. Usuario - Modifica el archivo **04_TecDesign.md usando** la Aplicación Marktext

  3. Usuario - Vuelve a cargar / actualizar el archivo **04_TecDesign.md** al repositorio.

  4. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:

     1. Pedir a la **IA** que revise lineamientos y pregunté dudas o faltas al respecto 
     2. El usuario responde y la **IA** corrige el documento **04_TecDesign.md**
     3. El usuario revise y autoriza las mejoras.
     4. La **IA** Integra y lo concentra al documento **00_FURDS.md**

  5. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:

     1. La **IA** va a rellenar y actualiza el documento **05_PlanDev.md  (PLAN DE DESARROLLO E IMPLEMENTACIÓN)** para una primera versión propuesta**. R**espectando la estructura y orden de elementos definida en la plantilla [ ***tmp05_PL_TD.md* ]** y basándose en el contexto y contenido de los archivos  “**04_TecDesign.md** ”

      ---

### 7. Iniciar etapa “**PLAN DE DESARROLLO E IMPLEMENTACIÓN**”

- 1. Usuario - Descarga el archivo **05_PlanDev.md**   desde el repositorio
  2. Usuario - Modifica el archivo **05_PlanDev.md  usando** la Aplicación Marktext
  3. Usuario - Vuelve a cargar / actualizar el archivo **05_PlanDev.md**  al repositorio.
  4. Intervención **IA** ( pudiendo ser un: Tarea | Skill | Prompt | Agente)  para el siguiente proceso:
     1. Pedir a la **IA** que revise lineamientos y pregunté dudas o faltas al respecto 
     2. El usuario responde y la **IA** corrige el documento **05_PlanDev.md** 
     3. El usuario revise y autoriza las mejoras.
     4. La **IA** Integra y lo concentra al documento **00_FURDS.md**

    ---

    ---

### 8. Iniciar etapa “**PROTOTIPO / DEMO** ”  ( en … )

- 1. Iniciar construcción de artefactos de modelos de prueba
     1. **Integrar como Proyecto .net (Demo / Prototipo)**
  2. Iniciar construcción de artefactos de código alfa
     1. **Integrar proyectos ( Capas de la solución).**
  3. Ciclos de revisión, correcciones, compilación y actualización de código en repositorio.

    ---
