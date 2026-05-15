# Sistema de Análisis de Cadenas

Este proyecto consiste en una herramienta técnica desarrollada en Python para la gestión y análisis de listas de cadenas de texto. El sistema implementa un algoritmo específico para determinar la cadena de mayor longitud bajo criterios de prioridad alfabética y gestión de errores.

## Información general

El software está diseñado para resolver problemas de selección de datos en colecciones de texto con el fin de que los resultados sean consistentes incluso en casos de empate o entradas vacías.

### Tecnologías utilizadas

- **Lenguaje:** Python 3.10 o superior.
- **Framework de pruebas:** `unittest` (librería estándar de Python).
- **Entorno de ejecución:** Terminal de comandos / CLI.

## Guía de despliegue

Sigue estos pasos para la correcta instalación y ejecución del programa en tu entorno local:

1. **Requisitos previos:**
   Asegúrate de tener instalado Python 3 en tu sistema. Puedes verificarlo ejecutando:
   ```bash
   python --version
	 ```
2. **Ejecución del programa principal:**
   Para ejecutar la lógica de usuario que solicita 5 palabras, utiliza el siguiente comando:
   ```bash
   python mychar.py
   ```
3. **Ejecución de la suite de pruebas**
   Para validar la integridad del código y comprobar que todos los casos de prueba funcionan según lo previsto, ejecuta:
   ```bash
   python -m unittest test_mychar.py
	 ```

## Tabla de trazabilidad

| Fecha      | Versión | Descripción de cambios                                                          |
| :--------- | :------ | :------------------------------------------------------------------------------ |
| 04/11/2025 | 1.0.0   | Creación del script `mychar.py` y lógica de la función `cadena_mas_larga`.          |
| 05/11/2025 | 1.1.0   | Implementación de la clase `Test` y casos de prueba con `unittest`.                 |
| 06/11/2025 | 1.2.0   | Optimización de la función para manejo de listas vacías y desempate alfabético. |
| 10/05/2025 | 1.3.0   | Auditoría de seguridad y documentación final del `README`.                        |

## Checklist de seguridad

Se han aplicado las siguientes medidas de seguridad y protección de archivos para mantener la limpieza y estabilidad del repositorio:

- **Archivo/Carpeta:** `__pycache__/`
  - **Acción:** Ignorado mediante `.gitignore`.
  - **Razón técnica:** Contiene archivos compilados de Python que son dependientes de la arquitectura del sistema. Su inclusión genera redundancia y conflictos en el control de versiones.
  
- **Archivo/Carpeta:** `venv/` o `.env/`
  - **Acción:** Ignorado mediante `.gitignore`.
  - **Razón técnica:** Los entornos virtuales contienen binarios locales y librerías instaladas que no deben ser compartidas. Cada despliegue debe generar su propio entorno basado en las especificaciones del proyecto.

- **Archivo/Carpeta:** `mychar.py`
  - **Accion:** Protegido por `test.py`.
  - **Razón técnica:** `test.py` protege a `mychar.py` de escenarios adversos como entradas nulas, listas vacías o tipos de datos inesperados para evitar que el software se detenga de forma abrupta por errores no controlados.