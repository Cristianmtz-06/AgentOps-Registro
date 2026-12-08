# Investigación: Registro en AgentOps

# 1. Introducción

La evolución de los sistemas basados en Inteligencia Artificial Agéntica ha generado la necesidad de establecer mecanismos que permitan administrar de forma segura, controlada y reproducible los componentes que participan en la operación de agentes.

Dentro del marco de AgentOps, el componente denominado Registro (Registry) constituye un elemento fundamental para garantizar la publicación, versionamiento, almacenamiento, distribución, trazabilidad e integridad de los artefactos utilizados por los agentes.

El registro no debe entenderse únicamente como un repositorio de imágenes de contenedores. En arquitecturas modernas también participa en la administración de agentes, modelos, configuraciones, políticas, dependencias y metadatos que permiten el funcionamiento coordinado de ecosistemas compuestos por múltiples agentes interoperables.

---

# 2. Contexto de AgentOps

AgentOps es una disciplina que busca proporcionar mecanismos para administrar el ciclo de vida completo de agentes inteligentes.

Dentro de AgentOps existen diferentes áreas:

- Seguridad
- Gobernanza
- Trazabilidad
- Evaluación
- Identidad
- Observabilidad
- Catálogo
- Registro
- Administración del ciclo de vida
- Cumplimiento normativo

El componente de Registro está estrechamente relacionado con los demás dominios porque proporciona un repositorio confiable para almacenar los elementos utilizados por los agentes.

---

# 3. Definición de Registro en AgentOps

El Registro en AgentOps es el repositorio donde se publican, versionan y custodian:

- Agentes
- Artefactos ejecutables
- Configuraciones
- Prompts e instrucciones
- Modelos de IA
- Dependencias
- Políticas
- Evaluaciones
- Firmas digitales
- Metadatos

Su objetivo es garantizar:

- Integridad
- Procedencia
- Versionamiento
- Compatibilidad
- Despliegue reproducible
- Reversión de versiones
- Promoción entre ambientes
- Automatización de aprobaciones

---

# 4. Relación con MCP y A2A

## MCP (Model Context Protocol)

MCP es un protocolo que permite que los agentes accedan a herramientas, servicios y datos externos de forma estandarizada.

Ejemplos:

- Bases de datos
- Sistemas estadísticos
- Servicios geográficos
- APIs institucionales
- Documentos

Un servidor MCP proporciona capacidades que pueden ser utilizadas por múltiples agentes.

## A2A (Agent-to-Agent)

Agent-to-Agent es una arquitectura donde múltiples agentes cooperan e intercambian información utilizando protocolos estandarizados.

Dentro de A2A los agentes necesitan:

- Descubrir otros agentes.
- Conocer sus capacidades.
- Identificar versiones compatibles.
- Localizar endpoints de comunicación.

Por esta razón aparece el concepto de A2A Registry.

Un A2A Registry es un directorio centralizado donde los agentes publican sus capacidades y donde otros agentes pueden descubrirlas.

## Relación entre Registro, MCP y A2A

Los componentes no son excluyentes.

Ejemplo:

1. Un agente se registra en un A2A Registry.
2. El A2A Registry publica sus capacidades.
3. Otro agente descubre dichas capacidades.
4. El artefacto del agente se almacena en un Container Registry.
5. El agente utiliza herramientas ofrecidas por MCP Servers.

Por lo tanto:

**A2A Registry, MCP Server y Container Registry son componentes complementarios.**

---

# 5. Tipos de Registry

## 5.1 Container Registry

Almacena imágenes de contenedores.

Ejemplos:

- Docker Registry
- Harbor
- GitHub Container Registry
- Amazon ECR

### Ventajas

- Distribución de imágenes
- Versionamiento
- Integración con Docker
- Integración con Kubernetes

### Desventajas

- No administra agentes
- No permite descubrimiento A2A
- No gestiona capacidades

---

## 5.2 Service Registry

Permite registrar servicios para descubrimiento automático.

Ejemplos:

- Consul
- Netflix Eureka
- Apache ZooKeeper

### Ventajas

- Descubrimiento dinámico
- Balanceo de carga
- Alta disponibilidad

### Desventajas

- Orientado a microservicios
- No gestiona agentes inteligentes

---

## 5.3 Agent Registry

Almacena información relacionada con agentes.

Puede registrar:

- Nombre del agente
- Identificador
- Versión
- Capacidades
- Herramientas
- Modelo
- Dependencias
- Estado
- Endpoint
- Políticas

### Ventajas

- Descubrimiento de agentes
- Integración con A2A
- Integración con AgentOps
- Gestión de capacidades

### Desventajas

- Menor madurez tecnológica
- Requiere personalización

---

# 6. Herramientas Open Source Analizadas

## Docker Registry

Docker Registry es un registro open source orientado al almacenamiento de imágenes Docker.

### Ventajas

- Instalación sencilla
- Bajo consumo de recursos
- Fácil integración con Docker Compose

### Desventajas

- Sin gestión de agentes
- Sin descubrimiento A2A
- Sin catálogo de capacidades

---

## Harbor

Harbor es una plataforma empresarial open source para almacenamiento y gestión de artefactos OCI.

### Características

- Interfaz gráfica
- Control de acceso
- Gestión de usuarios
- Auditoría
- Versionamiento
- Replicación
- Trazabilidad

