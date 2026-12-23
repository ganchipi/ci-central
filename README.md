# CI Central — Plantillas reutilizables de CI/CD

> **Trabajo Práctico Integrador · Curso CI/CD · UTN.BA**

Repositorio centralizado de workflows reutilizables y Composite Actions para estandarizar los pipelines de integración y entrega continua, reducir la duplicación de código y aplicar controles de seguridad antes de publicar imágenes Docker.

**Autora:** [Gabriela Laura Anchipi (@ganchipi)](https://github.com/ganchipi)

## 🎯 Objetivo

- Aplicar el principio **DRY** y separar la lógica de CI/CD del código de las aplicaciones.
- Reducir los tiempos de ejecución mediante caché de dependencias y capas Docker.
- Centralizar los estándares de calidad, seguridad y trazabilidad.
- Facilitar la incorporación de nuevos repositorios consumidores.

---

## 📂 Estructura del repositorio

```text
ci-central/
├── .github/
│   ├── actions/
│   │   └── setup-node/
│   │       └── action.yml
│   └── workflows/
│       ├── reusable-node-build.yml
│       ├── reusable-node-matrix.yml
│       └── reusable-docker-trivy.yml
└── README.md
```

## 🔧 Composite Action

### `setup-node`

Centraliza el checkout del código, la configuración de Node.js, la caché de npm y la instalación reproducible mediante `npm ci`. Utiliza Node.js 24 de forma predeterminada y permite seleccionar el commit mediante `checkout-ref`.

**Ejemplo de consumo:**

```yaml
steps:
  - name: Preparar ambiente Node.js
    uses: ganchipi/ci-central/.github/actions/setup-node@main
    with:
      node-version: '24'

  - name: Ejecutar tests
    run: npm test
```

No requiere un checkout adicional: la Composite Action ya lo realiza y desactiva la persistencia de credenciales.

---

## 📦 Workflows disponibles

| Workflow | Responsabilidad |
| --- | --- |
| [reusable-node-build.yml](.github/workflows/reusable-node-build.yml) | Build, tests y artefactos |
| [reusable-node-matrix.yml](.github/workflows/reusable-node-matrix.yml) | Compatibilidad con Node.js 22 y 24 |
| [reusable-docker-trivy.yml](.github/workflows/reusable-docker-trivy.yml) | Build Docker, Security Gate y publicación |

### 1. Build y Test — `reusable-node-build.yml`

Prepara el entorno mediante la Composite Action, ejecuta los tests, compila la aplicación y publica el directorio `dist/` como artefacto.

```yaml
jobs:
  build:
    name: Build y Test
    uses: ganchipi/ci-central/.github/workflows/reusable-node-build.yml@main
    with:
      node-version: '24'
```

### 2. Matrix de versiones — `reusable-node-matrix.yml`

Ejecuta los tests en Node.js **22 y 24** de manera paralela. La configuración `fail-fast: false` permite visualizar el resultado de las dos versiones aunque alguna falle.

```yaml
jobs:
  compatibility:
    name: Compatibilidad de versiones
    uses: ganchipi/ci-central/.github/workflows/reusable-node-matrix.yml@main
```

### 3. Docker + Trivy — `reusable-docker-trivy.yml`

Construye la imagen localmente con Docker Buildx, la escanea y, únicamente si supera los controles, la publica en GitHub Container Registry.

```yaml
permissions:
  contents: read
  packages: write

jobs:
  deploy:
    name: Build, Scan y Deploy
    uses: ganchipi/ci-central/.github/workflows/reusable-docker-trivy.yml@main
    with:
      image_name: mi-app
      registry: ghcr.io
      source_sha: ${{ github.sha }}
      node-version: '24'
```

**Parámetros:**

| Input | Tipo | Valor predeterminado |
| --- | --- | --- |
| `image_name` | string | Obligatorio |
| `registry` | string | `ghcr.io` |
| `dockerfile_path` | string | `.` |
| `context` | string | `.` |
| `source_sha` | string | Vacío |
| `node-version` | string | `24` |
| `gatekeeper_demo` | boolean | `false` |

`gatekeeper_demo` habilita una protección para pruebas controladas: si Trivy no detecta vulnerabilidades críticas en una imagen antigua, se bloquea la publicación de todos modos, dejando explícito que el bloqueo fue preventivo y no una detección de Trivy.

---

## 🔒 Seguridad y trazabilidad

El Security Gate escanea vulnerabilidades del sistema operativo y de las librerías mediante Trivy.

| Configuración de Trivy | Valor |
| --- | --- |
| Severidad | `CRITICAL` |
| Código de salida ante detección | `1` |
| Ignorar vulnerabilidades sin corrección | `false` |
| Tipos de vulnerabilidades | `os,library` |

- El build se realiza con `push: false` y `load: true`.
- La autenticación en GHCR se realiza **después** del escaneo mediante `GITHUB_TOKEN`.
- Se publica la misma imagen que fue escaneada, sin reconstruirla.
- El tag principal utiliza el SHA completo del commit.
- El tag `latest` corresponde a una publicación de la revisión vigente de `main` según el contexto de ejecución.
- Los metadatos OCI incluyen la revisión del código fuente.

## ⚡ Optimización

- Caché de dependencias npm con la Composite Action.
- Caché de capas Docker mediante el backend de GitHub Actions.
- Instalación reproducible mediante `package-lock.json`.
- Workflows y acciones reutilizables.
- Artefactos de build para conservar los resultados de compilación.

---

## 🚀 Repositorio consumidor

[**api-demo**](https://github.com/ganchipi/api-demo) demuestra el consumo de estas plantillas en una aplicación Express, con pipelines CI y CD separados.

## 📋 Evidencias

| Ejecución | Resultado | Enlace |
| --- | --- | --- |
| CD #9 | ❌ Security Gate bloqueado | [GitHub Actions](https://github.com/ganchipi/api-demo/actions/runs/51201227162) |
| CI #4 | ✅ Exitoso | [GitHub Actions](https://github.com/ganchipi/api-demo/actions/runs/51203925350) |
| CD #10 | ✅ Exitoso | [GitHub Actions](https://github.com/ganchipi/api-demo/actions/runs/51204037786) |

Consultar también el [historial de ejecuciones](https://github.com/ganchipi/api-demo/actions) para las pruebas posteriores.

## 📝 Versionado

El proyecto consume las plantillas mediante `@main` para facilitar su evolución durante el curso. En un contexto productivo sería recomendable fijar referencias inmutables o versiones publicadas y validadas.

---

**Gabriela Laura Anchipi · TP Integrador CI/CD · UTN.BA · Diciembre 2026**
