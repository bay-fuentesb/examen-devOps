# examen-devOps · ms-vehiculos

Evaluación Final Transversal · DOY0101 Ingeniería DevOps · Duoc UC

Microservicio **ms-vehiculos** (CRUD de vehículos) con ciclo de vida automatizado: control de versiones, pipeline CI/CD en GitHub Actions, contenedores Docker, análisis de calidad y seguridad, y despliegue continuo en AWS EC2.

## Integrantes

| Nombre | Aporte principal |
|---|---|
| Yvanni Munoz | [ej. pipeline, Docker] |
| Bayron Fuentes | [ej. seguridad, despliegue] |

## Tecnologías

| Área | Herramienta |
|---|---|
| Aplicación | Java 21, Spring Boot 4.0.10, Spring Data JPA, Maven |
| Base de datos | MySQL 8.0 |
| Documentación API | springdoc-openapi (Swagger UI) |
| Pruebas | JUnit / Spring Boot Test, JaCoCo (cobertura) |
| Contenedores | Docker (multi-stage), Docker Compose |
| CI/CD | GitHub Actions |
| Seguridad | Gitleaks, Snyk, Trivy |
| Calidad | SonarCloud (Quality Gate) |
| Registro de imágenes | GitHub Container Registry (GHCR) y Docker Hub (opcional) |
| Despliegue | AWS EC2 vía SSH + Docker Compose |

## Estructura del repositorio

```
examen-devOps/
├── .github/workflows/
│   └── ci-seguridad.yml     # Pipeline CI/CD completo
├── ms-vehiculos/
│   ├── Dockerfile           # Multi-stage: test -> builder -> runtime
│   ├── pom.xml
│   └── src/                 # Código (controller, service, repository, model, dto) y tests
├── docker-compose.yml       # MySQL + ms-vehiculos
└── README.md
```

## API

Base: `http://localhost:9004`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Health / página de inicio |
| GET | `/api/v1/vehiculos` | Listar vehículos |
| GET | `/api/v1/vehiculos/{id}` | Obtener por id |
| POST | `/api/v1/vehiculos` | Crear |
| PUT | `/api/v1/vehiculos/{id}` | Actualizar |
| DELETE | `/api/v1/vehiculos/{id}` | Eliminar |

Swagger UI: `/swagger-ui.html`

---

## 1. Estrategia de branching (IE1, IE2, IE5)

### Modelo elegido: Git Flow simplificado

### Modelos considerados

| Modelo | Ventaja | Evaluación |
|---|---|---|
| **Git Flow** | Separa desarrollo, integración y correcciones urgentes | Base de nuestro modelo, sin ramas `release` |
| **GitHub Flow** | Muy simple: `main` + ramas cortas | Insuficiente: queremos una rama de integración (`develop`) donde el CI valide antes de llegar a producción |
| **Trunk-based** | Integración muy frecuente | Exige alta madurez en pruebas y feature flags; excesivo para un equipo de 2 personas |

[Ajusta esta justificación con tus propias razones: la defenderás oralmente.]

### Ramas

| Rama | Propósito | Nace de | Se integra en |
|---|---|---|---|
| `main` | Código estable de producción. Cada merge dispara el despliegue. | — | — |
| `develop` | Integración de funcionalidades. Corre el pipeline en cada push. | `main` | `main` (PR) |
| `feature/<descripcion>` | Nueva característica | `develop` | `develop` (PR) |
| `hotfix/<descripcion>` | Corrección urgente en producción | `main` | `main` (PR) y luego `develop` |

### Evidencia del flujo
- PR de feature: [enlace]
- PR de hotfix: [enlace]

---

## 2. Convenciones y buenas prácticas (IE5)

**Ramas:** `feature/<descripcion-en-kebab-case>`, `hotfix/<descripcion-en-kebab-case>`.

