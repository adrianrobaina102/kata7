# Kata 7 — Automatización CI/CD con GitHub Actions

## Objetivo de la entrega

Automatizar la compilación, ejecución de pruebas unitarias, empaquetado de artefactos (`.jar`) y publicación de releases en GitHub mediante **GitHub Actions** (`.github/workflows/tests-and-release.yaml`), tomando como base el sistema multi-módulo de microservicios y balanceo de carga dinámico con **NGINX** y **Consul** desarrollado en `kata5`.

---

## Dependencias y versiones

- **JDK:** Java 25 (`maven.compiler.release` / `source` / `target` 25; en CI con `temurin` 25)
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
├── load-balancer/
│   ├── compose.yaml                 # Contenedores de Consul y NGINX
│   ├── webservice.conf              # Upstreams dinámicos y rutas públicas en NGINX
│   ├── start.sh                     # Script de arranque de referencia
│   ├── check                        # URL de consulta de salud en Consul
│   └── rutas.txt                    # Rutas y comandos de prueba
├── fibonacci-service/               # Servicio REST de Fibonacci + tests JUnit 5
├── fibonacci-client/                # Cliente de pruebas para /api/v1/fibonacci/
├── random-service/                  # Servicio REST de números aleatorios + tests JUnit 5
├── random-client/                   # Cliente de pruebas para /api/v1/random/
├── prime-numbers-service/           # Servicio REST de números primos + tests JUnit 5
└── prime-numbers-client/            # Cliente de pruebas para /api/v1/prime_numbers/
```

---

## Cómo compilar, testear y empaquetar

Desde la raíz del repositorio (`pom.xml` agregador):

```bash
# Ejecutar todas las pruebas unitarias
mvn test

# Empaquetar todos los JAR ejecutables sin repetir los tests
mvn package -DskipTests
```

Los JAR generados quedan en:
- `fibonacci-service/target/fibonacci-service-1.0-SNAPSHOT.jar`
- `fibonacci-client/target/fibonacci-client-1.0-SNAPSHOT.jar`
- `random-service/target/random-service-1.0-SNAPSHOT.jar`
- `random-client/target/random-client-1.0-SNAPSHOT.jar`
- `prime-numbers-service/target/prime-numbers-service-1.0-SNAPSHOT.jar`
- `prime-numbers-client/target/prime-numbers-client-1.0-SNAPSHOT.jar`

---

## Pipeline de GitHub Actions

El workflow [`.github/workflows/tests-and-release.yaml`](.github/workflows/tests-and-release.yaml) define dos jobs:

1. **`test`:**
   - Se ejecuta en `ubuntu-latest` al hacer `push` a `master` o al subir un tag `v*`.
   - Configura JDK 25 (`temurin`) con caché de Maven.
   - Ejecuta `mvn test` y `mvn package -DskipTests`.
   - Sube los JAR generados (`*-service/target/*-1.0-SNAPSHOT.jar` y `*-client/target/*-1.0-SNAPSHOT.jar`) como artefacto llamado `distribution`.

2. **`release`:**
   - Depende de que el job `test` haya finalizado con éxito (`needs: test`).
   - Se ejecuta únicamente al crear un tag nuevo que empiece por `v` (por ejemplo, `v1.0.0`).
   - Descarga el artefacto `distribution` y publica la release en GitHub adjuntando los JAR mediante `gh release create "$VERSION" ... --verify-tag --generate-notes`.

### Cómo disparar una release

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## Ejecución del balanceador y servicios (base `kata5`)

1. Arrancar Consul y NGINX desde `load-balancer/`:
   ```bash
   docker compose up -d --wait
   ```
2. Arrancar las réplicas de los servicios (por ejemplo `f1`, `r1`, `p1`):
   ```bash
   java -jar fibonacci-service/target/fibonacci-service-1.0-SNAPSHOT.jar f1 localhost 8081 http://localhost:8500
   java -jar random-service/target/random-service-1.0-SNAPSHOT.jar r1 localhost 8082 http://localhost:8500
   java -jar prime-numbers-service/target/prime-numbers-service-1.0-SNAPSHOT.jar p1 localhost 8083 http://localhost:8500
   ```
3. Ejecutar cualquiera de los clientes (`fibonacci-client`, `random-client`, `prime-numbers-client`) o consultar vía `http://localhost:8080/api/v1/...`.

---

## Repeticiones de la kata

- **iteration-1 (`develop`):** Configuración del POM multi-módulo sobre la base de `kata5` y pipeline inicial de GitHub Actions (`mvn test`, `mvn package -DskipTests`, subida de artefactos y release en tags `v*`).
- **iteration-2 (`iteration-2`):** Ejecución del pipeline en ramas de trabajo (`develop`, `iteration-*`), disparo manual con `workflow_dispatch` y retención de artefactos (`retention-days: 7`).
- **iteration-3 (`iteration-3` / `master`):** Validación automática en `pull_request` hacia `master` y versión final evaluable con generación de releases por tag `v*`.

---

## Evidencias de verificación

Ejecución local de `mvn test package` sobre el proyecto multi-módulo (`7/7` módulos `SUCCESS`):

- `fibonacci-service` (`kata5.WebServiceTest`): 3 tests ejecutados, 3 superados, 0 fallidos.
- `random-service` (`kata5.WebServiceTest`): 2 tests ejecutados, 2 superados, 0 fallidos.
- `prime-numbers-service` (`kata5.WebServiceTest`): 3 tests ejecutados, 3 superados, 0 fallidos.
- Total: **8 tests superados, 0 fallidos, 0 errores, 0 omitidos** y empaquetado completo de los 6 artefactos JAR.

---

## Vídeo explicativo

- **Enlace:** *(pendiente de añadir, duración máxima 7 minutos)*.
