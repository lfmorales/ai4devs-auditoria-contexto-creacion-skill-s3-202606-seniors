# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario: Luis Felipe Morales / lfmorales**
- **Fecha de entrega: 23/6/2026**
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): Proyecto PHP Laravel

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. El CLAUDE.md miente en la versión: dice Laravel 9, el código es Laravel 10. Un agente que confíe en él se equivocará.
2. La convención "una acción = una clase" (controllers invocables + Creators/Finders) es una decisión de equipo, no un estándar Laravel. Sin documentarla, el agente generará controllers REST clásicos que romperían el patrón.
3. Qué cola usa cada job y por qué están segregadas — no es deducible sin contexto operativo.
4. El patrón Fake* (FakeIntegrator, FakeBillingRepository) y cuándo usarlo en tests.
5. Reglas de negocio (cálculo de comisiones, prorrateo de reembolsos, periodos de trial, renovación de campañas) viven en Services pero su intención no está documentada.

---

## 2. SKILL.md de la skill creada (Parte B)



## 3. Diario de decisiones

*Skill creada:* documentar-proyecto

*Decisiones de diseño tomadas:*
- Decisión 1: Realizar un escaneo completo del proyecto. Útil para retomar proyectos heredados
- Decisión 2: Obtener información del Stack y la arquitectura
- Decisión 3: Idioma del usuario

*Qué me resultó fácil:*
- Creación del fichero skill

*Qué me resultó ambiguo o difícil de decidir:*
- La creación de la 

*Tiempo real invertido:*
- 2 horas

*Qué probarías si tuvieras más tiempo:*
- Refinar pruebas y lanzar con más tipos de proyectos

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Sí, lance el prompt para refinar la creación del proyecto.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Sí
- ¿El resultado fue el que querías? Fue bastante bueno.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
