# Conclusiones

# 1. Conclusión general

El desarrollo del proyecto AgentOps-Registro permitió comprender el papel del componente Registro dentro de arquitecturas modernas basadas en agentes inteligentes.

La investigación realizada demostró que el concepto de Registry dentro de AgentOps es más amplio que un simple repositorio de imágenes de contenedores, ya que puede involucrar mecanismos para almacenar artefactos, administrar versiones, mantener trazabilidad, aplicar controles de acceso y soportar procesos de gobierno tecnológico.

Además, se identificó la relación existente entre Registro, MCP (Model Context Protocol) y A2A (Agent-to-Agent), observando que estos componentes son complementarios dentro de una arquitectura orientada a agentes.

---

# 2. Aprendizajes obtenidos

Durante el desarrollo del proyecto se abordaron los siguientes aspectos:

1. La función del Registro dentro de AgentOps.
2. La relación entre Registro, MCP y A2A.
3. Los diferentes tipos de Registry utilizados en arquitecturas modernas.
4. El almacenamiento y versionamiento de artefactos.
5. La utilización de tecnologías Open Source.
6. La configuración de servicios mediante archivos YAML.
7. El despliegue de contenedores utilizando Docker y Docker Compose.
8. La administración de artefactos mediante Harbor.
9. La importancia de la trazabilidad e integridad de los artefactos.
10. La operación de plataformas de Registro en ambientes aislados.

---

# 3. Cumplimiento de los objetivos

Los objetivos planteados fueron cumplidos mediante la investigación, análisis e implementación de una solución de Registro basada en tecnologías Open Source.

Se investigaron conceptos asociados a:

- AgentOps.
- MCP.
- A2A.
- Container Registry.
- Service Registry.
- Agent Registry.

Asimismo, se compararon alternativas tecnológicas y se justificó la selección de Harbor como herramienta principal para implementar la función de Registro.

Finalmente, se realizó una implementación funcional validando la publicación y administración de artefactos.

---

# 4. Resultados alcanzados

Durante la fase práctica se logró:

- Instalar Docker sobre Ubuntu Linux.
- Configurar Docker Compose.
- Implementar Harbor como plataforma de Registro.
- Crear el proyecto privado `inegi-agentops`.
- Publicar el artefacto `agente-censo:v1`.
- Publicar el artefacto `agente-censo:v2`.
- Validar el versionamiento de artefactos.
- Verificar la integridad mediante digest SHA256.
- Administrar repositorios desde la interfaz web de Harbor.

Estos resultados permitieron demostrar de manera práctica las capacidades del componente Registro dentro de AgentOps.

---

# 5. Limitaciones y mejoras futuras

Como mejoras futuras se propone:

1. Implementar HTTPS/TLS.
2. Configurar autenticación empresarial.
3. Integrar escaneo automático de vulnerabilidades.
4. Incorporar firmas digitales de artefactos.
5. Implementar políticas de promoción entre ambientes.
6. Integrar Harbor con plataformas CI/CD.
7. Integrar Harbor con catálogos de agentes.
8. Evaluar mecanismos de integración con MCP y A2A.
9. Automatizar despliegues mediante pipelines.
10. Consolidar una arquitectura completa de AgentOps.

---

# 6. Conclusión Final

La investigación permitió identificar que AgentOps requiere mecanismos especializados para administrar los artefactos utilizados por agentes inteligentes.

El análisis realizado mostró que Harbor representa una alternativa Open Source adecuada para implementar la función de Registro debido a sus capacidades de almacenamiento, control de acceso, auditoría, versionamiento, trazabilidad e integridad.

La implementación práctica realizada sobre Ubuntu Linux utilizando Docker, Docker Compose y archivos YAML permitió validar de manera exitosa la publicación y administración de artefactos mediante las versiones `agente-censo:v1` y `agente-censo:v2`.

Por lo tanto, se concluye que Harbor constituye una solución viable para implementar el componente Registro dentro de una arquitectura AgentOps compatible con iniciativas MCP y A2A, cumpliendo además los requerimientos tecnológicos establecidos para el proyecto.
