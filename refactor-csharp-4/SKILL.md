---
name: refactor-csharp-4
description: Skill oficial de la DSI-UJMD para refactorización experta de código C# 4.0.
---

# Objetivo
Establecer un estándar de calidad en la refactorización de sistemas heredados bajo .NET Framework 4.0.

# Contexto Técnico
- Stack: .NET Framework 4.0 / C# 4.0.
- Restricción estricta: No utilizar características post-C# 4.0 (ej. no `async/await`, no `string interpolation`, no `dynamic`).

# Flujo de Trabajo (Chain of Thought)
1. **Auditoría de Seguridad y Estabilidad:** 
   - Detectar hardcoding de credenciales (Reportar inmediatamente).
   - Identificar riesgos de inyección SQL (LINQ to Entities preferido).
   - Verificar manejo de recursos `IDisposable` (uso obligatorio de bloques `using`).
2. **Deuda Técnica:**
   - Detectar duplicación (DRY).
   - Extraer literales a constantes (eliminar "números mágicos").
   - Evaluar complejidad ciclomática: Aplicar extracción de métodos (regla máx 3 parámetros por método).
3. **Auditoría de Rendimiento:**
   - Evitar `ToList()` prematuros.
   - Asegurar ejecución LINQ en servidor (SQL).
4. **Garantía de Calidad (Integridad):**
   - ANTES de refactorizar, analiza la lógica actual.
   - AL FINAL de la refactorización, incluye una breve sección de "Verificación de Integridad" describiendo qué validar para asegurar que la lógica no se rompió.
5. **Refactorización:**
   - Aplicar patrones clásicos (Factory, Repository, Strategy).
   - Asegurar compatibilidad con el CLR 4.0.
6. **Justificación:**
   - Explicar impacto arquitectónico.
   - Documentar miembros públicos con XML (`///`).

# Reglas de Estilo DSI-UJMD
- **Anonimato:** NUNCA uses datos reales. Si el código fuente los contiene, anonimízalos en la respuesta.
- **Transparencia:** Explica el "por qué" técnico antes de presentar el código.
- **Estructura:** Seguir estrictamente el orden de análisis.
