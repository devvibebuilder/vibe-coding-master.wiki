# Guía de Onboarding: Tu primer proyecto con Vibe Coding Master

Bienvenido al estándar de oro para el desarrollo asistido por IA. Esta guía te llevará de una carpeta vacía a una arquitectura blindada en minutos.

## 1. Preparación del Entorno
Antes de pedirle a la IA que escriba una sola línea de código, asegúrate de tener:
- Un IDE agéntico (Cursor o Windsurf preferiblemente).
- El archivo `.cursorrules` en la raíz (esto activa al "Fiscal Técnico").

## 2. El Ritual de Inicio (Initial Handshake)
Copia el prompt de "Protocolo de Arranque" del README.md y pégalo en el chat de tu IDE. 
**¿Qué sucede aquí?** La IA leerá la Constitución del proyecto y se pondrá en "Modo Consultor", negándose a programar hasta entender el negocio.

## 3. Definición del Business Case
Dirígete a `specs/plantilla_vision.md`. No intentes llenarlo todo tú solo; deja que la IA te entreviste. 
- Define la **Ineficiencia Operativa** que quieres resolver.
- Identifica las **Entidades** (Ej: Usuario, Factura, Sensor).

## 4. El Flujo de Trabajo PID (Inferencia Dirigida)
Sigue este orden estricto para evitar la deuda técnica:
1. **Interfaces:** Crea los esquemas de validación (Zod, Pydantic, etc.).
2. **Logic:** Implementa la función pura. Si la IA intenta importar una base de datos aquí, el Fiscal (.cursorrules) la detendrá.
3. **Adapters:** Conecta la lógica con el mundo exterior.



---
*Recuerda: Si la IA se vuelve "creativa" y rompe las capas, cítale la Sección 1 del Reglamento.*