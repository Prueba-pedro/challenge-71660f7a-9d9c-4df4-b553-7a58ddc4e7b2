# Desarrollo de una aplicación web con Django y panel de administración

La aplicación web debe permitir a los usuarios autenticarse, navegar por diferentes secciones y realizar operaciones CRUD en un modelo de datos. El panel de administración debe permitir a los administradores gestionar usuarios y otros recursos de la aplicación. Los usuarios deben poder registrarse, iniciar sesión y cerrar sesión. El panel de administración debe ser accesible solo para usuarios con rol de administrador. La aplicación debe manejar errores de forma adecuada y proporcionar retroalimentación al usuario.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Aplicación web con Django y panel de administración |
| **Nivel** | junior-l1 |
| **Tipo** | practical |
| **Tiempo estimado** | 8 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Un IDE o editor de código.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Verifica que el proyecto arranca sin errores.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Configuración inicial y autenticación

**Objetivo:** Configurar el proyecto Django y habilitar la autenticación de usuarios.

**Tiempo estimado:** 2 horas

**Instrucciones:**

- Configurar el proyecto Django.
- Habilitar la autenticación de usuarios con registro, inicio de sesión y cierre de sesión.
- Implementar la gestión de sesiones y cookies.

**Entregable:** Proyecto Django con autenticación de usuarios funcional.

<details>
<summary>Pistas de conocimiento</summary>

- Considera la estructura de proyectos Django y la configuración del archivo settings.py.
- Explora las vistas y templates para la autenticación.

</details>

### Fase 2: Desarrollo de vistas y templates

**Objetivo:** Crear vistas y templates para las diferentes secciones de la aplicación.

**Tiempo estimado:** 3 horas

**Instrucciones:**

- Crear vistas y templates para las diferentes secciones de la aplicación.
- Implementar la navegación entre secciones.
- Asegurar que las vistas y templates sean responsivas y accesibles.

**Entregable:** Vistas y templates funcionales para las diferentes secciones de la aplicación.

<details>
<summary>Pistas de conocimiento</summary>

- Considera la estructura de URLs y vistas en Django.
- Explora las mejores prácticas para el desarrollo de templates responsivas y accesibles.

</details>

### Fase 3: Implementación del panel de administración

**Objetivo:** Implementar el panel de administración para la gestión de usuarios y otros recursos.

**Tiempo estimado:** 3 horas

**Instrucciones:**

- Implementar el panel de administración.
- Asegurar que solo los usuarios con rol de administrador puedan acceder al panel.
- Implementar la gestión de usuarios y otros recursos desde el panel de administración.

**Entregable:** Panel de administración funcional para la gestión de usuarios y otros recursos.

<details>
<summary>Pistas de conocimiento</summary>

- Considera la configuración de permisos y roles en Django.
- Explora las mejores prácticas para la implementación de paneles de administración.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué es Django y para qué se utiliza en el desarrollo de aplicaciones web?
- **paraQueSirve**: ¿Para qué sirve la autenticación de usuarios en una aplicación web?
- **comoSeUsa**: ¿Cómo se utiliza el panel de administración en Django para la gestión de usuarios y otros recursos?
- **erroresComunes**: ¿Cuáles son los errores comunes al implementar la autenticación y el panel de administración en Django?
- **queDecisionesImplica**: ¿Qué decisiones implica la implementación del panel de administración en términos de seguridad y eficiencia?

## Criterios de Evaluacion

- Configuración correcta del proyecto Django.
- Implementación funcional de la autenticación de usuarios.
- Creación de vistas y templates responsivas y accesibles.
- Implementación segura y eficiente del panel de administración.
- Manejo adecuado de errores y retroalimentación al usuario.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
