# Sistema Integrado Misión Órbita

## Descripción
Simulador de exploración espacial desarrollado en Python bajo el paradigma imperativo y modular para el curso **SOFT-01 Principios de Programación 1** (Universidad CENFOTEC). El sistema gestiona el ciclo completo de una misión espacial: planificación de recursos, validación de lanzamiento, viaje de ida, exploración científica con registro en bitácora, evaluación de regreso o cálculo de supervivencia, reporte ordenado e historial de misiones.

## Integrante
- **Gabriel Esteban Bravo Castillo** 

## Convenciones y estilos de programación
- **Lenguaje:** Python 3 (sin librerías externas ni módulos importados).
- **Nomenclatura:** `snake_case` en minúsculas para funciones y variables; `MAYUSCULAS_CON_GUION_BAJO` para constantes y posiciones de listas/tuplas/matrices.
- **Indentación y formato:** 4 espacios por nivel, espacios alrededor de operadores y comentarios explicativos por bloque lógico.
- **Control de flujo:** Uso estricto de ciclos controlados por condición (`while` y `for`), sin `break`, `continue`, `exit()`, `quit()`, variables globales ni diccionarios. Un único `return` al final de cada función con retorno.

## Estructura del repositorio
- `avance1/`: Algoritmos independientes de planificación.
- `avance2/`: Ejecución de misión y simulación de trayectos.
- `avance3/mision_orbita.py`: Código fuente del sistema integrado final.
- `documentacion/avance3_mision_orbita.pdf`: Documentación completa (tabla de variables, diagramas de flujo, código, casos de prueba con capturas y tabla de cambios).

## Instrucciones de ejecución
1. Abrir una terminal en la carpeta `avance3/`.
2. Ejecutar el comando:
   ```bash
   python mision_orbita.py
