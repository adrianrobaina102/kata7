# Kata 7 — Automatización CI/CD con GitHub Actions (`iteration-3`)

## Objetivo

Validar automáticamente las integraciones hacia `master` mediante `pull_request` en **GitHub Actions** (`.github/workflows/tests-and-release.yaml`) y mantener la generación automática de releases al publicar tags `v*`, sobre la base multi-módulo de `kata5`.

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

## Variación en `iteration-3`

- Añadido disparador `pull_request` hacia `master` en `.github/workflows/tests-and-release.yaml` para validar cambios antes de integrarlos.
- Mantiene `workflow_dispatch`, retención de artefactos (`retention-days: 7`) y publicación de release en tags `v*`.

## Verificación

- `fibonacci-service`: 3/3 tests superados.
- `random-service`: 2/2 tests superados.
- `prime-numbers-service`: 3/3 tests superados.
- Total: **8/8 tests superados** y ejecución en GitHub Actions (`workflow_dispatch` en `iteration-3`) completada con éxito.
