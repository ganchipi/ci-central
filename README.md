# ci-central - Plantillas Corporativas CI/CD

Repositorio centralizado con workflows reutilizables y composite actions para estandarizar los pipelines CI/CD de la organización.

## 🎯 Objetivo

Proveer plantillas corporativas que permitan a los equipos de desarrollo:
- Implementar pipelines CI/CD consistentes sin duplicar configuración
- Mantener estándares de calidad y seguridad centralizados
- Acelerar el setup de nuevos proyectos

---

## 📦 Workflows Disponibles

### 1. `reusable-node-build.yml`

Build y test de aplicaciones Node.js con caché de dependencias y subida de artefactos.

**Uso:**
```yaml
jobs:
  build:
    name: Build y Test
    uses: ganchipi/ci-central/.github/workflows/reusable-node-build.yml@main
    with:
      node-version: '20'  # Opcional, default: 20
    secrets: inherit
```

**Qué hace:**
- Checkout del código
- Configuración de Node.js con caché de npm
- Ejecución de tests (`npm test`)
- Build de la aplicación (`npm run build`)
- Subida del directorio `dist/` como artefacto

---

### 2. `reusable-node-matrix.yml`

Test de compatibilidad en múltiples versiones de Node.js (18, 20, 22).

**Uso:**
```yaml
jobs:
  compatibility:
    name: Compatibilidad de versiones
    uses: ganchipi/ci-central/.github/workflows/reusable-node-matrix.yml@main
    secrets: inherit
```

**Qué hace:**
- Ejecuta tests en Node.js 18, 20 y 22 en paralelo
- Usa `fail-fast: false` para ver resultados de todas las versiones
- Instala dependencias con `npm ci` y ejecuta `npm test`

---

### 3. `reusable-docker-trivy.yml`

Build de imagen Docker, escaneo de seguridad con Trivy y push a registry.

**Uso:**
```yaml
jobs:
  deploy:
    name: Build y Deploy
    uses: ganchipi/ci-central/.github/workflows/reusable-docker-trivy.yml@main
    with:
      image_name: mi-app           # Requerido: nombre de la imagen
      registry: ghcr.io            # Opcional, default: ghcr.io
      dockerfile_path: .           # Opcional, default: .
      context: .                   # Opcional, default: .
    secrets: inherit
```

**Qué hace:**
- Build de imagen Docker con Buildx
- Escaneo de vulnerabilidades con Trivy (CRITICAL y HIGH)
- Push a registry con tags `latest` y `sha-xxxxxxx`
- Login automático usando `GITHUB_TOKEN`

**Configuración de permisos necesaria en el caller:**
```yaml
permissions:
  contents: read
  packages: write
```

---

## 🔧 Composite Actions

### `setup-node`

Configura Node.js con la versión especificada e instala dependencias con caché de npm.

**Ubicación:** `.github/actions/setup-node/action.yml`

**Uso:**
```yaml
steps:
  - uses: actions/checkout@v4
  
  - name: Configurar Node.js con caché
    uses: ganchipi/ci-central/.github/actions/setup-node@main
    with:
      node-version: '20'  # Opcional, default: 20
  
  - name: Correr tests
    run: npm test
```

**Qué hace:**
- Configura Node.js usando `actions/setup-node@v4`
- Habilita caché de npm automáticamente
- Ejecuta `npm ci` para instalar dependencias

---

## 🚀 Instrucciones de Consumo

Para usar estas plantillas en tu proyecto:

1. **Referencia desde otro repositorio** usando la sintaxis:
   ```
   ganchipi/ci-central/.github/workflows/WORKFLOW_NAME@main
   ```

2. **Siempre incluir `secrets: inherit`** para que `GITHUB_TOKEN` esté disponible

3. **Para el workflow Docker + Trivy**, configurar permisos en el caller:
   ```yaml
   permissions:
     contents: read
     packages: write
   ```

---

## 📋 Ejemplo Completo

Ver el repositorio [`ganchipi/api-demo`](https://github.com/ganchipi/api-demo) para un ejemplo completo de consumo de estas plantillas.

---

## 🔒 Seguridad

- **Trivy scan:** Configurado para detectar CVEs CRITICAL y HIGH con fix disponible
- **Registry login:** Usa `GITHUB_TOKEN` automáticamente (no requiere configuración de secrets adicionales)
- **Caché:** Layers de Docker y dependencias de npm usan GitHub Actions cache

---

## 📝 Versionado

- **`@main`**: Última versión estable (recomendado para desarrollo)
- **`@vX.Y.Z`**: Tags específicos para producción (próximamente)

---

## 🤝 Contribuir

Para agregar o modificar plantillas:
1. Fork del repositorio
2. Crear rama con nombre descriptivo (`feature/nueva-plantilla`)
3. Testear la plantilla en un proyecto de prueba
4. Abrir Pull Request con documentación actualizada

---

**Mantenido por:** @ganchipi  
**Última actualización:** Diciembre 2026
