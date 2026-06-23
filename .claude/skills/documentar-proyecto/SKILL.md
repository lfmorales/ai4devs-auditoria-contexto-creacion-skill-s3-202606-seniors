---
name: documentar-proyecto
description: >-
  Genera o actualiza la documentación de un proyecto de código existente:
  README, documento de arquitectura y notas de los módulos clave. Úsalo siempre
  que el usuario pida documentar un repositorio, generar o actualizar un README,
  explicar la arquitectura, preparar material de onboarding, o cuando mencione
  "documentar", "documentación", "README" o "arquitectura del proyecto", aunque
  no pida la skill explícitamente.
---

# Documentar un proyecto existente

Produce documentación precisa basada ÚNICAMENTE en el código real del
repositorio. No inventes comportamiento: si algo no se puede verificar leyendo
el código, márcalo como pendiente en lugar de suponerlo.

## 1. Inventario del repositorio
Antes de escribir nada, construye un mapa del proyecto:
- Estructura: `git ls-files | head -200` (o `fd -t f` si no es git).
- Ficheros de dependencias y build: package.json, pyproject.toml,
  requirements.txt, Cargo.toml, pom.xml, go.mod, Dockerfile,
  docker-compose.yml, *.tf, etc.
- Puntos de entrada (main, CLI, servidores, jobs/DAGs) y los tests.

## 2. Detección del stack
Determina lenguaje(s), framework(s), gestor de paquetes, sistema de build,
bases de datos y servicios externos, y cómo se ejecuta y despliega. Anota
versiones cuando aparezcan fijadas.

## 3. Análisis de arquitectura
Lee los puntos de entrada y sigue el flujo hacia los módulos principales.
Identifica componentes de alto nivel y su responsabilidad, el flujo de datos
o de petición, las abstracciones/interfaces clave, las dependencias entre
módulos y la configuración (variables de entorno, secretos, settings).
No documentes cada función: céntrate en lo que un nuevo integrante necesita
para orientarse.

## 4. Generación de la documentación
Salvo indicación contraria, genera un README.md y, si el proyecto tiene
cierta complejidad, un docs/ARCHITECTURE.md. Estructura del README:

```
# <Nombre del proyecto>
Una o dos frases: qué hace y para quién.
## Requisitos
Runtime y versiones, dependencias del sistema.
## Instalación
Comandos exactos extraídos del repo (no genéricos).
## Configuración
Variables de entorno y ficheros de settings, con ejemplos.
## Uso
Cómo arrancar lo principal, con comandos reales.
## Estructura del proyecto
Árbol de directorios anotado con la responsabilidad de cada parte.
## Tests
Cómo lanzar la batería de tests.
```

Para ARCHITECTURE.md: visión general, diagrama de componentes en Mermaid,
flujo de datos, decisiones de diseño relevantes y puntos de extensión.

## 5. Validación
- Comprueba que todo comando de instalación/uso aparece o se deduce del repo.
- Sin secciones vacías ni relleno: si falta información, deja "> TODO: ..."
  explícito.
- Si existía documentación previa, intégrala en vez de duplicarla y señala lo
  obsoleto.

## Estilo
Conciso y directo, en el idioma del repositorio (o el que pida el usuario).
Comandos en bloques de código. Diagramas en Mermaid cuando aporten.