# Estructura del proyecto

- `src/main/java/esi/uclm/iso2/aparcamiento/Principal.java`: punto de entrada y coordinación del flujo por consola.
- `src/main/java/esi/uclm/iso2/aparcamiento/dominio/CalculadoraTarifa.java`: lógica de cálculo de tarifas y topes.
- `src/main/java/esi/uclm/iso2/aparcamiento/ui/IUConsola.java`: lectura y escritura por consola con formato `dd/MM/yyyy HH:mm`.
- `src/main/java/esi/uclm/iso2/aparcamiento/excepciones/`: excepciones del dominio (`ValorNuloException`, `HorasIncoherentesException`, `FormatoFechaException`).
- `src/test/java/`: pruebas JUnit 5 unitarias, por criterios, parametrizadas con CSV, consola/principal y excepciones.
- `src/test/resources/casos/`: ficheros CSV de casos de prueba (`each_use.csv`, `pairwise.csv`, `decisiones.csv`, `mcdc.csv`).
- `docs/`: documentación y material del problema.