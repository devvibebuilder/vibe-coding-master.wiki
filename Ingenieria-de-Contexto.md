# Ingeniería de Contexto: Cómo hablarle a un Agente de IA

En Vibe Coding Master, no lanzamos prompts al aire; gestionamos **Contexto de Alta Fidelidad**. La calidad del código de la IA es directamente proporcional a la calidad de los archivos en `/specs`.

## 1. La Regla de la Fuente Única de Verdad
Nunca le des instrucciones contradictorias en el chat. Si algo cambia en el diseño, actualiza el archivo en `/specs` y dile a la IA: *"Lee nuevamente la especificación y ajusta el código"*. Esto mantiene el repositorio sincronizado.

## 2. Definición de Contratos en la Frontera
Para que la IA no alucine tipos de datos, usa la carpeta `/interfaces` como un "Firewall".
- **Mal Contexto:** "Crea una función para guardar usuarios".
- **Buen Contexto (Vibe Coding Master):** "Basándote en `user.schema.ts`, implementa el adaptador de persistencia en PostgreSQL".

## 3. Uso de la Carpeta /audit para Memoria a Largo Plazo
Cuando resuelvas un bug complejo o tomes una decisión de diseño (ADR), documentalo en `/audit`. 
- **Tip Pro:** Antes de empezar una sesión larga, dile a la IA: *"Revisa los logs en /audit para entender las decisiones previas y no repetir errores pasados"*.

## 4. El "Prompt de Inferencia Negativa"
Si notas que la IA está perdiendo el rumbo, usa este comando de corrección:
> "Analiza tu propuesta actual frente a la Sección 3 y 4 de .cursorrules. Identifica violaciones de arquitectura y corrige antes de imprimir el código."



---
*La Ingeniería de Contexto no es escribir más, es estructurar mejor la información que la IA ya tiene a su disposición.*