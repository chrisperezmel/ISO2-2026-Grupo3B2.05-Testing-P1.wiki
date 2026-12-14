# Resultados

Pruebas JUnit del Problema 1 (cálculo de tarifas de aparcamiento), implementadas a partir de los criterios y casos de prueba. Código en la rama `hotfix/pruebas-junit`.

## Resultado

| Herramienta | Resultado |
|---|---|
| Surefire | 76 tests, 0 errores, 0 fallos, 0 omitidos (100 %, 1,830 s en `mvn verify`) |
| JaCoCo | Umbral mínimo del 80 % en líneas (`LINE`) y ramas (`BRANCH`) superado (`All coverage checks have been met`) |

El mínimo exigido es el 80 %. El `pom.xml` incluye una comprobación de JaCoCo (`check` en fase `verify`) que hace fallar `mvn verify` si la cobertura de líneas o ramas baja de ese valor.

## Cómo reproducirlo

```
mvn clean verify surefire-report:report-only
```

Informe de JaCoCo: `target/site/jacoco/index.html`. Informes de Surefire: `target/surefire-reports/`.

Entorno: Java 17 (`release 17`), JUnit 5.10.2, Surefire 3.2.5 y JaCoCo 0.8.12.

## Capturas

**Surefire**

<img width="1262" height="381" alt="imagen" src="https://github.com/user-attachments/assets/34d62a01-776d-4323-bcb3-19cc449172a6" />

**Jacoco**

<img width="1238" height="254" alt="imagen" src="https://github.com/user-attachments/assets/f834e4c3-c7d1-43c8-8b2f-15ccf2f89946" />