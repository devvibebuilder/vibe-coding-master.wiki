# Gobernanza Constitucional

En Vibe Coding Master, la gobernanza no es opcional ni manual. Es un sistema de reglas programadas que el agente de IA debe consultar antes de cada token generado. El corazón de este sistema es el archivo `.cursorrules`.

## El Rol del Fiscal Técnico

El archivo `.cursorrules` actúa como un "Fiscal" que opera en tiempo real. Su misión es:
1. **Validación de Capas:** Impedir que la lógica de negocio se filtre a los adaptadores.
2. **Restricción de Complejidad:** Forzar funciones pequeñas y modulares.
3. **Integridad de Tipos:** Prohibir el uso de tipos genéricos o inseguros (como `any`).

## Mecanismos de Defensa Proactiva

El framework implementa lo que llamamos **Defensa Proactiva**. Si intentas pedirle a la IA algo que viole la arquitectura (por ejemplo, "conecta este botón directamente a la base de datos"), el fiscal debe:
- Detener la generación.
- Citar la sección violada del Reglamento Constitucional.
- Proponer la alternativa correcta basada en el flujo: Interfaces -> Logic -> Adapters.

## Auditoría de Decisiones (ADRs)

La gobernanza se extiende al directorio `/audit`. Cada decisión técnica importante debe quedar registrada como un **Architectural Decision Record (ADR)**. Esto permite que el contexto del proyecto no se pierda cuando cambias de modelo de IA o cuando el chat se vuelve demasiado largo.



---
*La gobernanza es lo que permite que el 'Vibe Coding' pase de ser un experimento a ser una metodología de grado empresarial.*