**Commits** ([Conventional Commits](https://www.conventionalcommits.org/es/)): `tipo(alcance): descripción`

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de errores |
| `ci` | Cambios en pipelines |
| `docs` | Documentación |
| `test` | Pruebas |
| `chore` | Mantención |

Cada commit explica el paso, la decisión y la configuración aplicada.

**Pull requests:** todo cambio a `develop` y `main` entra por PR; el PR describe qué cambia, por qué y cómo se probó; requiere checks en verde y aprobación; la rama se elimina tras el merge.

---

## 3. Contenedores (IE6)

`ms-vehiculos/Dockerfile` usa **build multi-stage** de tres etapas:

| Etapa | Imagen base | Función |
|---|---|---|
| `test` | `maven:3.9.9-eclipse-temurin-21-alpine` | Descarga dependencias (capa cacheada) y ejecuta `mvn test` |
| `builder` | hereda de `test` | Empaqueta el JAR (`app.jar`) |
| `runtime` | `eclipse-temurin:21-jre-alpine` | Imagen final mínima |

Buenas prácticas aplicadas:
- Copia de `pom.xml` antes del código para aprovechar la caché de capas.
- Pruebas unitarias dentro del build: si fallan, la imagen no se construye.
- Imagen final solo con JRE (liviana, Alpine).
- Ejecución con **usuario sin privilegios** (`appuser`).
- `apk upgrade` para corregir CVEs del sistema operativo.
- `HEALTHCHECK` integrado y `JAVA_OPTS` con `UseContainerSupport` y `MaxRAMPercentage=75`.

### Ejecución local con Docker Compose

`docker-compose.yml` levanta **MySQL 8.0** (con healthcheck y volumen persistente) y **ms-vehiculos** (que espera a que MySQL esté sano). Las credenciales se leen de variables de entorno con valores por defecto de desarrollo.

```bash
git clone https://github.com/bay-fuentesb/examen-devOps.git
cd examen-devOps
docker compose up -d
```

> Nota: el compose usa la imagen publicada `ghcr.io/bay-fuentesb/ms-vehiculos:latest`. Para construir localmente, ejecuta `docker build -t ms-vehiculos ./ms-vehiculos`.

Variables configurables: `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`, `DB_URL`.

---

## 4. Pipeline CI/CD (IE4, IE7, IE9)

Archivo: `.github/workflows/ci-seguridad.yml` ("Spring Boot CI/CD Seguro").

### Disparadores
- `push` a `main` y `develop`
- `pull_request` hacia `main`
- `workflow_dispatch` (ejecución manual)

### Jobs (secuenciales; si uno falla, los siguientes no corren)

```
secret-scan -> snyk-scan -> test -> sonar-analysis -> build-and-push -> deploy-ec2
```

| # | Job | Qué hace | Bloquea si... |
|---|---|---|---|
| 1 | `secret-scan` | Gitleaks busca secretos en todo el historial | Encuentra secretos expuestos |
| 2 | `snyk-scan` | Análisis de dependencias (SCA) del `pom.xml`; sube reporte JSON | Hay vulnerabilidades de severidad **high** o superior |
| 3 | `test` | `mvn clean verify` con JaCoCo; build del stage `test` del Dockerfile (pruebas dentro del contenedor); sube reporte de cobertura | Fallan las pruebas |
| 4 | `sonar-analysis` | Análisis estático en SonarCloud con `qualitygate.wait=true` | No pasa el Quality Gate |
| 5 | `build-and-push` | Empaqueta JAR, construye la imagen, la escanea con Trivy y la publica | Trivy detecta vulnerabilidades **CRITICAL/HIGH** con fix disponible |
| 6 | `deploy-ec2` | Despliega por SSH en AWS EC2 con Docker Compose | — |

### Publicación y despliegue
- La imagen se publica en **GHCR** con tags `latest` y el SHA del commit (trazabilidad commit -> imagen).
- Se publica en **Docker Hub** solo si existen los secretos `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`.
- Publicación y despliegue ocurren **solo en `main`** (o ejecución manual), nunca en pull requests.
- El despliegue en EC2 hace `docker compose pull` + `up -d` y verifica con `docker compose ps`.

### Secretos requeridos (Settings -> Secrets and variables -> Actions)

| Secreto | Uso |
|---|---|
| `SNYK_TOKEN` | Análisis de dependencias |
| `SONAR_TOKEN` | SonarCloud |
| `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY` | Despliegue SSH |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Docker Hub (opcional) |
| `GITHUB_TOKEN` | Automático, para GHCR |

---

## 5. Calidad y seguridad (IE8, IE13)

| Control | Herramienta | Etapa |
|---|---|---|
| Secretos expuestos | Gitleaks | `secret-scan` |
| Vulnerabilidades en dependencias | Snyk (umbral high) | `snyk-scan` |
| Análisis estático + Quality Gate | SonarCloud | `sonar-analysis` |
| Cobertura de pruebas | JaCoCo | `test` |
| Vulnerabilidades en imagen | Trivy (CRITICAL/HIGH) | `build-and-push` |
| Contenedor sin root | `USER appuser` | Dockerfile |
| Credenciales protegidas | GitHub Secrets / variables de entorno | Pipeline y compose |
| Permisos mínimos del workflow | `permissions: contents: read` por defecto | Pipeline |

**Políticas de GitHub (branch protection en `main`):** [confirma y describe: PR obligatorio, aprobaciones requeridas, status checks obligatorios].

---

## 6. Despliegue y orquestación (IE10)

El despliegue continuo se realiza en **AWS EC2 con Docker Compose** (orquesta `ms-vehiculos` + `mysql`, con healthchecks y dependencia `service_healthy`).

[Si además tienes manifiestos de Kubernetes, descríbelos aquí. Si no, explica por qué elegiste Docker Compose y cómo escalarías a Kubernetes.]

---

## 7. Monitoreo, logging y métricas (IE11, IE12)

Actualmente implementado:
- Healthchecks en Dockerfile y Docker Compose.
- Logs de contenedor (`docker compose logs`) y SQL con `show-sql`.
- Reportes del pipeline como artefactos: cobertura JaCoCo y reporte Snyk.
- Dashboard de calidad en SonarCloud.

---

## 8. Declaración de uso de Inteligencia Artificial

| Herramienta | Cómo se usó |
|---|---|
| Claude (Anthropic) | [ej. apoyo en la redacción de este README] |
| Gemini (Google) | Apoyo en la depuración (debugging) del proyecto |

Todo el contenido generado con IA fue revisado y validado por el equipo. Las reflexiones individuales fueron redactadas sin apoyo de IA.

---

## 9. Conclusiones y reflexiones individuales

### Yvanni Munoz
Se me complico la parte de la trazabilidad pero nada que preocuparse.

### Bayron Fuentes
Todo bien.
