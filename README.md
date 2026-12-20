# Kata 7 — Automatización CI/CD con GitHub Actions

## Objetivo

Automatizar la compilación, ejecución de tests, empaquetado de artefactos (`.jar`) y publicación de releases mediante **GitHub Actions** (`.github/workflows/tests-and-release.yaml`), sobre la base de los microservicios y el balanceador de carga de `kata5`.

## Dependencias y versiones

- **JDK:** Java 25 (`temurin` 25 en CI)
- **Build:** Apache Maven multi-módulo (`maven-compiler-plugin` 3.14.1, `maven-surefire-plugin` 3.5.4, `maven-shade-plugin` 3.5.0, `maven-jar-plugin` 3.4.2)
- **Web / JSON / Logging:** `javalin:7.2.4`, `gson:2.14.0`, `slf4j-simple:2.0.20`
- **Testing:** `junit-jupiter:5.11.4`
- **Contenedores:** `hashicorp/consul:2.1.0`, `nginx:stable`

## Estructura

- `.github/workflows/tests-and-release.yaml`: Pipeline CI/CD (`test` y `release` por tag `v*`).
- `pom.xml`: POM raíz multi-módulo.
- `load-balancer/`: Configuración de Docker Compose, NGINX y Consul.
- `fibonacci-service` / `fibonacci-client`: Servicio y cliente de Fibonacci.
- `random-service` / `random-client`: Servicio y cliente de números aleatorios.
- `prime-numbers-service` / `prime-numbers-client`: Servicio y cliente de números primos.

## Compilación y tests

```bash
mvn test
mvn package -DskipTests
```

## Pipeline GitHub Actions

- **Disparadores:** `push` en `master`, `develop`, `iteration-*` y tags `v*`, `pull_request` hacia `master` y ejecución manual (`workflow_dispatch`).
- **Job `test`:** Ejecuta `mvn test`, `mvn package -DskipTests` y sube los `.jar` como artefacto `distribution` (`retention-days: 7`).
- **Job `release`:** Al subir un tag `v*`, descarga `distribution` y publica la release en GitHub con `gh release create`.

## Verificación

- `fibonacci-service`: 3/3 tests superados.
- `random-service`: 2/2 tests superados.
- `prime-numbers-service`: 3/3 tests superados.
- Total: **8/8 tests superados** y ejecuciones en GitHub Actions (`v1.0.0`, `iteration-2` e `iteration-3`) completadas con éxito, incluyendo la release `v1.0.0`.
