# AgentOps - Registro

## Autor

Cristian Eduardo de Luna Martínez

---

## Descripción

Este proyecto presenta la investigación e implementación del componente **Registro (Registry)** dentro de una arquitectura AgentOps.

El trabajo analiza la función del Registro dentro del ciclo de vida de agentes inteligentes, su relación con MCP (Model Context Protocol) y A2A (Agent-to-Agent), así como la evaluación de diferentes alternativas Open Source para la gestión de artefactos.

Como resultado de la investigación se seleccionó **Harbor** como plataforma principal para implementar el Registro debido a sus capacidades de almacenamiento, control de acceso, trazabilidad, auditoría y versionamiento.

---

## Objetivo

Implementar un Registro funcional mediante tecnologías Open Source que permita almacenar, administrar, publicar y versionar artefactos utilizados por agentes inteligentes dentro de una arquitectura AgentOps.

---

## Tecnologías Utilizadas

- Ubuntu Linux (WSL2)
- Docker Engine
- Docker Compose
- Harbor v2.14.0
- YAML
- GitHub
- Markdown

---

## Componentes Relacionados

### MCP (Model Context Protocol)

Permite que los agentes accedan a herramientas, servicios, APIs y recursos externos de forma estandarizada.

### A2A (Agent-to-Agent)

Permite la interoperabilidad entre agentes inteligentes mediante mecanismos de descubrimiento, comunicación y colaboración.

### Registro (Registry)

Permite almacenar, administrar, publicar y versionar artefactos utilizados por los agentes.

---

## Herramienta Seleccionada

### Harbor

Harbor fue seleccionado por ofrecer:

- Control de acceso basado en roles.
- Gestión de usuarios.
- Trazabilidad.
- Auditoría.
- Versionamiento de artefactos.
- Integridad mediante digest SHA256.
- Interfaz gráfica de administración.
- Compatibilidad con Docker Compose.
- Operación sobre Linux.
- Uso de archivos YAML.

---

## Arquitectura Implementada

```text
Ubuntu Linux
      |
Docker Engine
      |
Docker Compose
      |
Harbor
      |
Registro de artefactos
```

---

## Evidencias de Implementación

Durante la práctica se validó:

- Instalación de Docker.
- Instalación de Docker Compose.
- Despliegue de Harbor.
- Creación del proyecto privado `inegi-agentops`.
- Construcción de la imagen `agente-censo:v1`.
- Publicación de `agente-censo:v1`.
- Construcción de la imagen `agente-censo:v2`.
- Publicación de `agente-censo:v2`.

---

## Resultados Obtenidos

La implementación permitió validar:

- Publicación de artefactos.
- Registro centralizado.
- Versionamiento.
- Integridad.
- Trazabilidad.
- Control de acceso.
- Administración de repositorios.
- Compatibilidad con AgentOps.

---

## Documentación

La documentación completa se encuentra en:

- `docs/investigacion.md`
- `docs/implementacion.md`
- `docs/conclusions.md`
- `docs/etica.md`

---

## Estado Actual

✅ Investigación completada.

✅ Implementación completada.

✅ Harbor desplegado correctamente.

✅ Proyecto `inegi-agentops` creado.

✅ Repositorio `agente-censo` publicado.

✅ Versiones `v1` y `v2` validadas.

✅ Requisitos de Registro para AgentOps cubiertos.
