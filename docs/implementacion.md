# Implementación del Registro en AgentOps

# 1. Objetivo

Implementar y verificar un componente de Registro para AgentOps utilizando Harbor como plataforma Open Source para el almacenamiento, administración y versionamiento de artefactos utilizados por agentes inteligentes.

La implementación busca demostrar el uso de tecnologías de contenerización compatibles con Linux, Docker Compose y archivos YAML, permitiendo además la operación en ambientes aislados.

---

# 2. Tecnologías utilizadas

Las tecnologías utilizadas durante la implementación fueron:

- Ubuntu Linux (WSL2).
- Docker Engine.
- Docker Compose.
- Harbor v2.14.0.
- YAML.
- GitHub.
- Markdown.

La elección de estas tecnologías se realizó considerando los requerimientos establecidos para la implementación de soluciones Open Source orientadas a AgentOps.

---

# 3. Arquitectura implementada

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

En esta arquitectura Docker proporciona el entorno de ejecución de contenedores, Docker Compose permite administrar servicios mediante archivos YAML y Harbor implementa las funciones de Registro.

---

# 4. Instalación del entorno

## 4.1 Preparación de Ubuntu

Se utilizó Ubuntu Linux ejecutado mediante WSL2.

La instalación fue validada mediante:

```bash
uname -a
```

y mediante la ejecución de contenedores de prueba.

---

## 4.2 Verificación de Docker

Validación realizada con:

```bash
docker --version
```

Resultado esperado:

```text
Docker version 29.x
```

---

## 4.3 Verificación de Docker Compose

Validación realizada con:

```bash
docker compose version
```

Resultado esperado:

```text
Docker Compose version
```

---

## 4.4 Prueba de contenedores

Para confirmar el funcionamiento de Docker se ejecutó:

```bash
docker run hello-world
```

La ejecución correcta confirmó la operación del motor de contenedores.

---

# 5. Implementación de Harbor

Harbor fue seleccionado por ofrecer capacidades avanzadas de administración de artefactos orientadas a entornos empresariales y arquitecturas AgentOps.

## Componentes desplegados

Durante la instalación se desplegaron los siguientes servicios:

- harbor-core
- harbor-db
- harbor-jobservice
- harbor-portal
- harbor-log
- registry
- registryctl
- redis
- nginx

La instalación se realizó utilizando Docker Compose.

---

# 6. Configuración

La configuración principal se realizó mediante el archivo:

```text
harbor.yml
```

El cual fue utilizado para definir:

- Hostname.
- Servicios internos.
- Configuración de almacenamiento.
- Control de acceso.
- Parámetros de despliegue.

La configuración se basa en archivos YAML, cumpliendo los requerimientos establecidos para la práctica.

---

# 7. Validación de la plataforma

Después de la instalación se verificó el estado de los servicios mediante:

```bash
docker ps
```

La salida mostró los servicios de Harbor en ejecución.

Posteriormente se accedió a:

```text
http://localhost
```

permitiendo ingresar a la interfaz de administración.

---

# 8. Creación del proyecto

Con la plataforma operativa se creó el proyecto privado:

```text
inegi-agentops
```

Este proyecto funciona como contenedor lógico para organizar artefactos, versiones y repositorios asociados a la práctica.

---

# 9. Construcción del artefacto

Se construyó una imagen Docker de prueba denominada:

```text
agente-censo:v1
```

utilizando un Dockerfile básico.

La construcción fue realizada mediante:

```bash
docker build -t agente-censo:v1 .
```

---

# 10. Publicación del artefacto

Después de autenticar el cliente Docker contra Harbor se ejecutó:

```bash
docker push
```

publicando la imagen dentro del proyecto:

```text
inegi-agentops
```

El repositorio generado fue:

```text
agente-censo
```

---

# 11. Versionamiento

Una de las funciones principales del Registro consiste en administrar múltiples versiones de un mismo artefacto.

Para validar esta funcionalidad se publicaron dos versiones:

```text
agente-censo:v1
```

y

```text
agente-censo:v2
```

La plataforma Harbor almacenó ambas versiones dentro del mismo repositorio.

---

# 12. Integridad y trazabilidad

Harbor genera identificadores únicos para cada artefacto mediante digest SHA256.

Esto permite:

- Verificar integridad.
- Detectar modificaciones.
- Mantener trazabilidad.
- Garantizar procedencia.

Estas capacidades son fundamentales dentro de AgentOps.

---

# 13. Operación en ambientes aislados

La instalación inicial requiere acceso a Internet para descargar dependencias e imágenes.

Sin embargo, una vez desplegado Harbor y almacenados los artefactos necesarios, la plataforma puede operar dentro de una red aislada.

Esto permite:

- Distribuir artefactos.
- Recuperar versiones.
- Mantener repositorios privados.
- Ejecutar despliegues reproducibles.

sin depender permanentemente de Internet.

---

# 14. Evidencias obtenidas

Durante la práctica se obtuvieron las siguientes evidencias:

1. Docker instalado correctamente.
2. Docker Compose operativo.
3. Ejecución de contenedores.
4. Harbor instalado y funcionando.
5. Proyecto privado `inegi-agentops`.
6. Repositorio `agente-censo`.
7. Publicación de artefactos.
8. Versiones `v1` y `v2`.
9. Gestión de artefactos desde Harbor.

---

# 15. Resultados

La implementación permitió validar:

- Registro de artefactos.
- Publicación de contenedores.
- Versionamiento.
- Control de acceso.
- Trazabilidad.
- Integridad mediante SHA256.
- Administración de proyectos.
- Compatibilidad con Docker Compose.
- Uso de YAML.
- Operación sobre Linux.

---

# 16. Conclusión

La implementación práctica permitió validar Harbor como herramienta Open Source para el componente Registro dentro de AgentOps.

Las pruebas realizadas demostraron la capacidad de almacenar, administrar, versionar y distribuir artefactos mediante una plataforma compatible con Linux, Docker Compose y archivos YAML.

La publicación de las versiones `agente-censo:v1` y `agente-censo:v2` dentro del proyecto `inegi-agentops` permitió comprobar las capacidades de versionamiento, trazabilidad e integridad requeridas para un Registro moderno dentro de arquitecturas basadas en agentes.
