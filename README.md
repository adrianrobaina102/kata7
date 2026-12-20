# Kata 7 — Automatización CI/CD con GitHub Actions

## Objetivo de la entrega

Automatizar la compilación, ejecución de pruebas unitarias, empaquetado de artefactos (`.jar`) y publicación de releases en GitHub mediante **GitHub Actions** (`.github/workflows/tests-and-release.yaml`), tomando como base el sistema multi-módulo de microservicios y balanceo de carga dinámico con **NGINX** y **Consul** de `kata5`.

---

## Dependencias y versiones

- **JDK:** Java 25 (`temurin` 25 en CI)
- **Gestión de dependencias y build:** Apache Maven multi-módulo (`maven-compiler-plugin` 3.14.1, `maven-surefire-plugin` 3.5.4, `maven-shade-plugin` 3.5.0 en servicios, `maven-jar-plugin` 3.4.2 en clientes)
- **Framework web:** `io.javalin:javalin:7.2.4`
- **Serialización JSON:** `com.google.code.gson:gson:2.14.0`
- **Logging:** `org.slf4j:slf4j-simple:2.0.20`
- **Testing:** `org.junit.jupiter:junit-jupiter:5.11.4` (`scope: test`)
- **Contenedores (Docker / Docker Compose):** `hashicorp/consul:2.1.0` y `nginx:stable`

---

## Estructura de la entrega

```text
kata7/
├── .github/
│   └── workflows/
│       └── tests-and-release.yaml   # Pipeline CI/CD (tests, package y release por tag v*)
├── pom.xml                          # POM raíz multi-módulo
├── load-balancer/                   # Contenedores Consul + NGINX y configuración de upstreams
├── fibonacci-service/               # Servicio REST de Fibonacci + tests JUnit 5
├── fibonacci-client/                # Cliente de pruebas para /api/v1/fibonacci/
├── random-service/                  # Servicio REST de números aleatorios + tests JUnit 5
├── random-client/                   # Cliente de pruebas para /api/v1/random/
├── prime-numbers-service/           # Servicio REST de números primos + tests JUnit 5
└── prime-numbers-client/            # Cliente de pruebas para /api/v1/prime_numbers/
```

---

## Cómo compilar y ejecutar

```bash
# Ejecutar todas las pruebas unitarias
mvn test

# Empaquetar todos los JAR ejecutables sin repetir los tests
mvn package -DskipTests
```

---

## Pipeline de GitHub Actions

1. **Job `test`:** Se ejecuta en `ubuntu-latest` ante `push` (`master`, `develop`, `iteration-*`, tags `v*`), `pull_request` hacia `master` y `workflow_dispatch`. Configura JDK 25 (`temurin` con caché Maven), ejecuta `mvn test` y `mvn package -DskipTests`, y sube los JARs generados como artefacto `distribution` (`retention-days: 7`).
2. **Job `release`:** Depende de `test` (`needs: test`) y se ejecuta únicamente al crear un tag `v*`. Descarga `distribution` y publica la release en GitHub con `gh release create "$VERSION" ... --verify-tag --generate-notes`.

---

## Repeticiones de la kata

- **iteration-1 (`develop`):** Configuración del POM raíz multi-módulo sobre la base de `kata5` y pipeline inicial de GitHub Actions (`mvn test`, `mvn package -DskipTests`, subida de artefactos y release en tags `v*`).
- **iteration-2 (`iteration-2`):** Disparo en ramas de trabajo (`develop`, `iteration-*`), ejecución manual mediante `workflow_dispatch` y retención de artefactos (`retention-days: 7`).
- **iteration-3 (`iteration-3` / `master`):** Validación automática en `pull_request` hacia `master` y versión final evaluable con publicación completa de release por tag `v*`.

---

## Evidencias de verificación

### Pruebas unitarias locales (`mvn test package` — `7/7` módulos `SUCCESS`)

- `fibonacci-service` (`kata5.WebServiceTest`): 3 tests ejecutados, 3 superados, 0 fallidos.
- `random-service` (`kata5.WebServiceTest`): 2 tests ejecutados, 2 superados, 0 fallidos.
- `prime-numbers-service` (`kata5.WebServiceTest`): 3 tests ejecutados, 3 superados, 0 fallidos.
- Total: **8/8 tests superados** y empaquetado de los 6 JARs.

### Ejecuciones en GitHub Actions

- **Release `v1.0.0` (`push` tag):** Jobs `test` y `release` completados con estado `success`; release publicada con los artefactos JAR en `v1.0.0`.
- **`iteration-2` (`workflow_dispatch`):** Ejecución completada con estado `success`.
- **`iteration-3` (`workflow_dispatch`):** Ejecución completada con estado `success`.
