# Protocolo de Inferencia Dirigida (PID)

El Protocolo de Inferencia Dirigida es el mecanismo operativo que transforma a una IA generativa en un motor de ingeniería de precisión. El principio es simple: **La IA no tiene permiso para ser creativa; solo tiene permiso para ser resolutiva dentro de un marco de restricciones.**

## El Problema: El "Vibe Coding" no supervisado
Sin PID, los agentes de IA tienden a:
- Mezclar lógica de negocio con llamadas a bases de datos.
- Inventar requerimientos que no fueron solicitados.
- Introducir deuda técnica para "hacer que las cosas funcionen rápido".

## La Solución: El Ciclo de Vida PID
Para cada tarea, por pequeña que sea, el agente debe seguir estas cinco fases innegociables:

### 1. Anclaje (Fase de Consulta)
Antes de tocar el teclado, el agente debe leer `/specs`. 
- **Objetivo:** Entender el "Business Case" y las entidades involucradas.
- **Resultado:** La IA confirma que entiende el requerimiento sin ambigüedades.

### 2. Definición de Contrato (Fase de Frontera)
Se definen las entradas y salidas en `/interfaces`.
- **Objetivo:** Blindar el sistema con esquemas de validación.
- **Resultado:** Un archivo `.schema` o `.types` que actúa como la única verdad de datos.

### 3. Implementación de Dominio (Fase de Pureza)
Se desarrolla la lógica en `/logic`.
- **Objetivo:** Crear funciones puras y tests unitarios.
- **Regla de Oro:** Esta capa no sabe si existe una base de datos o una web; solo procesa datos validados.

### 4. Implementación de Adaptador (Fase de Infraestructura)
Se conecta la lógica con el mundo real en `/adapters`.
- **Objetivo:** Escribir el código sucio (SQL, fetch, frameworks).
- **Acción:** El adaptador consume el esquema de la Fase 2 para validar todo lo que entra.

### 5. Auditoría y Cierre (Fase de Verificación)
El agente revisa su propio trabajo frente al Reglamento Constitucional.
- **Objetivo:** Limpiar el código y documentar la decisión en `/audit`.
- **Resultado:** Un sistema escalable y documentado.



## Los Tres "No" de la Inferencia Dirigida

1. **No a la Inferencia Acumulativa:** No permitas que la IA asuma que lo que hizo hace 10 mensajes sigue siendo la verdad absoluta. Oblígala a re-leer los archivos de `/specs` frecuentemente.
2. **No a la Lógica en Adaptadores:** Si una regla de negocio (ej: "solo mayores de 18 años") termina en un archivo de `/adapters`, el protocolo ha fallado.
3. **No al Código sin Esquema:** Si no hay contrato en `/interfaces`, no hay código en las otras capas.

---
*El PID es la diferencia entre un código que funciona hoy y un sistema que puedes mantener dentro de cinco años.*