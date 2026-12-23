# CI Central 〞 GitHub Actions

Repositorio centralizado de componentes reutilizables para pipelines de
Integraci車n Continua y Entrega Continua (CI/CD).

Desarrollado como parte del Trabajo Pr芍ctico Integrador del curso de CI/CD.

**Autora:** Gabriela Laura Anchipi

## Objetivo

Centralizar la l車gica de CI/CD para evitar duplicaci車n de c車digo,
estandarizar los procesos de construcci車n, optimizar las ejecuciones
y garantizar controles de seguridad antes de publicar im芍genes Docker.

## Estructura del repositorio

```text
ci-central/
念岸岸 .github/
岫   念岸岸 actions/
岫   岫   弩岸岸 setup-node/
岫   岫       弩岸岸 action.yml
岫   弩岸岸 workflows/
岫       念岸岸 reusable-node-build.yml
岫       念岸岸 reusable-node-matrix.yml
岫       弩岸岸 reusable-docker-trivy.yml
弩岸岸 README.md
```

## Composite Action: setup-node

Centraliza la preparaci車n del entorno Node.js:

- Checkout del c車digo fuente.
- Configuraci車n de Node.js.
- Node.js 24 como versi車n predeterminada.
- Cach谷 de dependencias npm.
- Instalaci車n reproducible mediante npm ci.
- Posibilidad de especificar el commit a descargar.
- Desactivaci車n de la persistencia de credenciales del checkout.

## Workflows reutilizables

### reusable-node-build.yml

Pipeline de integraci車n continua que utiliza la Composite Action
setup-node para:

- Preparar el entorno Node.js.
- Ejecutar los tests automatizados.
- Compilar la aplicaci車n.
- Publicar los artefactos de compilaci車n.

### reusable-node-matrix.yml

Valida la compatibilidad de la aplicaci車n con distintas versiones
de Node.js mediante una estrategia matrix.

Versiones utilizadas:

- Node.js 22.
- Node.js 24.

La configuraci車n fail-fast: false permite ejecutar todas las
versiones independientemente del resultado de cada una.

### reusable-docker-trivy.yml

Workflow reutilizable de construcci車n, seguridad y publicaci車n
de im芍genes Docker.

Etapas:

1. Preparaci車n del entorno mediante la Composite Action.
2. Identificaci車n del commit a construir.
3. Generaci車n de metadatos y tags Docker.
4. Configuraci車n de Docker Buildx.
5. Construcci車n local de la imagen sin realizar push.
6. Escaneo de vulnerabilidades mediante Trivy.
7. Autenticaci車n en GitHub Container Registry.
8. Publicaci車n de la imagen previamente escaneada.

## Security Gate

Trivy funciona como control obligatorio antes de publicar la imagen.

Configuraci車n:

- Severidad: CRITICAL.
- Exit code: 1.
- Vulnerabilidades del sistema operativo y de las librer赤as.
- Evaluaci車n de vulnerabilidades con y sin correcci車n disponible.

Si se detecta una vulnerabilidad cr赤tica, el pipeline falla
y la imagen no se publica.

## Optimizaci車n

- Cach谷 de dependencias npm.
- Cach谷 de capas Docker mediante GitHub Actions.
- Reutilizaci車n de workflows.
- Reutilizaci車n de Composite Actions.
- Instalaci車n reproducible mediante package-lock.json.

## Seguridad y trazabilidad

- Permisos expl赤citos de GitHub Actions.
- Autenticaci車n en GHCR mediante GITHUB_TOKEN.
- Escaneo obligatorio antes de publicar im芍genes.
- Tag de imagen basado en el SHA completo del commit.
- Tag latest para la versi車n correspondiente a main.
- Metadatos OCI que identifican la revisi車n del c車digo fuente.
- Publicaci車n de la misma imagen que super車 el escaneo.

## Repositorio consumidor

[api-demo](https://github.com/ganchipi/api-demo)

Este repositorio consume los workflows reutilizables definidos
en CI Central, evitando duplicar la l車gica de los pipelines.

## Evidencias

- [CI exitoso](https://github.com/ganchipi/api-demo/actions/runs/51203925350)
- [Security Gate bloqueado](https://github.com/ganchipi/api-demo/actions/runs/51201227162)
- [CD exitoso](https://github.com/ganchipi/api-demo/actions/runs/51204037786)


---

**Mantenido por:** @ganchipi  
**��ltima actualizaci籀n:** Diciembre 2026