### Ventajas

- Seguridad avanzada
- Mayor trazabilidad
- Versionamiento robusto
- Integración empresarial

### Desventajas

- Mayor complejidad
- Mayor consumo de recursos

---

## Agent Registry

Implementación especializada orientada a arquitecturas AgentOps.

### Ventajas

- Compatible con A2A
- Compatible con MCP
- Gestión de capacidades

### Desventajas

- Requiere desarrollo adicional

---

# 7. Comparación de Herramientas

| Característica | Docker Registry | Harbor | Agent Registry |
|---------------|----------------|---------|---------------|
| Código Abierto | Sí | Sí | Sí |
| Versionamiento | Sí | Sí | Sí |
| Integridad | Básica | Avanzada | Configurable |
| Gestión de Agentes | No | Parcial | Sí |
| Descubrimiento A2A | No | No | Sí |
| Auditoría | Limitada | Sí | Configurable |
| Control de acceso | Básico | Avanzado | Configurable |
| Integración MCP | No | Parcial | Sí |
| Integración AgentOps | Baja | Alta | Alta |

---

# 8. Herramienta Seleccionada

## Harbor

Harbor fue seleccionado por ofrecer capacidades avanzadas de almacenamiento, administración, seguridad, trazabilidad y versionamiento de artefactos.

Además:

- Es Open Source.
- Funciona sobre Linux.
- Puede desplegarse mediante Docker Compose.
- Utiliza archivos YAML.
- Puede operar en ambientes aislados.
- Facilita la administración de artefactos utilizados por agentes.

---

# 9. Justificación

Harbor fue seleccionado porque cubre una mayor cantidad de requerimientos asociados al Registro dentro de AgentOps.

Las razones principales son:

- Control de versiones.
- Integridad de artefactos.
- Auditoría.
- Trazabilidad.
- Control de acceso.
- Operación sobre contenedores.
- Compatibilidad con Docker Compose.
- Compatibilidad con entornos Linux.
- Posibilidad de integración con MCP y A2A.

---

# 10. Propuesta para INEGI

```text
                MCP Server
                     |
                A2A Registry
                     |
     --------------------------------
     |              |              |
  Agente A      Agente B      Agente C
                     |
                     |
                  Harbor
       (Registro de artefactos)
```

# 11. Seguridad del Registro

Se recomienda implementar:

- Control de acceso basado en roles.
- HTTPS/TLS.
- Gestión de usuarios.
- Auditoría.
- Firmas digitales.
- Validación de procedencia.
- Restricción de puertos.
- Backups.
- Monitoreo continuo.

---

# 12. Conclusiones

El Registro dentro de AgentOps va más allá de un repositorio tradicional de imágenes.

Existen diferentes tipos de Registry y cada uno cumple una función específica dentro de arquitecturas modernas basadas en agentes.

Harbor constituye una alternativa open source adecuada para implementar la función de Registro debido a sus capacidades de administración, seguridad, trazabilidad y versionamiento.

---

# 13. Implementación Propuesta

## Tecnologías

- Ubuntu Linux
- Docker Engine
- Docker Compose
- Harbor
- YAML
- GitHub
- Markdown

## Funciones demostradas

- Publicación de artefactos.
- Versionamiento.
- Gestión de repositorios.
- Trazabilidad.
- Control de acceso.
- Recuperación de versiones.

---

# 14. Cumplimiento de Requerimientos

| Requerimiento | Cumplimiento |
|--------------|-------------|
| Open Source | Harbor |
| Linux | Ubuntu |
| Docker Compose | Sí |
| YAML | Sí |
| Ambiente aislado | Sí |
| Versionamiento | Sí |
| Integridad | Sí |
| Trazabilidad | Sí |
| Integración MCP | Posible |
| Integración A2A | Posible |

---

# 15. Integración del Registro con MCP y A2A

El Registro no funciona de manera aislada.

MCP proporciona herramientas y capacidades a los agentes.

A2A permite el descubrimiento e interoperabilidad de agentes.

Harbor implementa el componente de Registro almacenando y versionando los artefactos utilizados por dichos agentes.

---

# 16. Resultados de la Implementación

Durante la fase práctica se implementó Harbor sobre Ubuntu Linux utilizando Docker Compose y archivos YAML.

Se realizaron las siguientes actividades:

- Despliegue de Harbor.
- Creación del proyecto `inegi-agentops`.
- Construcción de la imagen `agente-censo:v1`.
- Publicación de `agente-censo:v1`.
- Construcción de la imagen `agente-censo:v2`.
- Publicación de `agente-censo:v2`.

Las pruebas permitieron validar:

- Publicación de artefactos.
- Registro centralizado.
- Versionamiento.
- Integridad mediante digest SHA256.
- Gestión de proyectos.
- Trazabilidad.

---

# 17. Conclusión Final

La investigación permitió identificar que Registry no representa una única tecnología, sino un conjunto de soluciones con diferentes responsabilidades dentro de AgentOps.

Asimismo, se determinó que MCP, A2A y Registro son componentes complementarios.

Finalmente, la implementación de Harbor permitió validar el almacenamiento, administración y versionamiento de artefactos mediante las versiones `agente-censo:v1` y `agente-censo:v2`, cumpliendo los objetivos definidos para el componente Registro dentro de AgentOps.
