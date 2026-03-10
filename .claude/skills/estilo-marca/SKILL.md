---
name: estilo-marca
description: Aplica la identidad visual y el tono de comunicación de una marca del grupo al contenido formativo. Usar siempre que el usuario mencione una marca por nombre ("tokio", "tokio school"), pida aplicar un "estilo de marca" o "brandbook", o quiera que cualquier material (presentación, documento, texto, curso) siga la imagen de una marca concreta. También activar cuando el usuario cree contenido formativo y haga referencia a consistencia de marca, identidad visual, o indique que el material es "para Tokio" o "en el estilo de X". No esperes a que el usuario lo pida explícitamente — si el contexto sugiere que el contenido pertenece a una marca del grupo, activa este skill.
---

# Estilo de marca

Este skill aplica la identidad visual y el tono de comunicación de una marca del grupo a cualquier contenido formativo.

## Paso 1: Identificar la marca

Detecta qué marca quiere usar el usuario. Las marcas disponibles son:

| Marca | Referencia |
|---|---|
| **tokio** / Tokio School | `references/tokio.md` |

Si el usuario no ha especificado la marca, pregúntale cuál quiere usar antes de continuar.

## Paso 2: Cargar el brandbook

Lee el fichero de referencia correspondiente a la marca seleccionada. Contiene paleta de colores, tipografía, tono de comunicación, vocabulario específico y el inventario completo de assets gráficos disponibles.

## Paso 3: Aplicar el estilo

Con el brandbook en contexto, aplica el estilo de la marca a lo que el usuario está creando:

- **Tono y lenguaje:** Adapta el texto al tono y personalidad de la marca
- **Vocabulario propio:** Usa los términos específicos de la marca cuando encaje naturalmente
- **Assets gráficos:** Para documentos con diseño (pptx, docx), usa los recursos de `assets/<marca>/recursos/` — logotipos, iconos, formas, kanjis, patrones y plantillas corporativas ya disponibles
- **Plantillas:** Si el usuario necesita una presentación o documento Word, usa primero las plantillas corporativas de la marca antes de crear desde cero
- **Consistencia:** Mantén el estilo aplicado durante toda la sesión

Al comenzar, confirma brevemente al usuario qué marca estás usando y los elementos clave que vas a aplicar, para que sepa que el estilo está activo.
