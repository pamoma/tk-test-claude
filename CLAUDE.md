# CLAUDE.md — tk-test-claude

Proyecto de desarrollo de contenidos formativos para empresa de educación online.

## Contexto del proyecto

Este repositorio contiene materiales y recursos para la creación de cursos y contenidos de formación online. El objetivo es desarrollar contenido educativo de calidad siguiendo principios de diseño instruccional.

## Estructura del proyecto

```
tk-test-claude/
├── cursos/          # Contenidos de cursos organizados por módulos
├── recursos/        # Imágenes, vídeos, plantillas reutilizables
├── evaluaciones/    # Tests, quizzes y rúbricas de evaluación
├── plantillas/      # Plantillas estándar de documentos
└── guias/           # Guías pedagógicas y de estilo
```

## Estándares de contenido

- Los objetivos de aprendizaje deben seguir la **taxonomía de Bloom**
- El lenguaje debe ser claro, inclusivo y adaptado al nivel del alumno
- Todo contenido debe indicar: nivel, duración estimada y prerrequisitos
- Las evaluaciones deben alinearse con los objetivos definidos
- Usar la estructura: **Introducción → Desarrollo → Práctica → Evaluación**

## Convenciones de nombres de ficheros

- Cursos: `[codigo-curso]_[modulo]_[descripcion].ext`
- Plantillas: `plantilla_[tipo]_[version].ext`
- Imágenes: `img_[contexto]_[descripcion].ext`

## Idioma

El contenido principal está en **español**. Indica explícitamente si algún material debe estar en otro idioma.

## Skills disponibles

### skill-creator
Crear, modificar y optimizar skills personalizadas para este proyecto.
Úsalo cuando quieras automatizar tareas repetitivas del flujo de trabajo formativo o mejorar skills existentes.

**Trigger:** Cuando el usuario quiera crear una nueva skill, modificar una existente, o medir el rendimiento de una skill.

### anthropic-skills:pptx
Crear, editar y manipular presentaciones PowerPoint (.pptx).

**Trigger:** Cuando se necesite generar presentaciones de módulos, slides de cursos, materiales de clase, o cualquier fichero .pptx.

### anthropic-skills:docx
Crear y editar documentos Word (.docx).

**Trigger:** Cuando se necesite generar guías del alumno, manuales del formador, fichas de actividad, o cualquier documento Word.

### anthropic-skills:pdf
Trabajar con ficheros PDF: leer, extraer texto, combinar, dividir, crear.

**Trigger:** Cuando se mencione un fichero .pdf o se quiera producir uno como handout, material de referencia o recurso descargable.

### anthropic-skills:xlsx
Crear y editar hojas de cálculo (.xlsx, .csv).

**Trigger:** Cuando se necesite una planificación de curso, matriz de evaluación, rúbrica, seguimiento de alumnos, o cualquier fichero de datos tabulares.

### estilo-marca
Aplica el estilo visual y tono de comunicación de una marca al contenido formativo.
Permite seleccionar entre las marcas disponibles del grupo para adaptar cualquier material al brandbook correspondiente.

**Trigger:** Cuando el usuario quiera crear contenido siguiendo el estilo de una marca concreta, o cuando mencione "estilo Tokio", "brandbook", "marca" o similares.
