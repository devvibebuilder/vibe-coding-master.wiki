# Guia de Contribucion

Gracias por interesarte en evolucionar el estandar de Vibe Coding Master. Este proyecto no es solo un repositorio, es una metodologia de gobernanza para la era de la IA.

## 1. Principios de Contribucion

Cualquier propuesta de cambio debe respetar los tres pilares del framework:
- **Agnosticismo Tecnologico:** Las reglas deben ser aplicables a cualquier lenguaje.
- **Pureza de Dominio:** No se aceptaran cambios que permitan mezclar infraestructura en `/logic`.
- **Gobernanza Automatizada:** Preferimos reglas que puedan ser validadas por el `.cursorrules`.

## 2. Como proponer un nuevo Stack (Guia por Lenguaje)

Si deseas añadir una guia para un lenguaje no soportado (ej. Rust, Java, C#):
1. Crea una nueva pagina en la Wiki con el nombre del lenguaje.
2. Sigue la estructura: Stack Recomendado -> /interfaces -> /logic -> /adapters.
3. Asegurate de incluir ejemplos de validacion de contratos (esquemas).

## 3. Reporte de "Bugs de Gobernanza"

Un bug en este framework no es un error de compilacion, sino una falla en la IA. Si encuentras que el `.cursorrules` permitio que la IA generara codigo basura o violara capas:
1. Abre un Issue describiendo el "Prompt" utilizado.
2. Adjunta la respuesta de la IA.
3. Propone un ajuste en la "Ley" del `.cursorrules` para prevenir esa alucinacion en el futuro.

## 4. Estilo de Commit

Utilizamos **Conventional Commits**:
- `feat:` Nuevas reglas o guias.
- `fix:` Correcciones en el reglamento (.cursorrules).
- `docs:` Mejoras en la Wiki o README.

---
*Tu contribucion ayuda a que la programacion asistida por agentes sea una disciplina de ingenieria seria y no un proceso de prueba y error.*