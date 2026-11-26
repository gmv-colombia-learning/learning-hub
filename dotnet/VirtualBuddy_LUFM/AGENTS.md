# Project Agent Instructions

Este proyecto trabaja utilizando Spec-Driven Development (SDD).

## Fuentes de verdad

- Reglas obligatorias del agente:
  `spec_custom/agents_dev_rules.md`

- Reglas y convenciones de desarrollo:
  `spec_custom/dev_rules.md`

- Plantilla oficial de especificaciones:
  `spec_custom/spec_template.md`

- Contexto general del proyecto:
  `spec_custom/context/`

- Contexto o descripción del proyecto:
  `spec_custom/context/desc.md`

- Contexto o descripción del diseño y arquitectura:
  `spec_custom/context/design-arch.md`

- Especificaciones:
  `spec_custom/specs/`

## Protocolo obligatorio

Para cualquier solicitud relacionada con una feature, bug, module,
cambio funcional o implementación:

1. Aplicar las reglas de `spec_custom/agents_dev_rules.md` y `spec_custom/dev_rules.md`.
2. Identificar el dominio, entidad, módulo o flujo afectado.
3. Consultar las specs existentes.
4. Consultar únicamente el contexto del proyecto que sea relevante.
5. No inventar requisitos faltantes.
6. No modificar código antes de tener una spec válida y lista para implementar.
7. No ampliar el scope de una spec.
8. No eliminar código existente sin evaluar impacto y respetar las reglas del proyecto.
9. No afectar otros flujos fuera del alcance sin informar al usuario.
10. Validar la implementación contra la spec al finalizar.
11. Siempre realizar recomendaciones, actuando como Senior, Arquitecto, QA y Analista de requirimientos,
    pero expresandose de manera entendible tanto para un Senior y para un junior.

## Intenciones SDD

Las principales intenciones de trabajo son:

- FEATURE: funcionalidad sobre un módulo o dominio existente.
- BUG: corrección de comportamiento existente.
- MODULE: creación o definición de un nuevo módulo o dominio, por ejemplo customer/cliente, bill/factura etc.
- IMPLEMENT: implementación de una spec aprobada.

Si una solicitud funcional no utiliza explícitamente un comando,
seguir igualmente este protocolo SDD.

## Regla principal

La spec define QUÉ debe hacerse.

Las reglas de desarrollo definen CÓMO debe implementarse.

Nunca utilizar decisiones técnicas como sustituto de requisitos funcionales faltantes,
pero siempre recomendar mejores prácticas o lo que considere pertinente a hacer, para luego aprobar.
